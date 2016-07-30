#Welcome to the ResourceLoader wiki!

Resource Loader library contains three main components  

#### 1. ResourceManager
 This class loads all the resources you need from remote server using http/https protocol
 It has two important components one is downloadsManager and  other is CacheManager.
 
 Whenever an url is submitted it checks whether corresponding resource is there in Cache
 using CacheManager. If it doesn’t find resource in cache it checks wether that resource is
 already downloading by DownloadManager. It it doesn’t find then it creates Resource and
 initialises download for that resource. It also add observers for that resource.
 
 If the resource is found in cache , it send back the resource data to observer. If the resource
 is found in DownloadManger  then it adds the observer to resource observer list.
 
 The class takes input of NSURLSessionConfiguration so that you can set your authentication
 and other session related parameters.
 
 You can control async operations  using maxOperationsCount and number of items in cache by
 cacheResourcesCount and by cacheMaxSize

#### 2. DownloadManager

This class fetches all types of data from server using NSURLSession. It controls the download tasks through NSOperationQueue.

#### 3. CacheManager
CacheManager manages cache for all urls. It uses NSCache so that system can free the memory when the memory is tight. An array (lruCacheArray) helps in implementing Least React Used cache.


### Basic Architecture Diagram
 
![Design](https://drive.google.com/open?id=0B_vz4SFNyTw2azd0akh5UXJTQWM)
  
If image is not showing up then [click here](https://drive.google.com/open?id=0B_vz4SFNyTw2azd0akh5UXJTQWM)

###Quick Start

let resourceManager = ResourceManager.init(configuration: nil);
resourceManager.getDataFor("http://example/image.png", withIdentifier:"MYClass",withUrlObserver: self);

Confirm your class to UrlObserverDelegate and implement this method 
func didFetchUrlData(urlString:String, data:NSData?, errorMessage:String)

###Detailed explanation of API's is found in source code
  