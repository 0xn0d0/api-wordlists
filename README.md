# API Wordlists Collection

Curated wordlists for API security testing, discovery, and hidden-parameter fuzzing.
Designed to work with Burp Suite (Intruder / Content Discovery), ffuf, or any content-discovery tool.

> **Authorized-target use only.** Only run these against systems you own or have written permission to test.

## Lists

| List | Lines | Job |
|------|------:|-----|
| `assetnote/httparchive_apiroutes.txt` | 290k | PRIMARY REST discovery — real `/api` & `/v1..v2` routes from HTTP Archive. Use with Content Discovery tool. |
| `assetnote/swagger-wordlist.txt` | 958k | Deep Swagger-derived paths. Last resort / very deep passes only. |
| `api-endpoints.txt` | 295 | Common REST paths — fast Intruder baseline |
| `api-endpoints-res.txt` | 10.9k | Real-world resource/method tokens |
| `api-seen-in-wild.txt` | 7.6k | API surfaces observed in live traffic |
| `api-objects.txt` | 3.1k | Resource nouns (users, orders) for path fuzzing |
| `common-api-endpoints-mazen160.txt` | 174 | Curated API roots + spec files (swagger, openapi, raml) |
| `graphql.txt` | 106 | GraphQL endpoint/IDE discovery |
| `common.txt` | 4.7k | General dirs baseline |
| `params/params_medium.txt` | 11k | Hidden-param fuzzing (start here) |
| `params/params_large.txt` | 25.9k | Deep param fuzzing |

## Usage tips

- **Intruder Sniper** on the path/dir segment for the small lists; **Content Discovery** (Target > Engagement tools) for the big assetnote lists. Intruder on 958k lines will take days — don't.
- `assetnote/httparchive_apiroutes.txt` entries already include a leading `/` — send `GET /§§ HTTP/1.1` with the target URL stripped, or trim slashes via a payload-processing rule to reuse paths against your base path (e.g. `/api`).
- For API testing methodology, see the [Burp Suite Pro — API Security Testing Runbook](https://github.com/0xn0d0/0xn0d0.github.io/blob/main/public/burp-api-runbook.md).

## Download

- `git clone https://github.com/0xn0d0/api-wordlists.git`
- Or grab the [zip archive](https://github.com/0xn0d0/api-wordlists/archive/refs/heads/main.zip)

## Credits

- `assetnote/*` — [Assetnote](https://wordlists.assetnote.io/) (public collections)
- `common-api-endpoints-mazen160.txt` — mazen160
