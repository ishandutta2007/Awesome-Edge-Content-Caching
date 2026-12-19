<p align="center">
  <img src="assets/banner.svg" alt="Awesome Edge Content Caching Banner" width="100%"/>
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Edge-Content-Caching/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Edge-Content-Caching?style=flat-square" alt="GitHub_Stars"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Edge-Content-Caching/commits/main"><img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Edge-Content-Caching?style=flat-square" alt="Last commit"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Edge-Content-Caching/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# ⚡ Awesome Edge Content Caching

> **The Definitive Curated Guide to Edge Content Caching, HTTP Accelerators, Reverse Proxy Caches, In-Memory Key-Value Stores & Global CDNs (2026)**

*Focused on Edge HTTP Accelerators, Reverse Proxy Caches, In-Memory Key-Value Stores, Instant Cache Purging, Sub-Millisecond TTFB & Distributed CDN Caching*  

**Last updated: December 2026**

This repository tracks notable **SaaS/commercial CDN platforms** and **open-source edge caching projects**. These systems cache static assets, dynamic API responses, streaming video segments, and edge-side includes (ESI) close to end users—dramatically reducing origin server load, cutting Time-to-First-Byte (TTFB) latency to single-digit milliseconds, absorbing traffic spikes, and supporting instant tag/surrogate-key purging across global Points of Presence (PoPs).

**Commercial & SaaS Leaders** include AWS CloudFront, Cloudflare Cache & CDN, Akamai, Imperva, Redis Enterprise, Fastly, Varnish Enterprise, Bunny.net, and KeyCDN.

**Open-Source Emphasis**: This section is heavily expanded with every major active project for self-hosting, high-throughput HTTP reverse-proxy caches (Caddy, NGINX, Envoy, Pingora, Varnish Cache, Apache Traffic Server, HAProxy, Traefik, Souin), ultra-fast in-memory key-value caches (Redis, Dragonfly, Valkey, KeyDB, Memcached, Garnet), and distributed/in-process cache layers (Caffeine, Groupcache, BigCache, Ristretto, Moka, Otter, Olric) — ideal for CDN architects, SREs, backend performance engineers, and infrastructure teams.

