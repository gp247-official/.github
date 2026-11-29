# GP247

**GP247 is an open-source ecosystem on Laravel for building business web applications.**

> 🇻🇳 GP247 là hệ sinh thái mã nguồn mở trên Laravel để xây dựng ứng dụng web cho doanh nghiệp.
> 🇯🇵 GP247 は、業務向け Web アプリケーションを構築するための Laravel ベースのオープンソース・エコシステムです。

[🏠 Website](https://gp247.net) · [📚 Documentation](https://gp247.net/en/docs) · [🤖 AI agent skills](https://github.com/gp247-official/gp247-skills) · [🛡️ Releases & security](https://gp247.net/en/release-and-security.html)

## Packages

| Package | What it provides |
|---|---|
| [`gp247/core`](https://github.com/gp247-official/core) | Admin panel, permissions, configuration, plugins & templates |
| [`gp247/front`](https://github.com/gp247-official/front) | Storefront foundation and content (CMS) |
| [`gp247/shop`](https://github.com/gp247-official/shop) | Products, cart, orders, customers |
| [`gp247/mcp`](https://github.com/gp247-official/mcp) | MCP server that lets AI agents work under the same admin permissions |

All packages are on [Packagist](https://packagist.org/packages/gp247/) under the MIT license.

## Built on GP247

| Product | Get started |
|---|---|
| [**S-Cart**](https://github.com/gp247-official/s-cart) — S-Cart is free, open-source e-commerce software built on GP247 and Laravel. | `composer create-project gp247/s-cart my-shop` · [demo](https://demo.s-cart.org) |
| [**GP247 CMS**](https://github.com/gp247-official/cms) — a website with admin and content pages, without the shop. | `composer create-project gp247/cms my-site` |

Not sure which one fits? [Install GP247 and S-Cart](https://gp247.net/en/docs/install-update/install.html) compares the package sets.

## Plugins and templates

The free plugins and templates in this organization carry a `[PLUGIN]` or `[TEMPLATE]` tag in their description. Install one from the admin panel, or from the command line:

```bash
php artisan gp247:ext-install --type=plugin --key=<Key>
```

Build your own with [Create a plugin](https://gp247.net/en/docs/user-guide-extension/create-new-plugin.html), [Create a template](https://gp247.net/en/docs/user-guide-extension/create-new-template.html) or the [agent skills](https://github.com/gp247-official/gp247-skills).

## Documentation

- [gp247-docs](https://github.com/gp247-official/gp247-docs) — install, update, extensions, API, MCP, security (English · Tiếng Việt · 日本語)
- [gp247-skills](https://github.com/gp247-official/gp247-skills) — skills for AI agents that build plugins and templates

## Security

Found a vulnerability? Email **support@gp247.net** — please do not open a public issue. Fixed versions are listed on [Releases & security](https://gp247.net/en/release-and-security.html).
