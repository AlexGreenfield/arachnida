# Arachnida

Two small Python programs for web scraping and image metadata analysis,
written for the 42 Madrid Fundación Telefónica Piscine Pedago Cybersecurity.

- **spider**: downloads images from a website, optionally recursively.
- **scorpion**: displays the EXIF and other metadata of image files.

Supported extensions: `.jpg`, `.jpeg`, `.png`, `.gif`, `.bmp`

## Requirements

- Python 3.10+
- `beautifulsoup4` (HTML parsing)
- `Pillow` (image metadata)

```
pip install --user beautifulsoup4 Pillow
```

## Setup

```
chmod +x spider scorpion
```

## Spider

```
./spider [-r] [-l N] [-p PATH] URL
```

| Option | Description |
|--------|-------------|
| `-r`   | Recursively follow links and download images from every page found |
| `-l N` | Maximum depth of the recursion (default: 5). Only valid with `-r` |
| `-p PATH` | Folder where images are saved (default: `./data/`) |

Depth 0 is the start page. Images are downloaded from every page visited,
including pages at the maximum depth, but links on those pages are not followed.

Examples:

```
./spider https://books.toscrape.com/
./spider -r https://books.toscrape.com/
./spider -r -l 2 -p ./images https://books.toscrape.com/
```

How it works:
- Downloads the HTML page and extracts `<img>` and `<a>` tags.
- Resolves relative URLs against the page URL.
- Keeps a set of visited pages to avoid loops, and a set of downloaded
  image URLs to avoid duplicates.
- Follows only links on the same host as the start URL.
- Skips non-HTML pages (checked through the `Content-Type` header).
- A failed page or image prints a message and the crawl continues.

## Scorpion

```
./scorpion FILE1 [FILE2 ...]
```

For each file it prints:
- **Basic data**: file modification date, format, size and mode.
- **EXIF data** (main block): camera make and model, orientation, date, etc.
- **Exif sub-block**: exposure, ISO, focal length, date taken, etc.
- **GPS block**: coordinates and related tags, when present.

Binary values (such as `MakerNote`) are shown as their size. Files with
unsupported extensions are ignored, and unreadable files print a message
without stopping the rest.

Example:

```
./scorpion data/photo1.jpg data/photo2.png
```

Note: most web images, PNG, GIF and BMP files have no EXIF data. For
meaningful EXIF output, use an original photo from a phone or camera.

## Limitations

- Only `<img src>` is read. `srcset` and lazy-loading attributes are ignored.
- "Same site" means the exact same host (`example.com` is not `www.example.com`).
- The crawl is depth-first and recursive.
