# Upload security

This app exists to receive images/video from untrusted members of the public and hand them
to parsers (OCR, computer-vision forensics, face matchers) that were historically a common
RCE/DoS source — see [ImageTragick](https://imagetragick.com/) (CVE-2016-3714, RCE via
crafted image delegates) and the classic
[decompression-bomb](https://owasp.org/www-community/vulnerabilities/Unrestricted_File_Upload)
DoS (a 50KB PNG that claims to be 50,000×50,000px and OOMs the process decoding it). Treat
every uploaded byte as hostile input, not just "a photo."

Sources: [OWASP File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html),
[OWASP Unrestricted File Upload](https://owasp.org/www-community/vulnerabilities/Unrestricted_File_Upload).

## What exists today (frontend)

[frontend/src/lib/fileGuard.ts](frontend/src/lib/fileGuard.ts) runs before a file is previewed
or accepted:
- **Magic-byte sniffing** — checks real file signatures (PNG/JPEG/WEBP/MP4), not the
  browser-reported MIME type or extension, which are attacker-controlled and trivially spoofed.
- **Size caps** — 15MB images, 50MB video.
- **Decode + pixel-count check** — `createImageBitmap` must succeed, and width×height is
  capped at ~30MP, to reject decompression-bomb-style images before the browser burns memory
  decoding them.

**This is a UX filter, not a security boundary.** A direct API call skips the browser
entirely. Real enforcement has to happen server-side, independently, once each service exists.

## What each backend service does today

Every one of `ocr-consistency-check`, `visual-image-forensics`, `biometric-matching` receives
attacker-controlled file bytes directly. Status against the 10-point checklist below, checked
directly against each service's code (not assumed):

| # | Control | Status | Where |
|---|---|---|---|
| 1 | Re-validate independently of the client | ✅ Done | each service's own `validate_image()`/`MAX_*_BYTES` check in `main.py` (biometric, forensics) or `module_screen.py` (OCR) — runs server-side regardless of what `frontend/src/lib/fileGuard.ts` already checked |
| 2 | Parse with a format-specific library, verify it decodes | ✅ Done | `Image.open(io.BytesIO(data)).verify()` (Pillow) in every service that accepts raw images; `ocr-consistency-check/ingestion.py`'s `load_image_bytes()` does a full `Image.open(...).convert("RGB")` decode, not just a magic-byte sniff |
| 3 | Cap decoded pixels before decoding (`PIL.Image.MAX_IMAGE_PIXELS`) | ✅ Done | `Image.MAX_IMAGE_PIXELS = 30_000_000` set at module level in `ocr-consistency-check/ingestion.py`, `visual-image-forensics/main.py`, `biometric-matching/main.py` |
| 4 | Never shell out to ImageMagick/`convert` with user input | ✅ N/A | nothing in this codebase shells out to ImageMagick; everything decodes through Pillow/OpenCV library calls, not a subprocess |
| 5 | Reject SVG entirely | ✅ Done (by allowlisting) | `ingestion.py`'s `detect_mime_type()`/`SUPPORTED_MIME_TYPES` and the other services' magic-byte checks only accept JPEG/PNG/WEBP(/PDF for OCR) — anything else, SVG included, fails to decode and is rejected |
| 6 | Generate the stored filename server-side | ✅ Done | the risk engine issues the `uuid` (`POST /sessions`); modules never use the client's filename as a storage key — see `store.py`'s "Records a server-issued screening id" |
| 7 | Store uploads outside the webroot, non-executable | ✅ N/A today | no service persists the raw uploaded bytes to disk at all yet — files are decoded in memory and discarded; revisit this control the day any service starts writing uploads to a filesystem path |
| 8 | Sandboxed/resource-limited decode step, non-root container | ⚠️ Partial | `inference_pool.py`'s `loky`-based isolated worker processes (see `PRODUCTION_IMPROVEMENTS.md` #1) stop one crashed decode from taking down the whole service — but no container runs as non-root, and `docker-compose.yml` sets no `mem_limit`/`cpus`/`deploy.resources` on any service. See "Open gaps". |
| 9 | Rate-limit uploads per client | ✅ Done | `slowapi` + Redis on every `/screen` endpoint (`rate_limit.py` in each of the 3 modules), per `PRODUCTION_IMPROVEMENTS.md` #6 |
| 10 | Antivirus scan before processing | ❌ **Still open** | no ClamAV or equivalent sidecar exists |

## Open gaps (prioritized)

1. **Non-root containers + resource limits (#8).** Every `Dockerfile` here runs as root by
   default (no `USER` directive) and `docker-compose.yml` sets no memory/CPU ceiling on any
   service — a single malicious file that triggers pathological decode cost can still exhaust
   host resources. Add to each `Dockerfile`:
   ```dockerfile
   RUN useradd -m -u 1000 appuser
   USER appuser
   ```
   and to each service in `docker-compose.yml`:
   ```yaml
   deploy:
     resources:
       limits:
         cpus: "2"
         memory: 2g
   ```
   (`deploy.resources.limits` is honored by `docker compose` directly, not just Swarm, since
   Compose v2.)
2. **Antivirus scan (#10).** Lowest priority of the two remaining — re-encoding/decode-verification
   (#2) already defeats the image-polyglot attacks this system is actually exposed to; a
   ClamAV sidecar is belt-and-braces for payloads smuggled to be *stored and forwarded* rather
   than parsed, which doesn't apply today since nothing persists raw upload bytes (#7). Revisit
   if/when raw uploads start being stored.

This file should be kept in sync with the code: when a gap above is fixed, move its row to
"done" with the file/line that fixed it, the same way the rest of this table is sourced.
