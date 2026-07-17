# Online TD Source Discovery

## Status

Discovery completed on 2026-07-17 for [ForgeSync Issue #4](https://github.com/craigramsay3003-ui/ForgeSync/issues/4).

**Recommendation:** do not implement a live 3D Filament Profiles integration yet. No documented or owner-approved public catalogue API was found, current identified HTTP requests are denied by the hosting platform, the site terms reportedly prohibit automated scraping/copying, and the structured public evidence available for inspection does not expose every TD candidate with a vote count and submission identifier.

No proof-of-concept script was added because the prerequisite—a stable, permitted public structured endpoint—was not met.

## Objective

The intended ForgeSync rule is:

1. match a Bambu filament to an exact online filament record;
2. retrieve every TD submission for that record;
3. select the distinct TD value with the highest vote count;
4. never average different TD values;
5. return an ambiguous result when different values tie for the highest count;
6. make no authoritative selection when vote counts are absent; and
7. retain the source URL, vote evidence, and retrieval time.

This investigation assessed whether the site previously referred to as “3D Filament Profiles” can support that rule technically and appropriately.

## Confirmed source

The intended service is:

- **Name:** 3D Filament Profiles
- **Canonical URL:** <https://3dfilamentprofiles.com/>
- **Public project/feedback repository:** <https://github.com/MarksMakerSpace/filament-profiles>

The name and URL are confirmed by the site's public repository and by the site owner's announcements. The similarly named domains and other filament databases found during searching were not treated as the intended source.

## Pages and evidence inspected

### Current first-party routes requested

The following routes were requested with HTTP GET, redirects enabled, a 20-second timeout, no cookies or credentials, and this identifying user agent:

`ForgeSync-Discovery/0.1 (+https://github.com/craigramsay3003-ui/ForgeSync)`

| Route | Purpose | Result on 2026-07-17 |
| --- | --- | --- |
| <https://3dfilamentprofiles.com/> | Home page | HTTP 403 |
| <https://3dfilamentprofiles.com/filaments> | Filament search/list | HTTP 403 |
| <https://3dfilamentprofiles.com/filaments/bambu-lab/pla/basic> | Representative Bambu Lab Basic PLA filter | HTTP 403 |
| <https://3dfilamentprofiles.com/filaments/bambu-lab/pla/matte> | Representative Bambu Lab Matte PLA filter | HTTP 403 |
| <https://3dfilamentprofiles.com/filaments/sunlu/pla/meta> | Representative Sunlu Meta PLA filter | HTTP 403 |
| <https://3dfilamentprofiles.com/filament/details/292> | Public detail route referenced by the community | HTTP 403 |
| <https://3dfilamentprofiles.com/robots.txt> | Crawler policy | HTTP 403 |
| <https://3dfilamentprofiles.com/terms> | Terms route tested | HTTP 403 |

The 403 responses were plain text. Response headers included `Server: Vercel` and `X-Vercel-Mitigated: deny`, showing that the request was rejected at Vercel's mitigation layer rather than returning site or filament data.

No alternative user agent, cookie, browser fingerprint, challenge solution, proxy, private credential, or other bypass was attempted.

### Public supporting evidence

The investigation also inspected:

- the site's [public repository](https://github.com/MarksMakerSpace/filament-profiles);
- the open [JSON API request](https://github.com/MarksMakerSpace/filament-profiles/issues/1);
- the open [general API request](https://github.com/MarksMakerSpace/filament-profiles/issues/134);
- the site's explanation of the [TD voting UI](https://github.com/MarksMakerSpace/filament-profiles/issues/80);
- the discussion of [multiple TD values, vote counts, and measurement provenance](https://github.com/MarksMakerSpace/filament-profiles/issues/490);
- the site's [Next.js/Supabase performance discussion](https://github.com/MarksMakerSpace/filament-profiles/issues/183); and
- a historical, third-party [RSC payload parser and sanitised samples](https://github.com/jklewa/filament-profiles-data) linked from the site's own API issue.

The third-party repository is evidence about a historical public response shape, not an official API or a grant of permission to automate access.

## How data is loaded

### Finding

No documented public catalogue API, GraphQL endpoint, or static JSON dataset was found.

Historical public evidence shows that the application used Next.js React Server Components (RSC):

- a normal page route such as `GET /filaments` was requested with an `Rsc: 1` header;
- the response was a newline-framed RSC payload;
- filament data was embedded in that server-component response; and
- a parser resolved RSC references to recover JSON-shaped objects.

The site's own performance discussion identifies Next.js, Vercel, and Supabase and describes server-side queries and page-level caching. This is consistent with server-rendered/RSC page data backed by Supabase, not a supported public data API.

The historical mechanism should be classified as **browser application transport**:

| Mechanism | Finding |
| --- | --- |
| Documented public API | Not found; public API feature requests remain open |
| Undocumented JSON API | No suitable public catalogue endpoint confirmed |
| GraphQL | No evidence found |
| Static JSON files | No evidence found |
| Server-rendered HTML | The application renders public pages, but current requests were blocked before HTML was returned |
| Embedded page data | Historically yes, in Next.js RSC payloads |
| Browser-only JavaScript requests | Historically yes, Next.js RSC navigation/data requests |
| Direct Supabase access | The site uses Supabase internally; no public direct database contract or permission was found |

The site owner stated in the API discussion that general APIs were being held back while usage limits and hosting/database costs were unresolved. That is strong evidence that the RSC transport is not intended as an integration API.

### Search, record, TD, and vote requests

Because every current route was rejected before application data was returned and no controllable browser was available in the test environment, current production network calls could not be captured. Historical evidence supports the following limited conclusions:

- filament browsing/filtering used route paths under `/filaments`;
- a record could be opened under a path such as `/filament/details/{id}`;
- Next.js could request RSC data for route navigation;
- list data included one aggregate `td_value` and `total_td_votes`; and
- the UI's TD dialog allowed a user to upvote an existing candidate or submit another value.

The exact current request used to populate the TD dialog, and its current response schema, remain unconfirmed. ForgeSync must not depend on a guessed private route.

## Historical structured fields

The historical list payload exposed these useful filament fields:

| Field | Meaning or use |
| --- | --- |
| `id` | Numeric filament identifier |
| `short_code` | Short public/reference identifier |
| `brand_key` | Normalised brand key |
| `brand_name` | Display brand/manufacturer |
| `material_key` | Normalised material key |
| `material` | Display material type |
| `material_type_key` | Normalised subtype/range key |
| `material_type` | Display subtype/range, such as Matte |
| `color` | Colour name |
| `rgb` | Hex colour value |
| `td_value` | One aggregate/display TD value |
| `total_td_votes` | One aggregate vote-related count with undocumented semantics |
| `created_at` | Filament record creation time |
| `updated_at` | Filament record update time |

The data also contained product links, images, prices, print properties, and audit-user identifiers. Those are outside ForgeSync's TD-selection requirement and should not be collected by default.

### Required TD evidence not exposed in the inspected sample

The historical sample did **not** expose:

- every TD candidate;
- a vote count attached to each candidate;
- an individual TD submission identifier;
- a submission date for each TD candidate;
- a measurement method;
- confidence, verification, or approval state; or
- a documented tie-breaking rule.

`total_td_votes` cannot safely be treated as the selected candidate's vote count. Its name may mean votes across the record, and no public schema defines it. Likewise, the presence of a single `td_value` does not prove which candidate won or how a tie was handled.

### Sanitised historical response shape

This example preserves the observed field names but contains invented values:

```json
{
  "id": 123,
  "short_code": "example-code",
  "brand_key": "example-brand",
  "brand_name": "Example Brand",
  "material_key": "pla",
  "material": "PLA",
  "material_type_key": "matte",
  "material_type": "Matte",
  "color": "Example Blue",
  "rgb": "#336699",
  "td_value": 2.4,
  "total_td_votes": 7,
  "created_at": "2025-01-01T00:00:00Z",
  "updated_at": "2025-01-02T00:00:00Z"
}
```

This response is insufficient for ForgeSync's desired rule because it cannot represent, for example, a 2.4 candidate with 4 votes and a 2.8 candidate with 3 votes.

## How the site treats preferred TD

The public issue history confirms that:

- opening the thumbs control shows a voting/suggestion dialog;
- users can upvote an existing TD value or add a new value;
- multiple TD values with different vote counts can coexist; and
- community discussion commonly treats the high-vote value as the trusted/displayed value.

However, no official schema or documentation was found that guarantees:

- `td_value` is always the candidate with the highest vote count;
- `total_td_votes` is the winning candidate's count;
- negative votes are included or excluded in a particular way;
- ties are surfaced or deterministically broken; or
- measured/verified values outrank popular values.

The multiple-value discussion also shows that a highly voted value can still be inaccurate and that measurement provenance was not historically exposed. “Highest voted” is therefore a popularity rule, not a quality guarantee.

## Representative search findings

| Case | Result |
| --- | --- |
| Bambu Lab Basic PLA | Current route returned HTTP 403; no live record data retrieved |
| Bambu Lab Matte PLA | Current route returned HTTP 403; the historical sample contained a Bambu Labs PLA Matte record with aggregate TD fields |
| Sunlu Meta PLA | Current route returned HTTP 403; no live record data retrieved |
| Filament with multiple TD submissions | Site issue #490 confirms multiple candidate values and vote counts exist in the UI, but candidate-level payload data was not publicly retrievable |
| Filament with no TD | Historical samples represented missing TD cases as `td_value: 0` and `total_td_votes: 0`; zero should be treated as missing unless the source contract explicitly says otherwise |

The representative live searches were stopped at the access-control result. No attempt was made to sign in, automate a browser, or defeat the mitigation layer.

## Proposed ForgeSync result model

The source adapter should not emit this model until all candidate-level fields have a documented meaning:

```json
{
  "source": "3d_filament_profiles",
  "source_filament_id": "123",
  "source_url": "https://3dfilamentprofiles.com/filament/details/123",
  "brand": "Example Brand",
  "series": "Example Series",
  "name": "Example Blue",
  "material": "PLA",
  "color": "#336699",
  "td_candidates": [
    {
      "value": 2.4,
      "votes": 12,
      "submission_id": "submission-a",
      "submitted_at": "2026-01-01T00:00:00Z",
      "confidence": null
    },
    {
      "value": 2.8,
      "votes": 3,
      "submission_id": "submission-b",
      "submitted_at": "2026-01-02T00:00:00Z",
      "confidence": null
    }
  ],
  "selected_td": 2.4,
  "selected_vote_count": 12,
  "selection_reason": "highest_vote_count",
  "ambiguous": false,
  "retrieved_at": "2026-07-17T00:00:00Z"
}
```

### Deterministic selection contract

If a future authorised endpoint exposes the required fields:

1. reject candidates without a finite positive TD value;
2. preserve every valid candidate and its source submission ID;
3. require an integer vote count with documented semantics;
4. find the maximum vote count;
5. select the candidate only when exactly one distinct TD value has that maximum;
6. when different TD values share the maximum, set `selected_td` to `null`, `ambiguous` to `true`, and require user confirmation;
7. if vote counts are absent or undocumented, set `selected_td` to `null` and use a reason such as `missing_vote_evidence`;
8. never average TD values and never use first-listed or newest as an implicit tie-breaker; and
9. retain source URL, selected vote count, submission ID, and retrieval time.

Two submissions tied at the same vote count but reporting the same TD value do not create a value-level ambiguity; both provenance records should still be retained.

## Matching risks

An online match must not rely on brand and colour alone.

- **Brand:** Bambu Lab has historically appeared as “Bambu Labs”; aliases and punctuation differ.
- **Series/range:** Basic, Matte, Meta, PLA+, and other product lines may appear as material subtypes rather than dedicated series.
- **Material:** PLA, PLA+, PLA Basic, Matte PLA, and high-speed variants can be normalised differently.
- **Colour name:** marketing names, capitalisation, SKU suffixes, and regional names vary.
- **Hex colour:** manufacturer hex values may describe a swatch rather than a printed optical result and can change between sources.
- **Duplicate records:** community data can contain duplicate or incomplete filaments.
- **Physical variation:** TD can vary by batch and measurement method even for an otherwise exact catalogue match.

ForgeSync should require a high-confidence composite match using normalised brand, product line, material, colour name/code, and where available SKU. Ambiguous matches must be presented to the user rather than silently selected.

## Authentication and access controls

- Public browsing is advertised by the service, but the tested non-browser HTTP requests were denied by Vercel.
- No sign-in was attempted.
- No cookies, tokens, Supabase credentials, or private user data were used.
- A separately disclosed `/api/my/spools?format=json` or `format=csv` route is an authenticated personal-inventory export, not a public filament catalogue API and not suitable for ForgeSync's community TD lookup.
- No CAPTCHA, authentication requirement, rate limit, or mitigation was bypassed.

The 403 result is a technical blocker for a normal ForgeSync HTTP client in the tested environment. Even if a browser can currently display the site, ForgeSync should not depend on browser automation for a background data provider.

## Terms, robots, licence, and reuse

### Robots and rate limits

`robots.txt` returned the same Vercel 403 response, so its current directives could not be reviewed. No public rate-limit documentation or API quota was found.

An absent published limit is not permission for unlimited requests. The site owner specifically cited hosting and database costs when explaining why general APIs were not being opened.

### Terms and licence

The current terms page could not be fetched from the test environment. In the public API feature discussion, a contributor quoted the site's terms as prohibiting tools or scripts intended to “scrape, copy, or clone the database in whole or in part.” The site owner then confirmed that APIs were being held back pending a strategy for limiting or funding usage.

No database reuse licence, public API licence, or redistribution grant was found. The public GitHub repository contains feedback materials and brand-logo assets but does not publish the production application/database under an open-data licence.

Consequently, ForgeSync should currently assume it lacks permission to:

- scrape page or RSC payloads;
- query the site automatically at runtime;
- build or periodically refresh a local site-data cache;
- store selected TD values copied from the database; or
- redistribute any portion of the site's data.

This is a product/engineering assessment, not legal advice. Written permission or an official API contract and licence would be needed before implementation.

## Caching, refresh, failure, and offline behaviour

### Current recommendation

Do not cache or refresh 3D Filament Profiles data because there is no approved retrieval path.

### If an authorised API becomes available

ForgeSync should:

- identify itself with a clear user agent;
- honour documented rate limits, `Retry-After`, cache headers, ETags, and licence terms;
- use bounded timeouts and exponential backoff;
- cache only the matched record, TD candidates, vote evidence, source URL, and retrieval metadata needed for traceability;
- apply a documented TTL rather than polling on every sync;
- never redistribute bulk source data;
- show stale age and provenance when offline;
- preserve a previously user-confirmed TD as stale rather than silently replacing or deleting it; and
- return an explicit unavailable/ambiguous state when refresh fails.

## Suitability assessment

| Requirement | Assessment |
| --- | --- |
| Browse without private credentials | The human-facing site is public, but tested programmatic GETs were denied |
| Stable structured endpoint | Not found |
| Every TD candidate exposed | Not demonstrated |
| Per-candidate vote count exposed | Not demonstrated |
| Filament identifier exposed | Historically yes: `id` and `short_code` |
| Submission identifier exposed | Not in inspected data |
| Submission date exposed | Not in inspected data |
| Confidence/verification exposed | Not in inspected data |
| Highest-vote selection reproducible | No |
| Tie handling reproducible | No |
| Terms allow automation/caching | Evidence points to no |
| Redistribution allowed | No licence found |

**Conclusion:** 3D Filament Profiles is not currently suitable as an automated ForgeSync TD provider. Its human-facing community voting model is relevant, but neither the technical contract nor the permission needed for a reliable integration is available.

## FilaScope comparison note

[FilaScope](https://filascope.com/hueforge/td-database) currently advertises a large HueForge TD database and displays a TD source and confidence level on filament pages. It may be useful as a comparison or fallback candidate if 3D Filament Profiles cannot expose vote-level data.

This investigation did not switch ForgeSync to FilaScope and did not assess its API, terms, licensing, candidate-level measurements, or suitability. FilaScope requires a separate discovery issue before use.

## Recommended next step

Contact the 3D Filament Profiles owner through the existing API discussion or another published channel and request:

1. a documented read-only catalogue/search endpoint;
2. explicit permission for ForgeSync's live lookup and minimal local caching;
3. a schema containing filament identity, every TD candidate, per-candidate votes, submission IDs and dates, and confidence/provenance;
4. documented preferred-value and tie semantics;
5. authentication and rate-limit requirements; and
6. licence terms for storing selected values/source metadata and for redistribution.

If that is unavailable, open a separate discovery task comparing FilaScope and other explicitly licensed/open sources. Update ForgeSync's provisional architecture only after a source with both a reliable technical contract and acceptable reuse terms is selected.
