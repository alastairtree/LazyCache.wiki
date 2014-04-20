
To extend the cache or use a cache library other than MemoryCache such as an Sql Server cache (say) just implement ObjectCache and pass it into the constructor.

     // construct our implementation of ObjectCache
     var customObjectCache = new BespokeCache();

     // Pass it into the lazy cache - 
     var cache = new CachingService(customObjectCache);

     // Now when we use cache it will use customObjectCache