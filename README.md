# Local Privacy Toolkit v0.1

Free, MIT-licensed, browser-based image and file utilities. No accounts, external libraries, file uploads, analytics scripts, or server-side processing. Korean and English UI.

## Tools
- **Image re-encoding:** JPEG, PNG, WebP, optional downscaling and quality control. A new canvas-encoded file does not copy source EXIF/GPS/IPTC/XMP. Compare dimensions and size before downloading. 25 MiB input limit; 40 MP and 8192 px dimension limits checked after decode.
- **File integrity:** SHA-256 / SHA-512 via Web Crypto, optional digest comparison, copy or download. 100 MiB input limit. Requires a secure context (HTTPS or localhost).
- **JSON utilities:** syntax validation, 2-space formatting or minification, optional file import, copy and download. Retains original numeric and string tokens, including large integers, and duplicate keys. 2 MiB input, 8 MiB output, 100 nesting levels.

## Run
Open `index.html` in a modern browser, or serve it locally (`python -m http.server 8000`, then open `http://localhost:8000`). GitHub Pages: Settings → Pages → Deploy from a branch → main → /(root).

## Privacy and limitations
Files and results are held in browser memory, not automatically persisted. Downloads remain on your device. A restrictive CSP blocks network fetches from the app. Hosting providers can still receive normal page-request metadata. The app is not a forensic anonymization tool: browser encoders may generate new metadata, visible identifying content remains, animation is flattened, and JPEG has a white background in transparent regions. Keep the original file. Browser memory constraints can be lower than the app limits. Hashes do not establish provenance or safety. JSON validation checks syntax, not schema. Clipboard permissions vary. No automatic upload or synchronization.

## 한국어
사진 크기·품질 조절과 원본 메타데이터를 복사하지 않는 재인코딩, SHA-256/SHA-512 파일 해시 확인, JSON 정리를 지원합니다. 파일을 외부로 전송하거나 자동 저장하지 않습니다. 사진에 보이는 개인정보는 제거되지 않으며, 브라우저가 새 메타데이터를 생성할 수 있습니다. 원본을 보존하세요.

## Contributing
Report reproducible issues or suggest improvements via GitHub Issues. Do not share private files, credentials, or identifying metadata in reports.

## License
MIT — see LICENSE.
