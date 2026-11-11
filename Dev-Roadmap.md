# Development Notes and Roadmap

## Roadmap

### The following functionality is under development:

* Option to check photographs on the Piwigo host and remove those that aren't present in the publish service


### The following functionality is planned:

from issue #72
* Assoicate Images - link images on Piwigo and in Lightroom Catalog by matching various metadata
* Import images from Piwigo to published collection - images on Piwigo but not in Lightroom will be imported to Lightroom and linked via Publish Service

from issue #73
* manage piwigo privacy levels within plugin https://doc.piwigo.org/managing-users/privacy-levels/
* 

* Metadata Check - check metadata on Piwigo matches Lrc (Title, Caption, GPS, Creator)

* Add Special Collection to existing Collection Set **(new option)**

* Localisation for different languages
  
* Logging Improvements
  * set logging on windows to UTF-8
  * revise error logging to provide more relevant information




---

## Development Notes and Issues

### Logging

The Lightroom logging function encodes Windows logs as UTF-16LE and needs to be opened with UTF-16 encoding. Unfortunately the default Windows notepad fails to detect this encoding and whilst the file opens it isn't readable. Other editors such as Notepad++ or VS Code have options to open files encoded as UTF-16LE.

### Imagick Graphics Library
The plugin was initially developed against a Piwigo instance using the GD image library. Switching to imagick revealed an issue in that imagick was unable to process as particlarly big image I was using during testing (it was a hugh panorama at approx 24000x4000 pixels, and no resizing was active in the Publishing Manager). With imagick active, and Admin->Configuration->Options->Photo Sizes->Resize after upload checked, the upload process crashed - fixing the crash revealed an error "piwigo External ImageMagick Corrupt imagearray ()". If the Resize after upload was unchecked the error didn't appear but the image was corrupt and not viewable in Piwigo even though a successful upload was reported back to the plugin.

Enabling Resize to Fit in the LrC Publish Manger (I set resize to max of 4k x 4k) stopped this error appearing. 

I am investigating whether there is something else causing this but I suspect some imagick memory limits were being exceed by the huge image.

If you see similar errors please check image sizes prior to raising an issue.

---
[[⬆ Back to Home|Home]]