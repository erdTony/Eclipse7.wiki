# GrimView - Qt QGraphics Image Viewer

A Qt6-based lightweight QImage viewer using QGraphicsScene and QGraphicsView.

## Actions

### File

* [ ] New... - Create a new image of specified size and contents
* [ ] Open... - Open an exist image of QImageReader-compatible formats
* [ ] Save - Save current modified image if QImageWriter-compatible format and writable
* [ ] Save As... - Save current image to specified name and QImageWriter-compatible format
* [ ] Close - Close current image, confirmation dialog if modified
* [ ] Close All - Close all images, confirmation dialog if modified
* [ ] Open Recent
  * List of last 10 saved image file names for current user (see Settings/User Internal)
  * Disabled if file not currently readable.
* [ ] Exit - Close all images and exit application, confirmation dialog if modified


## Settings

### User Internal

_Stored in current QSettings area in group {UserName}._

* [ ] Key '0'...'9'; Value absolute filepath of recently saved images.