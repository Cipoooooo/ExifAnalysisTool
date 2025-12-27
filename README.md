# serp_file_exif.py

Python script for automated extraction of PDF files indexed by search engines, starting from locally saved SERP pages, followed by metadata analysis (Author / Creator / Producer) and complete cleanup of temporary files.

The workflow is **stateless**: no PDF files remain on the filesystem after execution.

---

## Features

- Parses locally saved SERP HTML pages (e.g. `site:example.com filetype:pdf`)
- Extracts all `.pdf` URLs found in the page
- Temporarily downloads the PDF files
- Extracts metadata using `exiftool`
- Completely removes the download directory at the end of execution

---

## Requirements

### System
- Linux / macOS
- Python ≥ 3.9

### System dependencies
```bash
sudo apt install exiftool
```

project/
├── serp_file_exif.py
└── serp_pages/
    ├── page1.html
    ├── page2.html
    └── ...


serp_pages/ must contain only SERP .html files saved manually (Ctrl+S).
The downloads/ directory must not exist beforehand: it is created and deleted automatically by the script.
