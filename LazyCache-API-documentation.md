[What's wrong with ObjectCache - Adding caching without LazyCache](Life-without-LazyCache)

## Geting started with LazyCache
The best way to use LazyCache is through the GetOrAdd method. It uses generics to save you any type casting hassle and a Func to ensure you only call you cacheable delegate once.
    
    // Create the cache
    IAppCache cache = new CachingService();

     // Get all products from the cache, or get from db and cache results
     var products = cache.GetOrAdd("all-products", () => dbContext.Products.ToList());

## Add an item to the cache manually for the default duration (20 mins)
Most of the time all you need is GetOrAdd but sometimes you might need to force an item into the cache

    // Get the cache
    IAppCache cache = new CachingService();

    // Get all products from db
    var products = dbContext.Products.ToList();

    // Add them to the cache so we can retrieve them up to 20 mins later
    cache.Add("all-products", products);