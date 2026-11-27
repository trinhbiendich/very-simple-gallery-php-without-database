# Very Simple PHP Gallery (No Database)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PHP](https://img.shields.io/badge/PHP-5.4%2B-777BB4?logo=php&logoColor=white)](https://www.php.net/)

A lightweight, single-file PHP image gallery that runs without a database by scanning a folder directly for image files. Drop `index.php` into any image directory to get a responsive, auto-justified photo grid with randomized ordering, AJAX infinite scrolling, and a Colorbox lightbox viewer.

## Key Features

- **Zero-database & single-file setup:** No SQL database, build step, or local package installation required—just one `index.php` file.
- **Automatic directory scanning:** Reads images directly from the configured directory (`GALLERY_ROOT`), supporting `gif`, `jpg`, `jpeg`, and `png` formats (case-insensitive).
- **Auto-justified responsive layout:** Uses Justified Gallery with adaptive row heights (`300px` on desktop, `150px` on mobile devices).
- **Dynamic infinite-scroll loading:** Renders an initial batch (`ITEM_PER_PAGE`, default `15`) and fetches remaining images asynchronously via `POST` JSON requests as the user scrolls near the bottom.
- **Randomized image order:** Shuffles discovered images on each page load.
- **Lightbox preview:** Opens full-size images in a Colorbox modal with elastic transitions.

## Tech Stack

- **Backend:** PHP (uses built-in `scandir`, `pathinfo`, `json_encode`)
- **Frontend (loaded via CDN):**
  - [Bootstrap 4.3.1](https://getbootstrap.com/)
  - [jQuery 3.4.1](https://jquery.com/) & [Popper.js 1.14.7](https://popper.js.org/)
  - [Justified Gallery](https://miromannino.github.io/Justified-Gallery/)
  - [Colorbox](https://www.jacklmoore.com/colorbox/)

## Project Structure

```text
.
├── index.php   # Complete PHP backend, AJAX JSON endpoint, and frontend gallery UI
├── LICENSE     # MIT License
└── README.md   # Project documentation
```

## Prerequisites

- A PHP-enabled web server (PHP 5.4+ with Apache, Nginx + PHP-FPM, or the built-in PHP development server)
- Internet access in the browser to load frontend CSS/JS assets from public CDNs

## Getting Started

### Deploy to a Web Server

Copy `index.php` into the directory containing your images on your web server (for example, `public_html`):

```text
public_html/
├── index.php
├── img1.png
├── img2.png
├── img3.jpg
├── img4.gif
├── img5.png
└── ...
```

Then open the directory URL in your browser.

### Run Locally with PHP's Built-in Server

```bash
git clone https://github.com/trinhbiendich/very-simple-gallery-php-without-database.git
cd very-simple-gallery-php-without-database
# Add .jpg, .jpeg, .png, or .gif files into this folder (or point GALLERY_ROOT to an image folder)
php -S localhost:8000
```

Visit `http://localhost:8000` in your browser.

## Configuration

You can customize the gallery behavior by editing the constants at the top of `index.php`:

| Constant | Default | Description |
| --- | --- | --- |
| `GALLERY_ROOT` | `"./"` | Directory path scanned for image files (include a trailing slash). |
| `ITEM_PER_PAGE` | `15` | Number of images rendered initially and appended per infinite-scroll batch. |

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
