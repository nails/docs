---
description: Easily scale and crop images stored in the CDN.
---

# Image Transformation

Crop and scale URLs are produced by `cdnCrop()` and `cdnScale()`. Both endpoints honour the permitted-dimension list below. Raster files (JPEG, PNG, GIF) are processed with GD and cached as bitmaps. SVG files are rewritten as SVG: the root element gets the requested `width` and `height`, a `viewBox` is kept or derived, and `preserveAspectRatio` controls how the graphic fills the box.

If the source is not an image, or an SVG cannot be parsed or has no `viewBox` and no absolute width/height, the endpoint returns the 400 placeholder graphic.

## Cropping

Crop fills the requested box and clips overflow. For rasters this is a pixel crop (PHPThumb `adaptiveResizeQuadrant`, using the image orientation to pick a quadrant). For SVGs the output is still vector: `preserveAspectRatio` is set to `{align} slice` (centre by default; top, bottom, left, or right when a crop quadrant is configured). Dimensions on the root element match the requested size, including retina multipliers (`@2x` in the object filename).

## Scaling

Scale fits the image inside the box without cropping. Rasters use PHPThumb `resize`. SVGs use `preserveAspectRatio="xMidYMid meet"` so the graphic letterboxes inside the requested width and height. Empty space is transparent.

## SVG

- A `viewBox` is required to transform an SVG. If it is missing, one is synthesised from absolute `width` and `height` attributes (px, pt, pc, in, cm, mm). Percentages are ignored.
- Malformed markup, a non-`svg` root, an entity declaration, or a DTD internal subset is rejected and the placeholder is served. A public SVG 1.0/1.1 `<!DOCTYPE>` with no internal subset (Illustrator, Inkscape, Openclipart) is allowed. Uploads of rejected files still succeed; they are stored as images with empty dimensions.
- Crop is a visual clip (`slice`), not a pixel crop. The cached file keeps the `.svg` extension.
- Transformed SVGs are written to the public file cache and then redirected to, the same as rasters. Cache/edge servers therefore serve the file; they do not inherit the PHP `Content-Security-Policy` applied when the original is served through `cdnServe()`.

Original SVGs served through `cdnServe()` (not a download) include `X-Content-Type-Options: nosniff` and `Content-Security-Policy: default-src 'none'; style-src 'unsafe-inline'; sandbox` so scripts in the file do not run if it is opened directly. `<img>` embedding is unaffected. `cdnServeRaw()` is unchanged and goes straight to the storage driver.

## Security

Whilst image manipulation via the URL is incredibly useful it is quite dangerous to leave this open. An abuser could quite quickly overwhelm the server by generating many variations of an image.

All components, including the application, must explicitly announce the image dimensions they wish the CDN to honour; this is done in each component's `composer.json` file:

```javascript
{
    "extra": {
        "nails": {
            "data": {
                "nails/module-cdn": {
                    "permitted-image-dimensions": [
                        "120x120",
                        "250x250"
                    ]
                }
            }
        }
    }
}
```

The array will accept values which match the following:

* `/^\dx\d$/i`
* `/^\d$/`
* `[$iWidth, $iHeight]`

If a value cannot be parsed then a `\Nails\Cdn\Exception\PermittedDimensionException` exception will be thrown. This exception will also be thrown if you attempt to generate, or visit, a URL which results in an invalid dimension being requested.

{% hint style="warning" %}
When in `PRODUCTION` an exception will not be thrown when visiting an invalid URL, instead the user will receive a 404.
{% endhint %}

If you wish to disable this protection, set the [Configuration](../../getting-started/configuration.md) value `CDN_ALLOW_DANGEROUS_IMAGE_TRANSFORMATION` to `true`.
