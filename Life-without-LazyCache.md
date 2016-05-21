Imagine you were caching all the products in your e-commerce website to make the shopping pages load faster

If you have ever added caching to a c# application you probably wrote something like this. Later we show you a better way.

    // Get the cache
    ObjectCache cache = MemoryCache.Default;

    //check if we have fetched the products before
    var products = cache["all-products"] as ICollection<Product>;

    if (products == null) // More than one thread can get inside here before products are cached!
    {
        // Products not cached so fetch them
        products = dbContext.Products.ToList();

        // Add them to the cache for later
        cache["all-products"] = products;
    }

    // Now actually do something with the products...


We can get rid of all this repetitive boilerplate code and fix the problem with multiple threads loading the products from the database several times in a high traffic website by using LazyCache.


