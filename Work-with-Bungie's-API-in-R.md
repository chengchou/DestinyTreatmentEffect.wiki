In R, I use `httr` package to work with API. 

# Bungie's API documentation
This gigantic [file](https://bungie-net.github.io) (call it Bungie-Doc) is the documentation of bungie.net API. 
In addition, this shorter [documentation](https://www.bungie.net/platform/destiny2/help/) (call it Destiny-Doc), which is basically one section of Bungie-Doc, lists the end points of the game Destiny 2 API. 
The difference is due to the fact that bungie.net API provides service not only to Destiny 2 game but other things like Bungie.net forum.

# Connect Bungie's API

__Step 1:__ Get an `apiKey`. 
Bungie-Doc states "Every request requires an API key. To get an API key, register a new application at https://www.bungie.net/en/Application." 

[[https://github.com/chengchou/DestinyTreatmentEffect/blob/master/Img/BungieAPIKey.png|alt=BungieAPIKey]]

__Step 2:__ Reading Bungie-Doc, we know that the API root path is 
```
https://www.bungie.net/Platform
```
Copy-and-paste this url into browser, we will see the message saying that "Endpoint not found".
If we scroll down Bungie-Doc, we will find a lot of endpoints (see the picture below for example). 

[[https://github.com/chengchou/DestinyTreatmentEffect/blob/master/Img/BungieEndpoints.png|alt=Endpoints]]

Those white verbs `GET` and `POST` denote the requests for Bungie's API we can use `httr` package to make. Those yellow texts that look like file directories are directories to append after API root path. For example, we will use
```
/Destiny2/SearchDestinyPlayer/{membershipType}/{displayName}/
```
find the information about my PSN account. If we replace `{membershipType}` and `{displayName}` with the correct words, this url
```
https://www.bungie.net/Platform/Destiny2/SearchDestinyPlayer/{membershipType}/{displayName}/
```
will respond my PSN account information. These fields like `{membershipType}` surrounded by braces are called uri (Uniform Resource Identifier). They are just placeholders for certain information. For example, if replaced `{membershipType}` with `2` (stands for PSN account), I tell the API that membership type is PSN. If replaced `{displayName}` with my PSN name `semibruin`, I tell the API that I am looking for `semibruin`.

In R, we use `GET` from `httr` to make the following request.

```R
# [YourApiKey] denotes the your API Key from the first step.
# Suppose my API Key is 13xfe87, [YourApiKey] will be "13xfe87" (don't forget the double quote).
r <- GET("https://www.bungie.net/Platform/Destiny2/SearchDestinyPlayer/2/semibruin/",
        add_headers("X-Api-Key" = [YourApiKey]))
http_status(r) # It should return 200 (success)
```

`add_headers("X-Api-Key" = [YourApiKey])` is necessary, and it is Bungie API specific. Different API providers have different security settings. To use Bungie's API, we have to provide X-Api-Key every time. The other API providers have such security restrictions. Note that on the internet, it is common to see the following `add_headers(Authorization = paste("Key", apiKey)` while using `httr`. This does not work with Bungie because of the wrong header.

```
library(httr)
apiKey <- "XXXXXXXXXXX"
result <- GET("https://rstudioconnect.example.com/__api__/v1/server_settings/r",
  add_headers(Authorization = paste("Key", apiKey))
```