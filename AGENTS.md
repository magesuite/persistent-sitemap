# MageSuite_PersistentSitemap

## Overview

- Module: `MageSuite_PersistentSitemap`
- Namespace: `MageSuite\PersistentSitemap`
- Package: `creativestyle/magesuite-persistent-sitemap`
- GitLab repo: `magesuite/persistent-sitemap`
- Project: reusable MageSuite module
- Depends on:
  - `Magento_Sitemap`: the sitemap model that is replaced and reconfigured

## Summary

Moves generated XML sitemaps from `pub/` to `pub/media/`, so they survive deployments that replace the code directory but keep `pub/media` as shared, persistent storage. It replaces `Magento\Sitemap\Model\Sitemap` with a subclass whose sitemap URLs point to `<base domain>/media/<sitemap path>/<file>` and injects a filesystem that resolves every write directory to `media`.

## Features

### 1. Sitemaps written to pub/media

- Why: files in `pub/` are lost on each release; `pub/media` is persistent
- Entry: `etc/di.xml` (global), argument `filesystem` of `Magento\Sitemap\Model\Sitemap` = `Framework/Filesystem/DriverPool/Filesystem/SitemapDestinationDir.php`
- Logic:
  - `SitemapDestinationDir::getDirectoryWrite()` ignores the requested directory code and always returns `DirectoryList::MEDIA`
  - so the sitemap path configured in the admin (e.g. `/sitemap/`) is relative to `pub/media`, and the folder must exist there
- Gotchas:
  - also the model's temporary directory (`SYS_TMP` in core) becomes `pub/media`: temporary sitemap files are written to the media root before being renamed
  - the argument is inherited by subclasses of the core model (this module's preference, `Magento\Sitemap\Model\Batch\Sitemap`)
  - core admin code that does not go through the model still uses `pub/`: the grid link renderer (`Magento\Sitemap\Block\Adminhtml\Grid\Renderer\Link`) shows the URL as plain text because it does not find the file, and the admin Delete/Save controllers do not remove the old file from `pub/media`
  - the deprecated `_addSitemapToRobotsTxt()` would write `robots.txt` into `pub/media`
  - `pub/sitemap.xml` or a web-server rewrite pointing to `/media/...` is project-side; this module does not provide it

### 2. Sitemap URLs with /media (IPET-2995)

- Why: after the move, the sitemap index pointed to URLs that returned 404, so the shop sitemap was not reachable
- Entry: `Model/Sitemap/Sitemap.php`, `preference` for `Magento\Sitemap\Model\Sitemap` in `etc/di.xml` (global)
- Logic:
  - `getSitemapUrl()`: appends `/media` to the store base domain unless the domain string already contains `media`
  - `_getUrl()`: URLs that already start with `http` are returned as they are instead of being prefixed with the store base URL
- Gotchas:
  - the `media` check is a plain substring match on the domain, so a host name containing `media` gets no `/media` segment
  - `_getUrl()` has no null guard (core has one) and the file declares `strict_types`, so a `null` URL would throw a `TypeError`
  - a preference: another module replacing `Magento\Sitemap\Model\Sitemap` conflicts with this one

## Known inaccuracies

- `README.md` only links to a Confluence page (not available while writing this file)

## Tests

- None
