The definition of many variables is defined in a database called Manifest in Bungie. The manifest can be downloaded. In order to interpret various contents, we need to send query to this database.

Here is how to download the manifest.

```
# Step 1: Get manifest database
p_manifest <- "/Manifest/"
r_manifest <- bungie_api(p_manifest)
# Path of manifest in English 
p_manifest <- r_manifest$content$Response$mobileWorldContentPaths$en
url_manifest <- paste0('http://www.bungie.net', path)
r_manifest <- GET(url_manifest, write_disk("man.zip", overwrite = TRUE))
# Get the original name of unzipped file without unzipping
oldName <- unzip("man.zip", list = TRUE)$Name
# Unzip the file now
unzip("man.zip")
# Change file name
file.rename(from = oldName, to = "Manifest.content")
```