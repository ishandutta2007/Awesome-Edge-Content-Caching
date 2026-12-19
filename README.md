# Awesome-Edge-Content-Caching

# Top Edge Content Caching Ecosystem

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on Edge HTTP Accelerators, Reverse Proxy Caches, In-Memory Key-Value Stores, Instant Cache Purging & Distributed CDN Caching*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Edge Content Caching**. These systems cache static assets, dynamic API responses, streaming video segments, and edge-side includes (ESI) close to end users—dramatically reducing origin server load, cutting Time-to-First-Byte (TTFB) latency to single-digit milliseconds, absorbing traffic spikes, and supporting instant tag/surrogate-key purging across global Points of Presence (PoPs).

**Examples** include Cloudflare Cache, Fastly, Varnish Enterprise, Akamai, AWS CloudFront, Bunny.net, Redis Enterprise, KeyCDN, StackPath, and Imperva (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, high-throughput HTTP reverse-proxy caches (Varnish Cache, Apache Traffic Server, NGINX, Caddy/Souin), ultra-fast in-memory key-value caches (Valkey, Dragonfly, KeyDB, Memcached), and distributed cache-coherency layers — ideal for CDN architects, SREs, backend performance engineers, and infrastructure teams.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Cloudflare Cache & CDN](https://cloudflare.com)**  
  Global Anycast edge caching network across 300+ cities featuring Cache Reserve persistent object storage, Tiered Cache, cache tags instant purging, and programmable Cache Rules.

- **[Fastly](https://fastly.com)**  
  Software-defined edge cloud and real-time CDN renowned for sub-150ms global surrogate-key purging, programmable VCL caching logic, request collapsing, and streaming media acceleration.

- **[Varnish Enterprise](https://varnish-software.com)**  
  Commercial high-performance HTTP accelerator and private CDN platform adding Massive Storage Engine (MSE) disk persistence, TLS termination, and high-availability clustering on top of Varnish.

- **[Akamai Intelligent Edge Platform](https://akamai.com)**  
  World's most distributed edge delivery network operating across thousands of ISP edge locations for web performance, adaptive media delivery, and dynamic API caching.

- **[AWS CloudFront](https://amazon.com)**  
  Managed global CDN integrated with AWS Origin Shield, Lambda@Edge, CloudFront Functions, and S3 for low-latency content and dynamic API caching.

- **[Bunny.net (Bunny CDN)](https://bunny.net)**  
  High-performance, developer-friendly global CDN and edge storage platform featuring Perma-Cache geo-replication, Bunny Optimizer, and predictable pay-as-you-go pricing.

- **[Redis Enterprise](https://redis.io)**  
  Managed, active-active geo-distributed in-memory database and caching platform delivering sub-millisecond read/write throughput, CRDT conflict resolution, and Redis-on-Flash tiering.

- **[KeyCDN](https://keycdn.com)**  
  High-speed European-headquartered Content Delivery Network offering HTTP/3, Brotli compression, Shield origin protection, instant cache purging, and real-time log forwarding.

- **[StackPath (Edge Delivery & Caching Architecture)](https://stackpath.com)**  
  Edge-centric CDN and caching architecture engineered around distributed edge PoPs, custom cache-control rules, and Anycast traffic routing.

- **[Imperva Content Delivery Network](https://imperva.com)**  
  Security-first global CDN combining intelligent static/dynamic edge caching, load balancing, and inline WAF/DDoS protection.

## Open-Source GitHub Projects

- **[Varnish Cache (`varnishcache/varnish-cache`)](https://github.com)**  
  Flagship open-source HTTP reverse-proxy cache engineered specifically for content-heavy dynamic websites and APIs, featuring the flexible Varnish Configuration Language (VCL) and request coalescing.

- **[Apache Traffic Server (ATS)](https://github.com)**  
  High-performance, modular, multi-threaded open-source forward and reverse HTTP caching proxy trusted by major CDNs and telecom operators to handle tens of gigabits per second per node.

- **[Valkey](https://github.com)**  
  Linux Foundation-backed, BSD-licensed open-source fork of Redis delivering multi-threaded in-memory key-value caching, cluster sharding, and sub-millisecond latency.

- **[Dragonfly (`dragonflydb/dragonfly`)](https://github.com)**  
  Modern, ultra-fast open-source in-memory datastore drop-in compatible with Redis and Memcached APIs—utilizing shared-nothing multi-core architecture and Dashtable memory efficiency.

- **[KeyDB](https://github.com)**  
  High-performance, multi-threaded open-source fork of Redis maintained by Snap offering active-active replication, sub-millisecond latency, and drop-in Redis protocol compatibility.

- **[Memcached](https://github.com)**  
  Battle-tested, ultra-lightweight, multi-threaded open-source distributed memory object caching system powering high-scale web platforms for decades.

- **[NGINX (`nginx/nginx` with `proxy_cache`)](https://github.com)**  
  Ubiquitous open-source high-concurrency web server and reverse proxy featuring battle-tested disk/memory HTTP caching (`proxy_cache`), stale-while-revalidate, and microcaching.

- **[OpenResty](https://github.com)**  
  Dynamic web platform bundling NGINX with LuaJIT, enabling programmable edge caching rules, dynamic cache key computation, and shared memory (`lua_shared_dict`) counters.

- **[Souin (HTTP Cache for Caddy, Traefik, KrakeD & NGINX)](https://github.com)**  
  RFC-compliant open-source HTTP cache middleware written in Go supporting `Cache-Control`, `Stale-While-Revalidate`, surrogate-key tag invalidation, and distributed backends (Olric, Otter, Redis).

- **[Caddy (with Cache Handler)](https://github.com)**  
  Modern, memory-safe open-source web server written in Go featuring automatic HTTPS/HTTP3 and pluggable distributed HTTP caching middleware.

- **[Pingora (Cloudflare)](https://github.com)**  
  High-performance, memory-safe open-source programmable proxy framework written in Rust by Cloudflare to replace NGINX at massive edge scale with custom caching and load-balancing pipelines.

- **[Envoy Proxy](https://github.com)**  
  CNCF graduated cloud-native edge and service proxy featuring an extensible HTTP caching filter, request hedging, and fine-grained rate limiting.

- **[Squid Cache](https://github.com)**  
  Classic, full-featured open-source caching proxy for HTTP, HTTPS, and FTP supporting hierarchical cache peering (ICP/HTCP), ACLs, and bandwidth optimization.

- **[Groupcache (Google)](https://github.com)**  
  Distributed in-process caching and cache-filling library written in Go that eliminates thundering herds via singleflight request deduplication without needing a separate cache server.

- **[Garnet (Microsoft Research)](https://github.com)**  
  Remote cache-store written in C#/.NET by Microsoft Research offering RESP protocol compatibility, high throughput, low tail latency, and tiered memory/storage support.

- **[Kvrocks (Apache Kvrocks)](https://github.com)**  
  Open-source distributed key-value database compatible with the Redis protocol and backed by RocksDB SSD storage—dramatically cutting RAM costs for massive edge caches.

- **[Pika](https://github.com)**  
  Open-source Redis-compatible persistent storage engine designed to hold hundreds of gigabytes to terabytes of cached data on NVMe SSDs while preserving Redis data structures.

- **[ProxySQL](https://github.com)**  
  High-performance open-source protocol-aware proxy for MySQL/MariaDB featuring built-in query result caching, connection pooling, and read/write splitting at the application edge.

- **[Readyset](https://github.com)**  
  Lightweight open-source SQL caching engine written in Rust that sits in front of PostgreSQL or MySQL, incrementally maintaining materialized query results in memory for sub-millisecond reads.

- **[NATS Key-Value Store (`nats-io/nats-server`)](https://github.com)**  
  Ultra-fast open-source distributed messaging system featuring replicated, edge-syncable Key-Value buckets ideal for distributing edge configuration and cache invalidation events globally.

### Additional Strong Open-Source Options

- **[Otter (`maypok86/otter`)](https://github.com)** — Lockless, ultra-fast in-memory Go caching library implementing the S3-FIFO/W-TinyLFU eviction policy with zero contention.
- **[Caffeine (`ben-manes/caffeine`)](https://github.com)** — High-performance, near-optimal in-memory caching library for Java utilizing Window TinyLFU eviction for maximum hit ratios.
- **[Moka (`moka-rs/moka`)](https://github.com)** — Fast, concurrent in-memory caching library for Rust inspired by Java's Caffeine with time-to-live (TTL) and time-to-idle (TTI) expiration.
- **[Olric](https://github.com)** — Distributed, embeddable in-memory key-value store and cache written in Go with consistent hashing and Raft-based cluster discovery.
