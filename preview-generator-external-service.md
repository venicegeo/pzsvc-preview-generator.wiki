Purpose of pzsvc-preview-generator is to showcase piazza's core capabilites. This app exposes a rest endpoint, takes a post request containing payload of required metadata. Points to some s3 location, downloads, crops the raster file, and uploads the cropped raster back up to s3 bucket.

Using the service:

Post a request with a payload.
url: 
https://pz-svcs-prevgen.stage.geointservices.io/crop

sample working payload:
```
{
    "source": {
        "domain": "s3.amazonaws.com",
        "bucketName": "pz-svcs-prevgen",
        "fileName": "NASA-GDEM-10km-colorized.tif"
    },
    "function": "crop",
    "bounds": {
        "minx": -140.00,
        "miny": 10.00,
        "maxx": -60.00,
        "maxy": 70.00
    }
}
```