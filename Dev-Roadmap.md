# Development Notes and Roadmap

---


---
## Roadmap

### The following functionality is under development:

* Option to check photographs on the Piwigo host and remove those that aren't present in the publish service
* Localisation for different languages

### The following functionality is planned:

* Metadata Check - check metadata on Piwigo matches Lrc (Title, Caption, GPS, Creator)
* User Interface Improvements

  * Create single panel providing more details of photograph(s) in the current selection, with buttons to replace the separate menu items for:

    * Add Special Collection to existing Collection Set **(new option)**
  
* Logging Improvements
  * set logging on windows to UTF-8
  * revise error logging to provide more relevant information

### The following functionality is under consideration:

* Download images from Piwigo to local drive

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