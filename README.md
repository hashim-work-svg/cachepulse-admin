# CachePulse Admin — Redis Cluster, Sentinel & OPcache Console

![CachePulse Admin Preview](./screenshots/preview.png)

**CachePulse Admin** is a self-contained PHP 8.2+ caching and runtime observability console for **Redis Cluster**, **Redis Sentinel**, **Memcached**, **PHP OPcache**, and **Realpath Cache**—complete with bundled `predis.phar`, `twig.phar`, and `echarts.min.js`.

> **Attribution:** Customized from the MIT-licensed [RobiNN1/phpCacheAdmin](https://github.com/RobiNN1/phpCacheAdmin) project. The original MIT license is preserved intact in [`LICENSE`](./LICENSE).

## OPcache & Runtime Telemetry View

![CachePulse Admin OPcache & Cache View](./screenshots/secondary.png)

## Highlights

- **Redis Cluster & Sentinel Ready**: Built-in `predis.phar` support for standalone nodes, multi-node Redis Clusters, and Sentinel HA failover monitoring (presets pre-documented in [`config.php`](./config.php)).
- **Live Server & OPcache Telemetry**: Out-of-the-box monitoring of PHP runtime configuration, memory usage, OPcache hit rates, cached scripts, treemaps, and Realpath cache entries.
- **Zero-Daemon Local Boot**: Run directly with PHP's built-in server (`php -S 127.0.0.1:4347 -t .`) with no Composer install or Node build step required.
- **Light & Dark Themes**: Native Tailwind-styled interface with instant Light/Dark/System theme switching.

## Tech Stack

- **Runtime:** PHP 8.2+ (tested on PHP 8.5)
- **Caching:** Redis Cluster, Redis Sentinel, Memcached, PHP OPcache, Realpath Cache
- **UI & Charts:** Twig (`twig.phar`), ECharts (`echarts.min.js`), Tailwind CSS

## Local Development

```bash
php -S 127.0.0.1:4347 -t .
```

Open `http://127.0.0.1:4347/` in your browser. To connect a live Redis Cluster or Sentinel deployment, edit `config.php`.

## License

MIT — see [`LICENSE`](./LICENSE). Upstream copyright belongs to `RobiNN1` and the `phpCacheAdmin` contributors.
