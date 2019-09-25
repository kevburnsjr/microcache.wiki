TTL specifies a default expiration time for cached responses. When the global ttl is set to 10 seconds, any cacheable response will be considered fresh for 10 seconds.

Config Parameter: TTL
```go
microcache.New(microcache.Config{
	TTL: 10 * time.Second,
})
```
Response Header: microcache-ttl
```go
w.Header().Set("microcache-ttl", "10")
```

Recommended: 10 seconds  
Default: 0

