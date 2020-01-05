In certain cases we want to be able persist data between test runs. For example, we might want to compare values from the current test against a previous test. This can be achieved with a simple caching mechanism. In this repository I've provided a Cache.Java class that can persist key/value pairs that can be restored to memory and updated.

Unit tests show how this can be achieved:

    @Test
    public void instantiateCache() {
        Cache cache = new Cache("unitTest");
        assertEquals(cache.getId(), "unitTest");
    }

    @Test
    public void addRetrieveFromCache() throws ItemNotInCacheException {
        Cache cache = new Cache("unitTest");

        // Add an item to the cache and retrieve it
        cache.add("item", "value");
        try {
            assertEquals(cache.get("item"), "value");
        } catch (ItemNotInCacheException e) {
            throw new ItemNotInCacheException("item");
        }
    }

    @Test
    public void deSerializeCacheWhenNotSerialized() {
        Cache cache = new Cache("deserialize");
        try {
            cache.deSerialize();
        } catch (NoCacheException e) {
            assertEquals(e.getMessage(), "deserialize");
        }
    }

    @Test
    public void verifyInvalidKey() {
        Cache cache = new Cache("invalidKey");
        try {
            cache.get("invalid");
        } catch (ItemNotInCacheException e) {
            assertEquals(e.getMessage(), "invalid");
        }
    }

    @Test
    public void verifySerializeDeserialize() throws NoCacheException {
        Cache cache = new Cache("locators");
        cache.serializeCache();
        cache.deSerialize();
    }

