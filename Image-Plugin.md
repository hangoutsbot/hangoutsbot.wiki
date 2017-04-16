Requires plugin:
* `image` folder plugin

Optional:
* `webp`, `imagemagick` packages for automatic webp to png conversion

The `image` plugin implements shared image validation and upload functionality. It is usually a requirement for
  image-based plugins, and occasionally provides enhanced image processing facilities for plugins that optionally
  depend on this plugin.

# webp upload support

`webp` images with transparencies are not well-supported, and uploaded images will be shown in google hangouts 
  with black backgrounds.

## **`[ver>=3.0.0]`** webp to png conversion

You must have packages `webp`, `imagemagick` installed on your system.

For ubuntu, debian-based systems: `sudo apt-get install webp imagemagick`

The `image` plugin will attempt to call the `imagemagick` conversion library at `/usr/bin/convert`. If it is installed
  at another location, you can override this setting with the `config.json` key `image.imagemagick`
> Find the location of your `imagemagick` library by running `whereis convert` in a terminal

# shared functionality for plugin developers

**Important:** Use [`bot.call_shared`](https://github.com/hangoutsbot/hangoutsbot/wiki/Plugin-Authoring-(2.4-and-above)#sharing-plugin-functionality) to access these functions when the `image` plugin is loaded.

## validate image links

`image_validate_link( <string probable_image_link> )`

* checks whether supplied string is a valid image link
* mangles some links from imgur/gfycat services to extract actual resource 
* returns:
  * `False` if `<string>` is invalid image link
  * `<string image_link>` if valid image link

## upload raw image bytes stream to google 

`image_upload_raw( <bytes image_data>, <string filename> )`

* asynchronously upload raw image bytes to google
* returns `<image_id>`, for [message sending](Message-Sending)

## upload single image to google from online source

`image_upload_single( <string image_uri> )`

* asynchronously reads image data from supplied uri; apply post-process (e.g. conversion); upload to google for sharing
* supplied uri must contain a recognised `content-type` in the header:
  * `image/*`
  * `application/octet-stream`
* **`[ver>=3.0.0]`** webp images are automatically converted to png (with transparency intact) if the `webp` 
  and `imagemagick` packages are installed and configured for your OS
* relies on `image_upload_raw()` to perform the actual upload
* returns `<image_id>`, for [message sending](Message-Sending)

## validate an image link, and upload it to google

`image_validate_and_upload_single( <string probable_image_link> )`

* relies on `image_validate_link()` to validate the link first
* relies on `image_upload_single()` to perform the actual upload
* returns:
  * `<image_id>` on valid image resource, for [message sending](Message-Sending)
  * `False` on invalid image

