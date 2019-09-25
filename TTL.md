TTL specifies a default ttl for cached responses.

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

