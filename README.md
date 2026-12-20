# yichen-research-skill (proxy fix)

> This is a modified copy of [mcncarl/yichen-research-skill](https://github.com/mcncarl/yichen-research-skill) by Yichen (@mcncarl), redistributed under the MIT License (see [LICENSE](LICENSE)). All credit for the original work goes to the original author. This is not the official repository.

## What changed

1. **Environment proxy support** (`http_utils.py`, `social_local_ext/adapter.py`):
   upstream passes an empty dict to `ProxyHandler({})`, disabling proxies
   entirely, so every request fails on proxy-required hosts. The new
   `proxy_handler_for(url)` reads `HTTP_PROXY`/`HTTPS_PROXY` from the
   environment for public hosts and stays direct for loopback/private
   literals (local-extension feeds on localhost). Direct hosts are unchanged.
2. **Transient-error retry** (`http_utils.py`): `http.client.HTTPException`
   (e.g. `IncompleteRead`, observed on the X hot list) and decompression
   errors are now caught as transport errors, and idempotent GET/HEAD reads
   retry once instead of failing the whole fetch. POSTs are never retried.
3. **Proxy passthrough to local tools** (`http_utils.py`): the minimal child
   environment for local tools such as yt-dlp now includes the proxy
   variables, so yt-dlp also works on proxy-required hosts.
4. **Tests** (`tests/test_proxy_and_retry.py`): offline stdlib unittest
   coverage for the above (upstream ships no tests in this copy).

## Verified (2026-12-20, free tier, no credentials)

After the fix, on a proxy-required machine:

- Hot lists: Bilibili / Weibo / Douyin / WeChat Official Accounts / Zhihu / Xiaohongshu / Kuaishou — 15/15/15/5/5/5/5 items
- X hot list: 5 items (third-party ranking, unstable)
- TikTok hot with `--region US`: 5 items; account search: 5 items
- YouTube search: 10 items
- Instagram / Facebook / Threads: known-account profile reads work, keyword search returns nothing on the free tier
- WeChat Channels: effectively unavailable on the free tier; Reddit: 1 partial item

10 of 16 platforms can fetch topic/trend data on the free tier.

## Usage

See [SKILL.md](SKILL.md) for the full skill instructions, inherited unchanged from upstream.
