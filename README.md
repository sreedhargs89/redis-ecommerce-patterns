# Redis E-commerce Patterns

Production-ready Redis patterns for e-commerce applications. This repository demonstrates how major e-commerce platforms like Amazon use Redis for session management, caching, inventory tracking, recommendations, and real-time analytics.

## Architecture Overview

This repository showcases Redis implementations for:
- **Session Management**: User sessions and shopping carts
- **Caching Layer**: Product catalogs and search results  
- **Inventory Management**: Real-time stock tracking
- **Recommendations**: User behavior and collaborative filtering
- **Rate Limiting**: API security and fraud prevention
- **Real-time Features**: Flash sales and notifications
- **Analytics**: Performance metrics and conversion tracking

## Quick Start

### 1. Start Redis and Redis Insight
```bash
docker-compose up -d
```

This starts:
- Redis server on `localhost:6379`
- Redis Insight dashboard on `http://localhost:8001`

### 2. Install Python Dependencies
```bash
pip install -r requirements.txt
```

### 3. Run E-commerce Demonstrations

#### Core Redis Operations
```bash
python3 simple_redis_operations.py
```

#### Advanced Data Structures
```bash
python3 complex_redis_operations.py
```

#### Performance Testing
```bash
python3 bulk_redis_operations.py
```

#### **Production E-commerce Patterns (Main Focus)**
```bash
python3 ecommerce_redis_patterns.py
```

## E-commerce Patterns Implemented

### Session & User Management
- **User Sessions**: Secure session storage with TTL
- **Shopping Carts**: Persistent cart state across sessions
- **User Preferences**: Personalization data storage

### Product & Catalog Management
- **Product Caching**: High-performance product detail caching
- **Search Results**: Optimized search result caching
- **Inventory Tracking**: Real-time stock management with atomic operations
- **Price Management**: Dynamic pricing with sorted sets

### Recommendations & Analytics
- **User Behavior Tracking**: Recently viewed, purchase history
- **Collaborative Filtering**: "Users who bought this also bought"
- **Popular Products**: Trending items and rankings
- **Real-time Analytics**: Conversion funnels and performance metrics

## Redis Insight Dashboard

Access the Redis Insight dashboard at `http://localhost:8001`

### Features Demonstrated:
1. **Browser**: Explore all keys and data structures visually
2. **Workbench**: Run Redis commands interactively
3. **Analysis**: Memory usage and key statistics
4. **Monitoring**: Real-time performance metrics

### Connecting to Redis in Insight:
1. Open `http://localhost:8001`
2. Click "Add Database"
3. Enter:
   - Host: `redis-server` (or `localhost`)
   - Port: `6379`
   - Database Alias: `Redis Learning`

## Data Patterns Demonstrated

### User Management System
```
user:{id}                 -> Hash with user details
city:{city}:users        -> Set of user IDs in each city
dept:{department}:users  -> Set of user IDs in each department
users_by_salary         -> Sorted set ranked by salary
users_by_age           -> Sorted set ranked by age
```

### E-commerce Patterns
```
product:{id}:tags       -> Set of product tags
popular_products       -> Sorted set by view count
activity_feed         -> List of recent activities
task_queue           -> List used as FIFO queue
```

## Performance Results

With 5,000 user records:
- **Insertion Rate**: ~26,000 records/second (using pipeline)
- **Single Lookup**: ~0.3ms
- **Range Query**: ~1.2ms
- **Pattern Matching**: ~3.7ms
- **Memory Usage**: ~4.75MB

## Redis Commands Cheat Sheet

### Basic Operations
```bash
SET key value          # Store string
GET key               # Retrieve string
DEL key               # Delete key
EXISTS key            # Check if key exists
TTL key               # Get time to live
```

### Hashes
```bash
HSET user:1 name "John" age 30
HGET user:1 name
HGETALL user:1
```

### Lists
```bash
LPUSH queue task1     # Push to front
RPOP queue           # Pop from back
LRANGE queue 0 -1    # Get all items
```

### Sets
```bash
SADD tags:product1 electronics mobile
SMEMBERS tags:product1
SINTER tags:product1 tags:product2
```

### Sorted Sets
```bash
ZADD leaderboard 100 player1 200 player2
ZREVRANGE leaderboard 0 2 WITHSCORES
ZRANK leaderboard player1
```

## Cleanup

To stop and remove all containers:
```bash
docker-compose down
```

To also remove the data volumes:
```bash
docker-compose down -v
```

## Next Steps

1. Explore the Redis Insight dashboard
2. Try different query patterns
3. Experiment with Redis pub/sub
4. Learn about Redis modules (RedisJSON, RedisGraph, etc.)
5. Study Redis clustering and high availability

## Useful Resources

- [Redis Documentation](https://redis.io/docs/)
- [Redis Commands](https://redis.io/commands/)
- [Redis Best Practices](https://redis.io/docs/management/optimization/)
- [Redis Data Types](https://redis.io/docs/data-types/)