🤝 **Contributions welcome!** Open a PR to add or update entries. Keep descriptions factual and link to official sites or GitHub repositories.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚖️ Disclaimer](#️-disclaimer)



## 📊 Sector Overview & Market Dynamics

The global Content Delivery Network (CDN) and edge content caching market is valued at **$25.8B–$28.5B** in 2025–2026 (with the dedicated edge caching/CDN segment at **$4.7B–$7.85B**), growing at a **9.3%–16.2% CAGR** driven by 4K/8K streaming, AI API semantic caching, and low-latency edge compute. The sector is **moderately-to-highly concentrated** at the top—dominated by hyperscalers and global edge leaders (AWS, Cloudflare, Akamai) controlling the majority of enterprise traffic—while a vibrant long tail of specialized, developer-focused providers (Bunny.net, KeyCDN, Varnish) competes on predictable pricing and regional performance.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Company Size (Revenue / Valuation) | Starting Price | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[AWS CloudFront](https://amazon.com)** | Managed global CDN integrated with AWS Origin Shield, Lambda@Edge, CloudFront Functions, and S3 for low-latency content and dynamic API caching. | **~$184B** annualized AWS revenue run-rate ($128.7B in 2025) | **$0.085/GB** (first 10 TB in NA/EU after free tier) | **Free Forever:** 1 TB/month data transfer out, 10M HTTP/HTTPS requests/month, 2M CloudFront Function invocations/month |
| **[Cloudflare Cache & CDN](https://cloudflare.com)** | Global Anycast edge caching network across 300+ cities featuring Cache Reserve persistent object storage, Tiered Cache, cache tags instant purging, and programmable Cache Rules. | **~$125B** market cap (~$2.7B–$2.99B 2026 revenue run-rate) | **$20/month** (Pro plan, billed annually; $25/mo month-to-month) | **Free Forever:** Unmetered standard HTML/web bandwidth, 3 Page Rules, 5 WAF custom rules, 100k Workers requests/day, 500 Pages builds/mo |
| **[Akamai Intelligent Edge Platform](https://akamai.com)** | World's most distributed edge delivery network operating across thousands of ISP edge locations for web performance, adaptive media delivery, and dynamic API caching. | **~$15.8B** market cap (~$4.45B 2026 projected revenue) | **~$0.01–$0.035/GB** (high-volume enterprise contracts); **$5/month** (Akamai Connected Cloud VPS) | **Promotional Trial:** $100 credit for new Akamai Connected Cloud accounts; Enterprise CDN PoC trials available via sales |
| **[Imperva Content Delivery Network](https://imperva.com)** | Security-first global CDN combining intelligent static/dynamic edge caching, load balancing, and inline WAF/DDoS protection. | **$3.6B** acquisition by Thales (~$500M annual revenue) | **~$59/month** (historical basic tier) or **$1.37/hr** (~$1,000+/mo on AWS Marketplace) | **30-day Free Trial:** Full Cloud WAF & Secure CDN suite, capped at 100 Mbps bandwidth (traffic null-routed if exceeded) |
| **[Redis Enterprise](https://redis.io)** | Managed, active-active geo-distributed in-memory database and caching platform delivering sub-millisecond read/write throughput, CRDT conflict resolution, and Redis-on-Flash tiering. | **$2B** valuation (>$300M ARR) | **$5/month** (Essentials 250 MB shared); **$200/month** minimum (Pro dedicated, $0.014/hr) | **Free Forever:** 30 MB memory, 100 ops/sec, 30 concurrent connections, 5 GB/month bandwidth, 1 database |
| **[Fastly](https://fastly.com)** | Software-defined edge cloud and real-time CDN renowned for sub-150ms global surrogate-key purging, programmable VCL caching logic, request collapsing, and streaming media acceleration. | **~$719M** TTM revenue ($624M in 2025) | **$50/month** minimum spend (after free tier; $0.12/GB NA/EU, $0.01/10k requests) | **Free Forever:** 100 GB/month bandwidth, 1M requests/month, 5 TLS domains, 100k Image Optimizer requests/month |
| **[StackPath (Edge Delivery & Caching Architecture)](https://stackpath.com)** | Edge-centric CDN and caching architecture engineered around distributed edge PoPs, custom cache-control rules, and Anycast traffic routing. *(Note: CDN service permanently shut down)* | **~$65M** historical annual revenue ($396M equity raised) | **~$10–$15/month** (historical entry tier prior to shutdown) | **No Free Trial** (historically offered low-cost 1 TB entry plans without a free trial prior to shutdown) |
| **[Varnish Enterprise](https://varnish-software.com)** | Commercial high-performance HTTP accelerator and private CDN platform adding Massive Storage Engine (MSE) disk persistence, TLS termination, and high-availability clustering on top of Varnish. | **~$10M–$25M** estimated annual revenue (private) | **Hourly PAYG** on AWS/Azure Marketplace (varies by vCPU/instance size; custom annual contracts) | **30-day Free Trial:** Full enterprise feature set unlocked on AWS/Azure Marketplace (bound by VM limits; auto-converts to paid after 30 days) |
| **[Bunny.net (Bunny CDN)](https://bunny.net)** | High-performance, developer-friendly global CDN and edge storage platform featuring Perma-Cache geo-replication, Bunny Optimizer, and predictable pay-as-you-go pricing. | **~$9M–$13M** estimated annual revenue ($6M Series A) | **$1/month** minimum spend ($0.01/GB NA/EU Standard Network; $0.005/GB Volume Network) | **14-day Free Trial:** Monetary trial balance for testing CDN, Edge Storage, and Edge Scripting ($0 request fees) |
| **[KeyCDN](https://keycdn.com)** | High-speed European-headquartered Content Delivery Network offering HTTP/3, Brotli compression, Shield origin protection, instant cache purging, and real-time log forwarding. | **~$1M–$5M** estimated annual revenue (bootstrapped) | **$4/month** minimum usage ($0.04/GB NA/EU first 10 TB; $49 minimum deposit) | **14-day Free Trial:** Full feature access (no credit card required); first 3 CDN Zones permanently free |



## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending)*

- **[Caddy (`caddyserver/caddy`)](https://github.com/caddyserver/caddy)** [![GitHub_Stars](https://img.shields.io/github/stars/caddyserver/caddy?style=social&color=white)](https://github.com/caddyserver/caddy/stargazers)  
  Modern, memory-safe open-source web server written in Go featuring automatic HTTPS/HTTP3 and pluggable distributed HTTP caching middleware.

- **[Redis (`redis/redis`)](https://github.com/redis/redis)** [![GitHub_Stars](https://img.shields.io/github/stars/redis/redis?style=social&color=white)](https://github.com/redis/redis/stargazers)  
  The ubiquitous open-source in-memory data structure store used globally as a low-latency distributed cache, message broker, and edge session store.

- **[Traefik (`traefik/traefik`)](https://github.com/traefik/traefik)** [![GitHub_Stars](https://img.shields.io/github/stars/traefik/traefik?style=social&color=white)](https://github.com/traefik/traefik/stargazers)  
  Cloud-native edge router and reverse proxy with dynamic service discovery and extensible HTTP caching middleware (e.g., Souin).

- **[NGINX (`nginx/nginx` with `proxy_cache`)](https://github.com/nginx/nginx)** [![GitHub_Stars](https://img.shields.io/github/stars/nginx/nginx?style=social&color=white)](https://github.com/nginx/nginx/stargazers)  
  Ubiquitous open-source high-concurrency web server and reverse proxy featuring battle-tested disk/memory HTTP caching (`proxy_cache`), stale-while-revalidate, and microcaching.

- **[Dragonfly (`dragonflydb/dragonfly`)](https://github.com/dragonflydb/dragonfly)** [![GitHub_Stars](https://img.shields.io/github/stars/dragonflydb/dragonfly?style=social&color=white)](https://github.com/dragonflydb/dragonfly/stargazers)  
  Modern, ultra-fast open-source in-memory datastore drop-in compatible with Redis and Memcached APIs—utilizing shared-nothing multi-core architecture and Dashtable memory efficiency.

- **[Envoy Proxy (`envoyproxy/envoy`)](https://github.com/envoyproxy/envoy)** [![GitHub_Stars](https://img.shields.io/github/stars/envoyproxy/envoy?style=social&color=white)](https://github.com/envoyproxy/envoy/stargazers)  
  CNCF graduated cloud-native edge and service proxy featuring an extensible HTTP caching filter, request hedging, and fine-grained rate limiting.

- **[Pingora (`cloudflare/pingora`)](https://github.com/cloudflare/pingora)** [![GitHub_Stars](https://img.shields.io/github/stars/cloudflare/pingora?style=social&color=white)](https://github.com/cloudflare/pingora/stargazers)  
  High-performance, memory-safe open-source programmable proxy framework written in Rust by Cloudflare to replace NGINX at massive edge scale with custom caching and load-balancing pipelines.

- **[Valkey (`valkey-io/valkey`)](https://github.com/valkey-io/valkey)** [![GitHub_Stars](https://img.shields.io/github/stars/valkey-io/valkey?style=social&color=white)](https://github.com/valkey-io/valkey/stargazers)  
  Linux Foundation-backed, BSD-licensed open-source fork of Redis delivering multi-threaded in-memory key-value caching, cluster sharding, and sub-millisecond latency.

- **[NATS Key-Value Store (`nats-io/nats-server`)](https://github.com/nats-io/nats-server)** [![GitHub_Stars](https://img.shields.io/github/stars/nats-io/nats-server?style=social&color=white)](https://github.com/nats-io/nats-server/stargazers)  
  Ultra-fast open-source distributed messaging system featuring replicated, edge-syncable Key-Value buckets ideal for distributing edge configuration and cache invalidation events globally.

- **[Caffeine (`ben-manes/caffeine`)](https://github.com/ben-manes/caffeine)** [![GitHub_Stars](https://img.shields.io/github/stars/ben-manes/caffeine?style=social&color=white)](https://github.com/ben-manes/caffeine/stargazers)  
  High-performance, near-optimal in-memory caching library for Java utilizing Window TinyLFU eviction for maximum hit ratios.

- **[Memcached (`memcached/memcached`)](https://github.com/memcached/memcached)** [![GitHub_Stars](https://img.shields.io/github/stars/memcached/memcached?style=social&color=white)](https://github.com/memcached/memcached/stargazers)  
  Battle-tested, ultra-lightweight, multi-threaded open-source distributed memory object caching system powering high-scale web platforms for decades.

- **[OpenResty (`openresty/openresty`)](https://github.com/openresty/openresty)** [![GitHub_Stars](https://img.shields.io/github/stars/openresty/openresty?style=social&color=white)](https://github.com/openresty/openresty/stargazers)  
  Dynamic web platform bundling NGINX with LuaJIT, enabling programmable edge caching rules, dynamic cache key computation, and shared memory (`lua_shared_dict`) counters.

- **[Groupcache (`golang/groupcache`)](https://github.com/golang/groupcache)** [![GitHub_Stars](https://img.shields.io/github/stars/golang/groupcache?style=social&color=white)](https://github.com/golang/groupcache/stargazers)  
  Distributed in-process caching and cache-filling library written in Go that eliminates thundering herds via singleflight request deduplication without needing a separate cache server.

- **[KeyDB (`Snapchat/KeyDB`)](https://github.com/Snapchat/KeyDB)** [![GitHub_Stars](https://img.shields.io/github/stars/Snapchat/KeyDB?style=social&color=white)](https://github.com/Snapchat/KeyDB/stargazers)  
  High-performance, multi-threaded open-source fork of Redis maintained by Snap offering active-active replication, sub-millisecond latency, and drop-in Redis protocol compatibility.

- **[Garnet (`microsoft/garnet`)](https://github.com/microsoft/garnet)** [![GitHub_Stars](https://img.shields.io/github/stars/microsoft/garnet?style=social&color=white)](https://github.com/microsoft/garnet/stargazers)  
  Remote cache-store written in C#/.NET by Microsoft Research offering RESP protocol compatibility, high throughput, low tail latency, and tiered memory/storage support.

- **[BigCache (`allegro/bigcache`)](https://github.com/allegro/bigcache)** [![GitHub_Stars](https://img.shields.io/github/stars/allegro/bigcache?style=social&color=white)](https://github.com/allegro/bigcache/stargazers)  
  Efficient, concurrent, gigabyte-scale in-memory cache for Go designed to store millions of entries without triggering garbage collection pauses.

- **[HAProxy (`haproxy/haproxy`)](https://github.com/haproxy/haproxy)** [![GitHub_Stars](https://img.shields.io/github/stars/haproxy/haproxy?style=social&color=white)](https://github.com/haproxy/haproxy/stargazers)  
  Ultra-reliable, high-performance TCP/HTTP load balancer and reverse proxy featuring built-in small-object RAM caching, stick-tables, and advanced rate limiting.

- **[Ristretto (`dgraph-io/ristretto`)](https://github.com/dgraph-io/ristretto)** [![GitHub_Stars](https://img.shields.io/github/stars/dgraph-io/ristretto?style=social&color=white)](https://github.com/dgraph-io/ristretto/stargazers)  
  High-throughput, memory-bound Go cache library utilizing TinyLFU admission and Sampled LFU eviction for high hit ratios under heavy concurrency.

- **[ProxySQL (`sysown/proxysql`)](https://github.com/sysown/proxysql)** [![GitHub_Stars](https://img.shields.io/github/stars/sysown/proxysql?style=social&color=white)](https://github.com/sysown/proxysql/stargazers)  
  High-performance open-source protocol-aware proxy for MySQL/MariaDB featuring built-in query result caching, connection pooling, and read/write splitting at the application edge.

- **[Hazelcast (`hazelcast/hazelcast`)](https://github.com/hazelcast/hazelcast)** [![GitHub_Stars](https://img.shields.io/github/stars/hazelcast/hazelcast?style=social&color=white)](https://github.com/hazelcast/hazelcast/stargazers)  
  Distributed in-memory computing and caching platform offering partitioned key-value caching, WAN replication, and real-time stream processing.

- **[Pika (`OpenAtomFoundation/pika`)](https://github.com/OpenAtomFoundation/pika)** [![GitHub_Stars](https://img.shields.io/github/stars/OpenAtomFoundation/pika?style=social&color=white)](https://github.com/OpenAtomFoundation/pika/stargazers)  
  Open-source Redis-compatible persistent storage engine designed to hold hundreds of gigabytes to terabytes of cached data on NVMe SSDs while preserving Redis data structures.

- **[Readyset (`readysettech/readyset`)](https://github.com/readysettech/readyset)** [![GitHub_Stars](https://img.shields.io/github/stars/readysettech/readyset?style=social&color=white)](https://github.com/readysettech/readyset/stargazers)  
  Lightweight open-source SQL caching engine written in Rust that sits in front of PostgreSQL or MySQL, incrementally maintaining materialized query results in memory for sub-millisecond reads.

- **[Apache Kvrocks (`apache/kvrocks`)](https://github.com/apache/kvrocks)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/kvrocks?style=social&color=white)](https://github.com/apache/kvrocks/stargazers)  
  Open-source distributed key-value database compatible with the Redis protocol and backed by RocksDB SSD storage—dramatically cutting RAM costs for massive edge caches.

- **[Varnish Cache (`varnishcache/varnish-cache`)](https://github.com/varnishcache/varnish-cache)** [![GitHub_Stars](https://img.shields.io/github/stars/varnishcache/varnish-cache?style=social&color=white)](https://github.com/varnishcache/varnish-cache/stargazers)  
  Flagship open-source HTTP reverse-proxy cache engineered specifically for content-heavy dynamic websites and APIs, featuring the flexible Varnish Configuration Language (VCL) and request coalescing.

- **[Olric (`olric-data/olric`)](https://github.com/olric-data/olric)** [![GitHub_Stars](https://img.shields.io/github/stars/olric-data/olric?style=social&color=white)](https://github.com/olric-data/olric/stargazers)  
  Distributed, embeddable in-memory key-value store and cache written in Go with consistent hashing and Raft-based cluster discovery.

- **[Squid Cache (`squid-cache/squid`)](https://github.com/squid-cache/squid)** [![GitHub_Stars](https://img.shields.io/github/stars/squid-cache/squid?style=social&color=white)](https://github.com/squid-cache/squid/stargazers)  
  Classic, full-featured open-source caching proxy for HTTP, HTTPS, and FTP supporting hierarchical cache peering (ICP/HTCP), ACLs, and bandwidth optimization.

- **[Moka (`moka-rs/moka`)](https://github.com/moka-rs/moka)** [![GitHub_Stars](https://img.shields.io/github/stars/moka-rs/moka?style=social&color=white)](https://github.com/moka-rs/moka/stargazers)  
  Fast, concurrent in-memory caching library for Rust inspired by Java's Caffeine with time-to-live (TTL) and time-to-idle (TTI) expiration.

- **[Otter (`maypok86/otter`)](https://github.com/maypok86/otter)** [![GitHub_Stars](https://img.shields.io/github/stars/maypok86/otter?style=social&color=white)](https://github.com/maypok86/otter/stargazers)  
  Lockless, ultra-fast in-memory Go caching library implementing the S3-FIFO/W-TinyLFU eviction policy with zero contention.

- **[Apache Traffic Server (`apache/trafficserver`)](https://github.com/apache/trafficserver)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/trafficserver?style=social&color=white)](https://github.com/apache/trafficserver/stargazers)  
  High-performance, modular, multi-threaded open-source forward and reverse HTTP caching proxy trusted by major CDNs and telecom operators to handle tens of gigabits per second per node.

- **[Souin (`darkweak/souin`)](https://github.com/darkweak/souin)** [![GitHub_Stars](https://img.shields.io/github/stars/darkweak/souin?style=social&color=white)](https://github.com/darkweak/souin/stargazers)  
  RFC-compliant open-source HTTP cache middleware written in Go supporting `Cache-Control`, `Stale-While-Revalidate`, surrogate-key tag invalidation, and distributed backends (Olric, Otter, Redis).

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Edge-Content-Caching&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Edge-Content-Caching&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Edge Content Caching**! 🙏 If you found this curated list helpful:

- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize or contribute
- 📢 **Share** it with your team, SREs, and fellow engineers
- ☕ **Buy me a coffee / Sponsor** on [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

## 🤝 How to Contribute

Contributions are welcome! Please open a Pull Request to add or update entries. Keep descriptions factual, include official links, and follow the existing formatting.

## ⚖️ Disclaimer

Pricing, market figures, and Stars_Counts are accurate as of December 2026 and are subject to change by their respective providers and maintainers.
