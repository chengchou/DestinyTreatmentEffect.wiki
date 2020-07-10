This tutorial teaches how to obtain data by connecting an API with R.
This is suitable for people like myself, who are familiar with R, but unfamiliar with API.
The goal is that after reading this article, readers can write their own R function that can download data from from API.
The downloaded data are in JSON (read Jason) format.
The __XYZ page__ collects the tips that are useful for cleaning the downloaded JSON data.

API is an interface connecting developers (researchers) and the website that host data.
Different websites have different configurations of their APIs.
This introduction uses the game studio [Bungie's API](https://bungie-net.github.io) as an example.

# Read Documentation of an API
A well maintained API has documentation that directs developers to find the information or execute some actions.
Having a quick look of the documentation is essential to get started.

In my Bungie's example, this [gigantic file](https://bungie-net.github.io) (call it Bungie-Doc) is the documentation of bungie.net API. 
This shorter [documentation](https://www.bungie.net/platform/destiny2/help/) (call it Destiny-Doc), which is basically one section of Bungie-Doc, lists the information about the video game Destiny 2 API. 
The difference is that bungie.net API provides services not only to Destiny 2 game but also to other things like Bungie.net forum.

A big part of the documentation is a list of __endpoints__.
To explain endpoint, note that the website is just a remote computer that contains tons of data, like our own laptop.
To read one file in our computer, we need to know the directory pointing to the file.
The directory on the internet is just URL or web address.
We typically view the file hosted by a remote computer by typing the URL in a web browser.
The following looks like a web address---and it is.
```
https://www.bungie.net/Platform/Destiny2/Milestones/
```
Copy-and-paste this URL to the browser, we can visit the corresponding website, though it looks messy.
The above web address indeed consists of two _endpoints_ of Bungie's API.
The first is _server endpoint_, which is just like the root path of your computer. Open `https://bungie-net.github.io` and search "Server Endpoint".
```
https://www.bungie.net/Platform
```
The rest `Destiny2/Milestones` is the endpoint (which can be understood as subdirectory) pointing to the public information about currently available Milestones in Destiny 2 game.
Open `https://bungie-net.github.io` and search "Destiny2/Manifest".

In summary, an endpoint can be viewed directories to a remote computer.
By visiting endpoints, you can find information (e.g., game character information) or take some action (e.g., equip a list of weapons).
Unlike web address, endpoints of an API could have __parameters__.
By specifying the parameter values, we can easily specify the particular website to visit.

# Connect Bungie's API

After getting familiar with the documentation, we are ready to connect to Bungie's API.
We are going to need the R package `httr` to work with API. 
Reading the [quick-start guide](https://cran.r-project.org/web/packages/httr/vignettes/quickstart.html) of `httr` is useful.
In my Github repository, the function `bungie_api` defined in `BehindScene/bungie_api.R` shows how to extract data from Bungie's API.

The goal of this section is to understand the following codes.
Given an API key (see below), the following will return the summary profile of my game character in the video game Destiny 2.

```R
# DO NOT RUN---you need to your own apiKey#
library(httr)
source("https://gist.githubusercontent.com/chengchou/1228307bb79f07583d79f4be8f60f1bd/raw/eb86d93e4b394bb6b1c6f554d08401140e1e09f9/uri_param.R")
# Step 1: Path of endpoint
path1 <- "{membershipType}/Profile/{destinyMembershipId}/Character/{characterId}/"
# Step 2: Specify a list of path parameters (if necessary)
para1 <- list(
  membershipType = 2,
  destinyMembershipId = "4611686018460891184",
  characterId = "2305843009612934251"
)
# Step 3: change the endpoint path to capture the path parameters
path2 <- uri_param(path1, para1)
# Step 4: create URL by combining the root path, endpoint path (with path
# parameters), and assign query parameters.
url1 <-  modify_url(url = "https://", 
  hostname = "www.bungie.net/Platform/Destiny2",
  path = path2,
  query = list(components = 200)
)
# Step 5: use GET to specify header parameters, and obtain data from API
r <- GET(
  url1,
  add_headers("X-Api-Key" = apiKey)
)
```

## Get an `apiKey`. 
Bungie-Doc states "every request requires an API key. To get an API key, register a new application at https://www.bungie.net/en/Application." 
This step might be optional for other API. We need to the documentation to know that.

<img src="https://raw.githubusercontent.com/chengchou/DestinyTreatmentEffect/master/Img/BungieAPIKey.png" width="150">

## Two verbs `GET` and `POST`.
API is the interface for sending requests and obtaining information from a website, there are primarily four methods (which are usually called _verbs_) `GET`, `POST`, `PUT`, and `DELETE`.
For Bungie's API for Destiny 2, there are only `GET` and `POST`.
- `GET` is to retrieve data from a specified endpoint. (Example: Returns a list of Destiny memberships given a full Gamertag or PSN ID.)
- `POST` is to submit data to be processed to a specified endpoint. (Example: Transfer an item to/from your vault.)
- `PUT` is to update a specified resource.
- `DELETE` is apparently to delete a specified resource.
We can use `httr` package to make `GET` and `POST` etc. requests for Bungie's API.
Step 5 of my codes snippet used `GET`:

```R
# Step 5: use GET to specify header parameters, and obtain data from API
r <- GET(
  url1,
  add_headers("X-Api-Key" = apiKey)
)
```

In the above, the function `GET` requires two arguments `url1` and `add_headers("X-Api-Key" = apiKey)`.
`url1` are URL characters that tells `GET` where to find the data.
`add_headers("X-Api-Key" = apiKey)` is a parameter that tells `GET` what is our API key.
The variable `apiKey` contains the API key.

### Parameters
Step 1 of my code snippet is to specify the endpoint of interest.

```R
# Step 1: Path of endpoint
path1 <- "{membershipType}/Profile/{destinyMembershipId}/Character/{characterId}/"
```

[https://bungie-net.github.io/#Destiny2.GetCharacter](https://bungie-net.github.io/#Destiny2.GetCharacter) is the reference of this endpoint.
These fields like `{membershipType}` surrounded by braces are called URI (Uniform Resource Identifier)---not URL.
They are just placeholders for certain information.
They are _path parameters_.
We have to specify these URI parameters in order to visit this endpoint.
For example, if I replace `{membershipType}` with `2` (stands for PSN account---the documentation told me so), I tell the API that membership type is PSN.
If I replace `{displayName}` with my PSN name `semibruin`, I tell the API that I am looking for `semibruin`.

We have seen the example of path parameters.
Parameters are options that we can send to an endpoint to specify the response.
There are four types of parameters: header parameters, path parameters, query string parameters, and request body parameters. 
`"X-Api-Key" = [YourApiKey]` is one example of header parameters.
This [web page](https://idratherbewriting.com/learnapidoc/docapis_doc_parameters.html) is a good reference for this topic.

- _Header parameters_ are parameters that are included in the request header. They are usually related to authorization, such as `"X-Api-Key" = [YourApiKey]` in Bungie's example.
- _Path parameters_ are parameters within the path of the endpoint, before the query string `(?).` These are usually set off within curly braces, such as `/Destiny2/SearchDestinyPlayer/{membershipType}/{displayName}/`.
- _Query parameters_ are the query string of the endpoint, after the (`?`). Typical examples are `/surfreport/{beachId}?days=3&units=metric&time=1400`. Note that `{beachId}` is a path parameter. `days`, `units`, `time` are query parameters.
- _Request body parameters_ are included in the request body.

The endpoint
```
Destiny2/{membershipType}/Profile/{destinyMembershipId}/Character/{characterId}/
```
returns character information for the supplied character.
To visit this endpoint, we must specify header parameters, path parameters, and query parameters.

<img src="https://raw.githubusercontent.com/chengchou/DestinyTreatmentEffect/master/Img/Parameters.png" width="150">

### Two functions `modify_url` and `uri_param`
We will use `httr::modify_url` to specify query parameters, and use [`uri_param`](https://gist.github.com/chengchou/1228307bb79f07583d79f4be8f60f1bd) to specify path parameters.

Below we use the endpoint `Destiny2/{membershipType}/Profile/{destinyMembershipId}/Character/{characterId}/` as one example.

#### Path parameters
To assign path parameters, I have written a new function `uri_param(path, params)`, which can be downloaded [here](https://gist.github.com/chengchou/1228307bb79f07583d79f4be8f60f1bd).
In `httr`, the parameters (path and query) are `list` object in R.
For example, there are three path parameters in the following endpoint:
```
{membershipType}/Profile/{destinyMembershipId}/Character/{characterId}/
```
They are `membershipType`, `destinyMembershipId`, and `characterId`.
To set them, we will use the following list,
```R
para1 <- list(
  membershipType = 2,
  destinyMembershipId = "4611686018460891184",
  characterId = "2305843009612934251"
)
```
I know the values of these parameters by first searching my character. The point is that we need to use a list to specify parameters.

To set path parameters, we just need to replace the parameters in the above "generic" endpoint with their values in our list `para1`.
This is what step 3 of my code snippet did.
```R
# > print(url0)
# [1] "https://Platform/Destiny2/{membershipType}/Profile/{destinyMembershipId}/Character/{characterId}/"
url1 <- uri_param(url0, para1) # if params = NUll, just return url0
# > print(url1)
# [1] "https://Platform/Destiny2/2/Profile/4611686018460891184/Character/2305843009612934251/"
```

#### Query parameters
In addition, we need to specify query parameters.
The [documentation](https://bungie-net.github.io/#Destiny2.GetCharacter) tells us that the query parameter name is `components`.
Similar to path parameters, we specify query parameter by list.

```R
list(components = 200)
```

According to the documentation, I know that when `components = 200`, the endpoint returns "summary info about each of the characters in the profile."
To assign query parameters, we will use `httr::modify_url`. `modify_url` modifies URL (hence endpoint as a special case) by accepting parameters.
Unfortunately, `modify_url` is barely documented.
The following lines help me understand some pitfalls of using it.
The basic usage of `modify_url` is `modify_url(url = "https://blar blar", path = "blar/blar", ...)`, where `...` are some parameters.

Try first
```R
path0 <- "https://www.bungie.net/Platform/Destiny2"
path <- "{membershipType}/Profile/{destinyMembershipId}/Character/{characterId}/"
url0 <-  modify_url(url = path0, path = path)
# The output of url0 is NOT what I expected:
# > print(url0)
# [1] "https://www.bungie.net/{membershipType}/Profile/{destinyMembershipId}/Character/{characterId}/"
```

The first __pitfall__ is that "modify_url" IGNORE EVERYTHING AFTER the bare web address `https://www.bungie.net` (root).
We should use

```R
path0 <- "https://www.bungie.net/"
path <- "/Platform/Destiny2/{membershipType}/Profile/{destinyMembershipId}/Character/{characterId}/"
url0 <-  modify_url(url = path0, path = path)
# > print(url0)
# [1] "https://www.bungie.net/Platform/Destiny2/{membershipType}/Profile/{destinyMembershipId}/Character/{char acterId}/"
```

Alternatively, we can let `url = "https://"` to specify that the protocol of connection is http (not ftp or etc.). Then use `hostname` to specify the root path.

```R
path1 <- "{membershipType}/Profile/{destinyMembershipId}/Character/{characterId}/"
url1 <-  modify_url(url = "https://", hostname = "www.bungie.net/Platform/Destiny2", path = path1)
# > print(url1)
# [1] "https://www.bungie.net/Platform/Destiny2/{membershipType}/Profile/{destinyMembershipId}/Character/{char acterId}/"
path2 <- "/{membershipType}/Profile/{destinyMembershipId}/Character/{characterId}/"
url2 <-  modify_url(url = "https://", hostname = "www.bungie.net/Platform/Destiny2", path = path2)
# also works. We can be careless about the slash at the beginning of "path".
```

To specify query parameter `list(components = 200)`, we use `query` argument of `modify_url`.
This is what I wrote in Step 4 of my code snippet.

```R
# DO NOT RUN.
# NOTE: path2 was defined in step 3.
# Step 4: create URL by combining the root path, endpoint path (with path
# parameters), and assign query parameters.
url1 <-  modify_url(url = "https://", 
  hostname = "www.bungie.net/Platform/Destiny2",
  path = path2,
  query = list(components = 200)
)
```

The printout of the above `url1` is the following
```
https://www.bungie.net/Platform/Destiny2/2/Profile/4611686018460891184/Character/2305843009612934251/?components=200"
```
Note how path and query parameters change the URL.

### Header parameters: authorization
The last step 
```R
# Step 5: use GET to specify header parameters, and obtain data from API
r <- GET(
  url1,
  add_headers("X-Api-Key" = apiKey)
)
```
involves the header parameters `"X-Api-Key"`.
The option `add_headers("X-Api-Key" = [YourApiKey])` is necessary, and it is Bungie API specific.
_HTTP headers_ are meta-data associated with the API request and response. Headers carry information for request and response body, request authorization, response caching, response cookies etc.
To add header information in `httr::GET`, use `add_headers("Header name" = "Head value")`.
Different API providers have different security settings.
To use Bungie's API, we have to provide X-Api-Key every time.
The other API providers may have different security restrictions.
On the internet, it is common to see the following security setting for using API while using `httr`:

```R
add_headers(Authorization = paste("Key", apiKey) 
```

This does not work with Bungie because of the wrong header. Bungie requires X-API-Key as headers

<img src="https://raw.githubusercontent.com/chengchou/DestinyTreatmentEffect/master/Img/Header.png" width="150">
