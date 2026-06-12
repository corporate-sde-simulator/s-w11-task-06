# Beginner Explanatory Guide: SEC-304: Find and Fix Memory Leak in Cache Service

> **Task Type**: Service Task  
> **Domain/Focus**: Python fundamentals, Memory Management, Caching Mechanisms

---

## 1. The Goal (In-Depth Beginner Explanation)

### The Core Problem
The task at hand involves addressing a significant issue within the cache service of an application. Currently, the cache service is designed to store data temporarily for quick access, but it has a critical flaw: it does not have a limit on the amount of data it can store. This means that as more data is added, the memory usage of the application continues to grow indefinitely. After 24 hours, the cache consumes 4GB of memory, and after 48 hours, the server runs out of memory (OOM - Out Of Memory), causing it to crash. This situation is detrimental because it can lead to service downtime, negatively impacting users who rely on the application for timely data retrieval.

The root cause of this problem lies in the absence of an eviction policy, which is a mechanism that removes old or less frequently accessed data from the cache to make room for new data. Without this policy, expired entries remain in the cache, leading to wasted memory and ultimately crashing the server. Fixing this issue is crucial not only for maintaining the performance and reliability of the application but also for ensuring a smooth user experience.

### Jargon Buster (Key Terms Explained)
* **Memory Leak**: A memory leak occurs when a program allocates memory but fails to release it back to the system after it is no longer needed. For example, if a cache service keeps adding new entries without removing old ones, it consumes more memory over time, leading to a memory leak.

* **Eviction Policy**: An eviction policy is a strategy used in caching systems to determine which data should be removed when the cache reaches its maximum capacity. A common policy is Least Recently Used (LRU), which removes the least recently accessed items first. For instance, if a cache can hold 100 items and a new item is added when it already has 100, the item that hasn't been accessed for the longest time will be removed.

* **TTL (Time To Live)**: TTL is a setting that defines how long a piece of data should remain in the cache before it is considered expired and eligible for removal. For example, if an entry has a TTL of 300 seconds, it will be removed from the cache 5 minutes after it is added.

* **Cache Hit and Miss**: A cache hit occurs when a requested item is found in the cache, allowing for quick retrieval. A cache miss happens when the item is not found in the cache, requiring the system to fetch it from a slower data source, such as a database. For example, if a user requests data that is already in the cache, it is a hit; if the data is not there, it is a miss.

### Expected Outcome
After implementing the solution, the cache service should function efficiently without consuming excessive memory. The expected behavior includes:

- **Before**: The cache grows indefinitely, leading to high memory usage and eventual server crashes. Expired entries remain in the cache, and cache statistics inaccurately report zero evictions.
  
- **After**: The cache has a maximum size limit, and it employs an LRU eviction policy to remove the least recently used entries when the limit is reached. Expired entries are cleaned up regularly, and cache statistics accurately reflect the current state, including the number of evictions.

---

## 2. Related Coding Concepts & Syntax (50% Theory, 50% Practice)

### Concept 1: Caching Mechanisms
#### 📘 Theoretical Overview (50%)
Caching is a technique used to store frequently accessed data in a temporary storage area (the cache) to speed up data retrieval. It reduces the time and resources needed to fetch data from slower storage systems, such as databases. Without caching, every request for data would require a trip to the database, which can be slow and resource-intensive.

The core mechanism of caching involves storing key-value pairs, where the key is a unique identifier for the data, and the value is the data itself. When a request is made, the cache is checked first. If the data is found (a cache hit), it is returned quickly. If not (a cache miss), the data is fetched from the database, stored in the cache for future requests, and then returned.

#### 💻 Syntax & Practical Examples (50%)
* **Language Syntax**:
  ```python
  class CacheService:
      def __init__(self, max_size=1000):
          self.cache = {}  # Dictionary to store cached items
          self.max_size = max_size  # Maximum size of the cache
  ```

* **Real-World Application**:
  ```python
  def get(self, key):
      if key in self.cache:  # Check if the key exists in the cache
          return self.cache[key]  # Return the cached value
      else:
          # Fetch from database (not shown here)
          value = fetch_from_database(key)
          self.set(key, value)  # Store in cache for future use
          return value
  ```

---

## 3. Step-by-Step Logic & Walkthrough

1. **Step 1: Locate and Analyze the Target File**
   * Navigate to the `cacheService.py` file within the `s-w11-task-06` folder. This file contains the implementation of the cache service.
   * Focus on the `set`, `cleanup_expired`, and `get_stats` methods, as these are where the memory leak and eviction logic need to be addressed.

2. **Step 2: Input Verification & Validation**
   * Ensure that the `max_size` parameter is set correctly when initializing the `CacheService`. Check if the `ttl` (time to live) is being applied correctly when setting cache entries.

3. **Step 3: Core Implementation / Modification**
   * Modify the `set` method to enforce the maximum size of the cache. If the cache exceeds `max_size`, implement an LRU eviction strategy to remove the least recently used item.
   * Update the `cleanup_expired` method to correctly identify and remove expired entries from the cache.

4. **Step 4: Output Verification & Testing**
   * Run the existing tests in `test_cache.py` to ensure that the modifications work as intended. Verify that the cache size does not exceed the maximum limit and that expired entries are cleaned up properly.

---

## 4. Detailed Walkthrough of Test Cases

### Test Case 1: Standard / Success Case
* **Description**: This test checks if the cache enforces the maximum size limit correctly.
* **Inputs**:
  ```json
  {
      "max_size": 3,
      "entries": [
          {"key": "key0", "value": "val0"},
          {"key": "key1", "value": "val1"},
          {"key": "key2", "value": "val2"},
          {"key": "key3", "value": "val3"}
      ]
  }
  ```
* **Step-by-Step Execution Trace**:
  1. The `CacheService` is initialized with a `max_size` of 3.
  2. Four entries are added to the cache.
  3. The cache checks its size after each addition.
  4. When the fourth entry is added, the cache evicts the least recently used entry (the first one added).
* **Expected Output**: The cache size should be 3, confirming that the eviction policy is functioning correctly.

### Test Case 2: Edge Case / Validation Fail
* **Description**: This test checks the behavior of the cache when trying to retrieve an expired entry.
* **Inputs**:
  ```json
  {
      "key": "expired_key",
      "value": "expired_value",
      "ttl": 0
  }
  ```
* **Step-by-Step Execution Trace**:
  1. An entry is added to the cache with a TTL of 0 seconds.
  2. After a short delay, an attempt is made to retrieve the entry.
  3. The `get` method checks if the entry exists and finds that it has expired.
  4. The method returns `None`, indicating that the entry is no longer valid.
* **Expected Output**: The output should be `None`, confirming that expired entries are not returned from the cache.