# Changelog

All notable changes to `sailantis/azera-cache` are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.7.0] - 2026-12-02

No code changes. This release realigns the version number with `sailantis/azera-framework` 0.7.0 and widens the framework requirement to `^0.7`.

## [0.4.2] - 2026-11-16

First tagged release. Version numbers follow `sailantis/azera-framework`.

### Added

- PSR-16 backends: `FileCache`, `RedisCache`, `ApcuCache`, `MemcachedCache`, `MemoryCache`.
- Decorators: `ChainCache`, `TaggableCache`, `NamespaceCache`, `MemoizingCache`.

### Notes

`ext-redis`, `ext-apcu`, `ext-memcached` and the legacy `ext-memcache` adapter
are declared as `suggest` entries, matching the backend you select.
