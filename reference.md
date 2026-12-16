# Reference
## AliExpress
<details><summary><code>client.aliexpress.<a href="src/apinoa/aliexpress/client.py">search</a>(...) -> SearchResultResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `SearchResult` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/aliexpress/search
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.aliexpress.search(
    query="query",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**query:** `str` — Keywords. Required — AliExpress keyword search cannot be asked anything without words.
    
</dd>
</dl>

<dl>
<dd>

**category_id:** `typing.Optional[str]` — AliExpress category id; narrows the search.
    
</dd>
</dl>

<dl>
<dd>

**currency:** `typing.Optional[str]` — Presentment currency.
    
</dd>
</dl>

<dl>
<dd>

**language:** `typing.Optional[str]` — Presentment language.
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — 1-based page number.
    
</dd>
</dl>

<dl>
<dd>

**page_size:** `typing.Optional[int]` — Results per page, 1-50.
    
</dd>
</dl>

<dl>
<dd>

**price_max:** `typing.Optional[float]` — Highest price to return, in decimal major units.
    
</dd>
</dl>

<dl>
<dd>

**price_min:** `typing.Optional[float]` — Lowest price to return, in decimal major units.
    
</dd>
</dl>

<dl>
<dd>

**region:** `typing.Optional[str]` — Buyer country (ISO 3166-1 alpha-2); sets shipping and availability.
    
</dd>
</dl>

<dl>
<dd>

**sort:** `typing.Optional[SearchAliexpressRequestSort]` — Result ordering, in the shared vocabulary.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.aliexpress.<a href="src/apinoa/aliexpress/client.py">browse</a>(...) -> SearchResultResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `SearchResult` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/aliexpress/browse
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.aliexpress.browse(
    category_id="categoryId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**category_id:** `str` — AliExpress category id to list. Required — this is what is being browsed.
    
</dd>
</dl>

<dl>
<dd>

**currency:** `typing.Optional[str]` — Presentment currency.
    
</dd>
</dl>

<dl>
<dd>

**language:** `typing.Optional[str]` — Presentment language.
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — 1-based page number.
    
</dd>
</dl>

<dl>
<dd>

**page_size:** `typing.Optional[int]` — Results per page, 1-50.
    
</dd>
</dl>

<dl>
<dd>

**price_max:** `typing.Optional[float]` — Highest price to return, in decimal major units.
    
</dd>
</dl>

<dl>
<dd>

**price_min:** `typing.Optional[float]` — Lowest price to return, in decimal major units.
    
</dd>
</dl>

<dl>
<dd>

**region:** `typing.Optional[str]` — Buyer country (ISO 3166-1 alpha-2); sets shipping and availability.
    
</dd>
</dl>

<dl>
<dd>

**sort:** `typing.Optional[BrowseAliexpressRequestSort]` — Result ordering, in the shared vocabulary.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.aliexpress.<a href="src/apinoa/aliexpress/client.py">categories</a>(...) -> CategoryListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `CategoryList` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/aliexpress/categories
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.aliexpress.categories()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**category_id:** `typing.Optional[str]` — Parent category id. Omit for the top-level categories.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.aliexpress.<a href="src/apinoa/aliexpress/client.py">image_search</a>(...) -> SearchResultResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `SearchResult` in `data`. Costs 1 unit. POST only, with a JSON body. Reference: https://apinoa.com/docs/api-reference/aliexpress/image-search
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.aliexpress.image_search(
    image={
        "key": "value"
    },
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**image:** `typing.Dict[str, typing.Any]` — {contentType, data} with base64-encoded image bytes.
    
</dd>
</dl>

<dl>
<dd>

**currency:** `typing.Optional[str]` — Presentment currency.
    
</dd>
</dl>

<dl>
<dd>

**language:** `typing.Optional[str]` — Presentment language.
    
</dd>
</dl>

<dl>
<dd>

**region:** `typing.Optional[str]` — Buyer country (ISO 3166-1 alpha-2).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.aliexpress.<a href="src/apinoa/aliexpress/client.py">product</a>(...) -> ProductResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Product` in `data`. Costs 1 unit, up to 2 units. Reference: https://apinoa.com/docs/api-reference/aliexpress/product
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.aliexpress.product()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**currency:** `typing.Optional[str]` — Presentment currency.
    
</dd>
</dl>

<dl>
<dd>

**id:** `typing.Optional[str]` — AliExpress product id, as carried by a search item. Pass this or `url`.
    
</dd>
</dl>

<dl>
<dd>

**include:** `typing.Optional[ProductAliexpressRequestInclude]` — include=shipping adds `delivery`: the cheapest shipping cost and delivery days to `region` for the product's listed variant. Costs one more unit.
    
</dd>
</dl>

<dl>
<dd>

**language:** `typing.Optional[str]` — Presentment language.
    
</dd>
</dl>

<dl>
<dd>

**region:** `typing.Optional[str]` — Buyer country (ISO 3166-1 alpha-2).
    
</dd>
</dl>

<dl>
<dd>

**url:** `typing.Optional[str]` — The product page's address instead of its id, e.g. https://www.aliexpress.com/item/1005006123456789.html (any AliExpress storefront; query string ignored). Pass this or `id`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.aliexpress.<a href="src/apinoa/aliexpress/client.py">shipping</a>(...) -> ShippingQuoteResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `ShippingQuote` in `data`. Costs 1 unit, up to 2 units. Reference: https://apinoa.com/docs/api-reference/aliexpress/shipping
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.aliexpress.shipping(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — AliExpress product id.
    
</dd>
</dl>

<dl>
<dd>

**currency:** `typing.Optional[str]` — Currency for the shipping fee. Default USD.
    
</dd>
</dl>

<dl>
<dd>

**quantity:** `typing.Optional[int]` — How many units are shipped together. Default 1.
    
</dd>
</dl>

<dl>
<dd>

**region:** `typing.Optional[str]` — Destination country (ISO 3166-1 alpha-2). Default US.
    
</dd>
</dl>

<dl>
<dd>

**sku:** `typing.Optional[str]` — The variant to quote: a variant `id` from the product, or a numeric sku id. Omit for the product's listed variant.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Amazon
<details><summary><code>client.amazon.<a href="src/apinoa/amazon/client.py">search</a>(...) -> SearchResultResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `SearchResult` in `data`. Costs 1 unit, up to 2 units. Reference: https://apinoa.com/docs/api-reference/amazon/search
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.amazon.search(
    query="query",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**query:** `str` — Keywords to search for. Required here; to search by picture use `image-search`.
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — 1-based page number; each page is charged separately. There is no `pageSize` (Amazon fixes the count per page by keyword, 13-47 in practice) and no `cursor` — paging is by number.
    
</dd>
</dl>

<dl>
<dd>

**region:** `typing.Optional[SearchAmazonRequestRegion]` — Which Amazon marketplace to query, by buyer country: US, CA, MX, BR, FR, IT, ES, NL, SE, TR, AE, SA, IN, JP, SG, AU. Defaults to US. Prices come back in that marketplace's own currency (JP in JPY, FR in EUR).
    
</dd>
</dl>

<dl>
<dd>

**category_id:** `typing.Optional[str]` — Narrow to one category, by the marketplace's own id. Opaque and per-marketplace; take it from Product.category[].id or from a result's `facets`.
    
</dd>
</dl>

<dl>
<dd>

**brands:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Brand names as Amazon spells them, e.g. brands=Nike,Adidas. A call that uses `brands` costs 2 units instead of 1. Not available on amazon.fr (`region=FR`).
    
</dd>
</dl>

<dl>
<dd>

**facets:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Narrowings taken from a result's `facets`, e.g. facets=Color:Black. A call that uses `facets` costs 2 units instead of 1. Not available on amazon.fr (`region=FR`).
    
</dd>
</dl>

<dl>
<dd>

**include:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Expansions that cost more than the default answer, e.g. include=facets.
    
</dd>
</dl>

<dl>
<dd>

**price_min:** `typing.Optional[float]` — Lowest price to return, in decimal major units.
    
</dd>
</dl>

<dl>
<dd>

**price_max:** `typing.Optional[float]` — Highest price to return, in decimal major units.
    
</dd>
</dl>

<dl>
<dd>

**rating_min:** `typing.Optional[float]` — `4` only. Amazon's rating filter offers exactly one threshold, "4 Stars & Up"; any other value is a 400 rather than a silently different search. Not available on amazon.fr (`region=FR`).
    
</dd>
</dl>

<dl>
<dd>

**sort:** `typing.Optional[SearchAmazonRequestSort]` — Result ordering: `best_match`, `price_asc`, `price_desc`, `newly_listed`, `avg_review` or `best_seller`. Defaults to `best_match`, Amazon's own relevance ordering.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.amazon.<a href="src/apinoa/amazon/client.py">image_search</a>(...) -> SearchResultResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `SearchResult` in `data`. Costs 1 unit, up to 2 units. POST only, with a JSON body. Reference: https://apinoa.com/docs/api-reference/amazon/image-search
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment
from apinoa.amazon import ImageSearchAmazonRequestImage

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.amazon.image_search(
    image=ImageSearchAmazonRequestImage(
        content_type="contentType",
        data="data",
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**image:** `ImageSearchAmazonRequestImage` — The picture to search by: `{contentType, data}` with `data` base64-encoded. POST only — a base64 image is tens of kilobytes and a URL caps out around 8 KB.
    
</dd>
</dl>

<dl>
<dd>

**query:** `typing.Optional[str]` — Optional words that narrow the visual matches, e.g. the product type. Supplying it is usually much more precise.
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — 1-based page number over the visual matches, about 48 per page; each page is charged separately. No `pageSize` and no `cursor`.
    
</dd>
</dl>

<dl>
<dd>

**region:** `typing.Optional[ImageSearchAmazonRequestRegion]` — Which Amazon marketplace to query, by buyer country: US, CA, MX, BR, FR, IT, ES, NL, SE, TR, AE, SA, IN, JP, SG, AU. Defaults to US. Prices come back in that marketplace's own currency (JP in JPY, FR in EUR).
    
</dd>
</dl>

<dl>
<dd>

**category_id:** `typing.Optional[str]` — Narrow to one category, by the marketplace's own id. Opaque and per-marketplace; take it from Product.category[].id or from a result's `facets`.
    
</dd>
</dl>

<dl>
<dd>

**price_min:** `typing.Optional[float]` — Lowest price to return, in decimal major units.
    
</dd>
</dl>

<dl>
<dd>

**price_max:** `typing.Optional[float]` — Highest price to return, in decimal major units.
    
</dd>
</dl>

<dl>
<dd>

**rating_min:** `typing.Optional[float]` — `4` only. Amazon's rating filter offers exactly one threshold, "4 Stars & Up"; any other value is a 400 rather than a silently different search. Not available on amazon.fr (`region=FR`).
    
</dd>
</dl>

<dl>
<dd>

**sort:** `typing.Optional[ImageSearchAmazonRequestSort]` — Result ordering: `best_match`, `price_asc`, `price_desc`, `newly_listed`, `avg_review` or `best_seller`. Defaults to `best_match`, Amazon's own relevance ordering.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.amazon.<a href="src/apinoa/amazon/client.py">browse</a>(...) -> SearchResultResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `SearchResult` in `data`. Costs 1 unit, up to 2 units. Reference: https://apinoa.com/docs/api-reference/amazon/browse
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.amazon.browse(
    category_id="categoryId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**category_id:** `str` — REQUIRED. An Amazon browse NODE — the digits from a category URL, e.g. `172541`. The department slugs `categories` returns at its root (`electronics`) are NOT browse nodes and are refused with `CATEGORY_NOT_BROWSABLE`: call `categories` with the slug to get its child nodes and browse one of those.
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — 1-based page number; each page is charged separately. There is no `pageSize` (Amazon fixes the count per page, 13-47 in practice) and no `cursor` — paging is by number.
    
</dd>
</dl>

<dl>
<dd>

**region:** `typing.Optional[BrowseAmazonRequestRegion]` — Which Amazon marketplace to query, by buyer country: US, CA, MX, BR, FR, IT, ES, NL, SE, TR, AE, SA, IN, JP, SG, AU. Defaults to US. Prices come back in that marketplace's own currency (JP in JPY, FR in EUR).
    
</dd>
</dl>

<dl>
<dd>

**brands:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Brand names as Amazon spells them, e.g. brands=Nike,Adidas. A call that uses `brands` costs 2 units instead of 1. Not available on amazon.fr (`region=FR`).
    
</dd>
</dl>

<dl>
<dd>

**facets:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Narrowings taken from a result's `facets`, e.g. facets=Color:Black. A call that uses `facets` costs 2 units instead of 1. Not available on amazon.fr (`region=FR`).
    
</dd>
</dl>

<dl>
<dd>

**price_min:** `typing.Optional[float]` — Lowest price to return, in decimal major units.
    
</dd>
</dl>

<dl>
<dd>

**price_max:** `typing.Optional[float]` — Highest price to return, in decimal major units.
    
</dd>
</dl>

<dl>
<dd>

**rating_min:** `typing.Optional[float]` — `4` only. Amazon's rating filter offers exactly one threshold, "4 Stars & Up"; any other value is a 400 rather than a silently different search. Not available on amazon.fr (`region=FR`).
    
</dd>
</dl>

<dl>
<dd>

**sort:** `typing.Optional[BrowseAmazonRequestSort]` — Result ordering: `best_match`, `price_asc`, `price_desc`, `newly_listed`, `avg_review` or `best_seller`. Defaults to `best_match`, Amazon's own relevance ordering.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.amazon.<a href="src/apinoa/amazon/client.py">categories</a>(...) -> CategoryListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `CategoryList` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/amazon/categories
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.amazon.categories()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**category_id:** `typing.Optional[str]` — Omit for the 40 departments; give a browse node (`172541`) or a department slug (`electronics`) to list that category's children. This is the one endpoint that takes either kind of id.
    
</dd>
</dl>

<dl>
<dd>

**region:** `typing.Optional[CategoriesAmazonRequestRegion]` — Which Amazon marketplace to query, by buyer country: US, CA, MX, BR, FR, IT, ES, NL, SE, TR, AE, SA, IN, JP, SG, AU. Defaults to US. Prices come back in that marketplace's own currency (JP in JPY, FR in EUR).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.amazon.<a href="src/apinoa/amazon/client.py">product</a>(...) -> ProductResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Product` in `data`. Costs 2 units, up to 32 units. Reference: https://apinoa.com/docs/api-reference/amazon/product
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.amazon.product()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `typing.Optional[str]` — The ASIN (or a book's ISBN-10), as a search item's `id` carries it. Pass this or `url`.
    
</dd>
</dl>

<dl>
<dd>

**url:** `typing.Optional[str]` — An Amazon product page link instead of `id`, e.g. https://www.amazon.com/dp/B07JD5GLBN or https://www.amazon.co.jp/<name>/dp/<ASIN>. The link's site sets `region` (amazon.co.jp is JP); a `region` that disagrees with it is refused.
    
</dd>
</dl>

<dl>
<dd>

**include:** `typing.Optional[str]` — `offers` · `offers:5` · `offers:all` — the enumerated competing-seller offers, which are fetched separately and so opt-in. Depth counts pages of offers (10 offers each) and each page is charged; `all` walks to the end, capped at 30 pages.
    
</dd>
</dl>

<dl>
<dd>

**region:** `typing.Optional[ProductAmazonRequestRegion]` — Which Amazon marketplace to query, by buyer country: US, CA, MX, BR, FR, IT, ES, NL, SE, TR, AE, SA, IN, JP, SG, AU. Defaults to US. Prices come back in that marketplace's own currency (JP in JPY, FR in EUR).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## App Store
<details><summary><code>client.app_store.<a href="src/apinoa/app_store/client.py">search</a>(...) -> AppsPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `AppsPage` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/app-store/search
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.app_store.search()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**q:** `typing.Optional[str]` — The query, search operators included.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[SearchAppStoreRequestCountry]` — The market, as an ISO 3166 country code.
    
</dd>
</dl>

<dl>
<dd>

**lang:** `typing.Optional[str]` — Interface language.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Results wanted (default 50, at most 200). More than one page is charged per page.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The previous page's `cursor`. Pass it alone for the next page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.app_store.<a href="src/apinoa/app_store/client.py">app</a>(...) -> AppResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `App` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/app-store/app
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.app_store.app()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `typing.Optional[str]` — The app's App Store id: the number in its link (`…/id426826309`).
    
</dd>
</dl>

<dl>
<dd>

**url:** `typing.Optional[str]` — The app's App Store link, instead of `id`.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[AppAppStoreRequestCountry]` — The market, as an ISO 3166 country code.
    
</dd>
</dl>

<dl>
<dd>

**lang:** `typing.Optional[str]` — Interface language.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.app_store.<a href="src/apinoa/app_store/client.py">reviews</a>(...) -> AppReviewsPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `AppReviewsPage` in `data`. Costs 1 unit, up to 5 units. Reference: https://apinoa.com/docs/api-reference/app-store/reviews
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.app_store.reviews()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `typing.Optional[str]` — The app's App Store id: the number in its link (`…/id426826309`).
    
</dd>
</dl>

<dl>
<dd>

**url:** `typing.Optional[str]` — The app's App Store link, instead of `id`.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[ReviewsAppStoreRequestCountry]` — The market, as an ISO 3166 country code.
    
</dd>
</dl>

<dl>
<dd>

**lang:** `typing.Optional[str]` — Interface language.
    
</dd>
</dl>

<dl>
<dd>

**sort:** `typing.Optional[ReviewsAppStoreRequestSort]` — Review order.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Results wanted (default 20, at most 100). More than one page is charged per page.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The previous page's `cursor`. Pass it alone for the next page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Baidu
<details><summary><code>client.baidu.<a href="src/apinoa/baidu/client.py">search</a>(...) -> ResultsPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `ResultsPage` in `data`. Costs 1 unit, up to 5 units. Reference: https://apinoa.com/docs/api-reference/baidu/search
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.baidu.search()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**q:** `typing.Optional[str]` — The query, search operators included.
    
</dd>
</dl>

<dl>
<dd>

**image:** `typing.Optional[str]` — An image URL: a reverse-image search instead of `q` (`type=image`).
    
</dd>
</dl>

<dl>
<dd>

**type:** `typing.Optional[SearchBaiduRequestType]` — What to search: web results (default), news, images, videos or `image` for a reverse-image search.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[SearchBaiduRequestCountry]` — The market, as an ISO 3166 country code.
    
</dd>
</dl>

<dl>
<dd>

**time_range:** `typing.Optional[SearchBaiduRequestTimeRange]` — Only results from this past period.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Results wanted (default 10, at most 50). More than one page is charged per page.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The previous page's `cursor`. Pass it alone for the next page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.baidu.<a href="src/apinoa/baidu/client.py">suggestions</a>(...) -> SuggestionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Suggestions` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/baidu/suggestions
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.baidu.suggestions(
    q="q",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**q:** `str` — The query, search operators included.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[SuggestionsBaiduRequestCountry]` — The market, as an ISO 3166 country code.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Baidu Wenxin
<details><summary><code>client.baidu_wenxin.<a href="src/apinoa/baidu_wenxin/client.py">answer</a>(...) -> AnswerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Answer` in `data`. Costs 1 unit. POST only, with a JSON body. Reference: https://apinoa.com/docs/api-reference/baidu-wenxin/answer
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.baidu_wenxin.answer(
    prompt="prompt",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**prompt:** `str` — The question, as a person would type it.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[str]` — The market the answer is asked from, as an ISO 3166 country code. Each engine's page lists its countries.
    
</dd>
</dl>

<dl>
<dd>

**include:** `typing.Optional[AnswerBaiduWenxinRequestInclude]` — `page`: also return the answer as a self-contained HTML page, in `page`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Bing
<details><summary><code>client.bing.<a href="src/apinoa/bing/client.py">search</a>(...) -> ResultsPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `ResultsPage` in `data`. Costs 1 unit, up to 5 units. Reference: https://apinoa.com/docs/api-reference/bing/search
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.bing.search()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**q:** `typing.Optional[str]` — The query, search operators included.
    
</dd>
</dl>

<dl>
<dd>

**image:** `typing.Optional[str]` — An image URL: a reverse-image search instead of `q` (`type=image`).
    
</dd>
</dl>

<dl>
<dd>

**type:** `typing.Optional[SearchBingRequestType]` — What to search: web results (default), news, images, videos or `image` for a reverse-image search.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[SearchBingRequestCountry]` — The market, as an ISO 3166 country code.
    
</dd>
</dl>

<dl>
<dd>

**lang:** `typing.Optional[str]` — Interface language.
    
</dd>
</dl>

<dl>
<dd>

**device:** `typing.Optional[SearchBingRequestDevice]` — Which page to read: the desktop (default) or the mobile one.
    
</dd>
</dl>

<dl>
<dd>

**time_range:** `typing.Optional[SearchBingRequestTimeRange]` — Only results from this past period.
    
</dd>
</dl>

<dl>
<dd>

**safe:** `typing.Optional[SearchBingRequestSafe]` — Safe search.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Results wanted (default 10, at most 50). More than one page is charged per page.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The previous page's `cursor`. Pass it alone for the next page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.bing.<a href="src/apinoa/bing/client.py">suggestions</a>(...) -> SuggestionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Suggestions` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/bing/suggestions
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.bing.suggestions(
    q="q",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**q:** `str` — The query, search operators included.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[SuggestionsBingRequestCountry]` — The market, as an ISO 3166 country code.
    
</dd>
</dl>

<dl>
<dd>

**lang:** `typing.Optional[str]` — Interface language.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## ChatGPT
<details><summary><code>client.chatgpt.<a href="src/apinoa/chatgpt/client.py">answer</a>(...) -> AnswerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Answer` in `data`. Costs 1 unit, up to 5 units. POST only, with a JSON body. Reference: https://apinoa.com/docs/api-reference/chatgpt/answer
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.chatgpt.answer(
    prompt="prompt",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**prompt:** `str` — The question, as a person would type it.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[str]` — The market the answer is asked from, as an ISO 3166 country code. Each engine's page lists its countries.
    
</dd>
</dl>

<dl>
<dd>

**conversation:** `typing.Optional[str]` — An earlier answer's `conversation.id`: ask a follow-up in the same conversation.
    
</dd>
</dl>

<dl>
<dd>

**photos:** `typing.Optional[typing.List[str]]` — Up to four photos to ask about: https URLs, or `data:image/…;base64,` URLs.
    
</dd>
</dl>

<dl>
<dd>

**web_search:** `typing.Optional[bool]` — Let the engine search the web for the answer.
    
</dd>
</dl>

<dl>
<dd>

**follow_ups:** `typing.Optional[typing.List[str]]` — Up to 4 further questions, asked in order in the same conversation after `prompt`. Each answer is returned in `followUps` and billed like the first.
    
</dd>
</dl>

<dl>
<dd>

**include:** `typing.Optional[AnswerChatgptRequestInclude]` — `page`: also return the answer as a self-contained HTML page, in `page`.
    
</dd>
</dl>

<dl>
<dd>

**near:** `typing.Optional[str]` — Ask as if from this place: a city, region or US state ("Austin, Texas", "Austin, TX", "Texas"), or Google's canonical location name ("Austin,Texas,United States"). A name that matches more than one place is refused with the candidates. The place must be in the country asked.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Company
<details><summary><code>client.company.<a href="src/apinoa/company/client.py">technologies</a>(...) -> TechnologiesResultResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `TechnologiesResult` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/company/technologies
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.company.technologies(
    domain="domain",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**domain:** `str` — The company's domain, e.g. stripe.com. A web address (https://stripe.com/pricing) is accepted and read as its host.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Copilot
<details><summary><code>client.copilot.<a href="src/apinoa/copilot/client.py">answer</a>(...) -> AnswerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Answer` in `data`. Costs 1 unit. POST only, with a JSON body. Reference: https://apinoa.com/docs/api-reference/copilot/answer
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.copilot.answer(
    prompt="prompt",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**prompt:** `str` — The question, as a person would type it.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[str]` — The market the answer is asked from, as an ISO 3166 country code. Each engine's page lists its countries.
    
</dd>
</dl>

<dl>
<dd>

**include:** `typing.Optional[AnswerCopilotRequestInclude]` — `page`: also return the answer as a self-contained HTML page, in `page`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Daum
<details><summary><code>client.daum.<a href="src/apinoa/daum/client.py">search</a>(...) -> ResultsPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `ResultsPage` in `data`. Costs 1 unit, up to 5 units. Reference: https://apinoa.com/docs/api-reference/daum/search
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.daum.search()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**q:** `typing.Optional[str]` — The query, search operators included.
    
</dd>
</dl>

<dl>
<dd>

**type:** `typing.Optional[SearchDaumRequestType]` — What to search: web results (default), news, images or videos.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[SearchDaumRequestCountry]` — The market, as an ISO 3166 country code.
    
</dd>
</dl>

<dl>
<dd>

**device:** `typing.Optional[SearchDaumRequestDevice]` — Which page to read: the desktop (default) or the mobile one.
    
</dd>
</dl>

<dl>
<dd>

**time_range:** `typing.Optional[SearchDaumRequestTimeRange]` — Only results from this past period.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Results wanted (default 10, at most 240). More than one page is charged per page.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The previous page's `cursor`. Pass it alone for the next page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.daum.<a href="src/apinoa/daum/client.py">suggestions</a>(...) -> SuggestionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Suggestions` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/daum/suggestions
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.daum.suggestions(
    q="q",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**q:** `str` — The query, search operators included.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[SuggestionsDaumRequestCountry]` — The market, as an ISO 3166 country code.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Doubao
<details><summary><code>client.doubao.<a href="src/apinoa/doubao/client.py">answer</a>(...) -> AnswerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Answer` in `data`. Costs 1 unit. POST only, with a JSON body. Reference: https://apinoa.com/docs/api-reference/doubao/answer
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.doubao.answer(
    prompt="prompt",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**prompt:** `str` — The question, as a person would type it.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[str]` — The market the answer is asked from, as an ISO 3166 country code. Each engine's page lists its countries.
    
</dd>
</dl>

<dl>
<dd>

**conversation:** `typing.Optional[str]` — An earlier answer's `conversation.id`: ask a follow-up in the same conversation.
    
</dd>
</dl>

<dl>
<dd>

**include:** `typing.Optional[AnswerDoubaoRequestInclude]` — `page`: also return the answer as a self-contained HTML page, in `page`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## DuckDuckGo
<details><summary><code>client.duckduckgo.<a href="src/apinoa/duckduckgo/client.py">search</a>(...) -> ResultsPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `ResultsPage` in `data`. Costs 1 unit, up to 10 units. Reference: https://apinoa.com/docs/api-reference/duckduckgo/search
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.duckduckgo.search()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**q:** `typing.Optional[str]` — The query, search operators included.
    
</dd>
</dl>

<dl>
<dd>

**type:** `typing.Optional[SearchDuckduckgoRequestType]` — What to search: web results (default), news, images or videos.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[SearchDuckduckgoRequestCountry]` — The market, as an ISO 3166 country code.
    
</dd>
</dl>

<dl>
<dd>

**time_range:** `typing.Optional[SearchDuckduckgoRequestTimeRange]` — Only results from this past period.
    
</dd>
</dl>

<dl>
<dd>

**safe:** `typing.Optional[SearchDuckduckgoRequestSafe]` — Safe search.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Results wanted (default 10, at most 100). More than one page is charged per page.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The previous page's `cursor`. Pass it alone for the next page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.duckduckgo.<a href="src/apinoa/duckduckgo/client.py">suggestions</a>(...) -> SuggestionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Suggestions` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/duckduckgo/suggestions
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.duckduckgo.suggestions(
    q="q",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**q:** `str` — The query, search operators included.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[SuggestionsDuckduckgoRequestCountry]` — The market, as an ISO 3166 country code.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Facebook
<details><summary><code>client.facebook.<a href="src/apinoa/facebook/client.py">profile</a>(...) -> AccountResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Account` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/facebook/profile
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.facebook.profile()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**username:** `typing.Optional[str]` — The Page's vanity name (e.g. nasa), its numeric id, or the Page URL.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Gemini
<details><summary><code>client.gemini.<a href="src/apinoa/gemini/client.py">answer</a>(...) -> AnswerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Answer` in `data`. Costs 1 unit, up to 5 units. POST only, with a JSON body. Reference: https://apinoa.com/docs/api-reference/gemini/answer
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.gemini.answer(
    prompt="prompt",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**prompt:** `str` — The question, as a person would type it.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[str]` — The market the answer is asked from, as an ISO 3166 country code. Each engine's page lists its countries.
    
</dd>
</dl>

<dl>
<dd>

**conversation:** `typing.Optional[str]` — An earlier answer's `conversation.id`: ask a follow-up in the same conversation.
    
</dd>
</dl>

<dl>
<dd>

**follow_ups:** `typing.Optional[typing.List[str]]` — Up to 4 further questions, asked in order in the same conversation after `prompt`. Each answer is returned in `followUps` and billed like the first.
    
</dd>
</dl>

<dl>
<dd>

**include:** `typing.Optional[AnswerGeminiRequestInclude]` — `page`: also return the answer as a self-contained HTML page, in `page`.
    
</dd>
</dl>

<dl>
<dd>

**near:** `typing.Optional[str]` — Ask as if from this place: a city, region or US state ("Austin, Texas", "Austin, TX", "Texas"), or Google's canonical location name ("Austin,Texas,United States"). A name that matches more than one place is refused with the candidates. The place must be in the country asked.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Google
<details><summary><code>client.google.<a href="src/apinoa/google/client.py">search</a>(...) -> ResultsPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `ResultsPage` in `data`. Costs 1 unit, up to 10 units. Reference: https://apinoa.com/docs/api-reference/google/search
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.google.search()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**q:** `typing.Optional[str]` — The query, search operators included.
    
</dd>
</dl>

<dl>
<dd>

**image:** `typing.Optional[str]` — An image URL: a reverse-image search instead of `q` (`type=image`).
    
</dd>
</dl>

<dl>
<dd>

**type:** `typing.Optional[SearchGoogleRequestType]` — What to search: web results (default), news, images, videos or `image` for a reverse-image search.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[SearchGoogleRequestCountry]` — The market, as an ISO 3166 country code.
    
</dd>
</dl>

<dl>
<dd>

**lang:** `typing.Optional[str]` — Interface language.
    
</dd>
</dl>

<dl>
<dd>

**device:** `typing.Optional[SearchGoogleRequestDevice]` — Which page to read: the desktop (default) or the mobile one.
    
</dd>
</dl>

<dl>
<dd>

**time_range:** `typing.Optional[SearchGoogleRequestTimeRange]` — Only results from this past period.
    
</dd>
</dl>

<dl>
<dd>

**safe:** `typing.Optional[SearchGoogleRequestSafe]` — Safe search.
    
</dd>
</dl>

<dl>
<dd>

**near:** `typing.Optional[str]` — Search as if from this place: a city, region or US state ("Austin, Texas", "Austin, TX", "Texas"), or Google's canonical location name ("Austin,Texas,United States"). A name that matches more than one place is refused with the candidates. Sets `country` to the place's country when `country` is not given.
    
</dd>
</dl>

<dl>
<dd>

**uule:** `typing.Optional[str]` — Search as if from this place, as Google's own `uule` value (`w+…`). Instead of `near`.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Results wanted (default 10, at most 50). More than one page is charged per page.
    
</dd>
</dl>

<dl>
<dd>

**pages:** `typing.Optional[int]` — Result pages to read in one call (1-10), returned as one list. Instead of `limit`; each page past the first is charged as one more unit.
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — The result page to start at (1-10): `page=3` reads page 3 alone, the way Google numbers its pages. With `pages` or `limit`, reading goes on from there (no further than page 10). Not with `cursor`, which already knows its page.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The previous page's `cursor`. Pass it alone for the next page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.google.<a href="src/apinoa/google/client.py">suggestions</a>(...) -> SuggestionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Suggestions` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/google/suggestions
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.google.suggestions(
    q="q",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**q:** `str` — The query, search operators included.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[SuggestionsGoogleRequestCountry]` — The market, as an ISO 3166 country code.
    
</dd>
</dl>

<dl>
<dd>

**lang:** `typing.Optional[str]` — Interface language.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.google.<a href="src/apinoa/google/client.py">places</a>(...) -> PlacesPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `PlacesPage` in `data`. Costs 1 unit, up to 5 units. Reference: https://apinoa.com/docs/api-reference/google/places
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.google.places()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**q:** `typing.Optional[str]` — The query, search operators included.
    
</dd>
</dl>

<dl>
<dd>

**location:** `typing.Optional[str]` — Search as if from this point: `lat,lng`.
    
</dd>
</dl>

<dl>
<dd>

**near:** `typing.Optional[str]` — Search around this place name, or a `lat,lng` point.
    
</dd>
</dl>

<dl>
<dd>

**uule:** `typing.Optional[str]` — Search as if from this place, as Google's own `uule` value (`w+…`). Instead of `near`.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[PlacesGoogleRequestCountry]` — The market, as an ISO 3166 country code.
    
</dd>
</dl>

<dl>
<dd>

**lang:** `typing.Optional[str]` — Interface language.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Results wanted (default 20, at most 100). More than one page is charged per page.
    
</dd>
</dl>

<dl>
<dd>

**pages:** `typing.Optional[int]` — Pages of 20 places to read in one call (1-5), returned as one list. Instead of `limit`; each page past the first is charged as one more unit.
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — The page of 20 places to start at (1-5): `page=3` reads places 41-60 alone. With `pages` or `limit`, reading goes on from there (no further than page 5). Not with `cursor`, which already knows its page.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The previous page's `cursor`. Pass it alone for the next page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.google.<a href="src/apinoa/google/client.py">place</a>(...) -> SerpPlaceResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `SerpPlace` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/google/place
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.google.place()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `typing.Optional[str]` — The place's id, as `places` returns it.
    
</dd>
</dl>

<dl>
<dd>

**url:** `typing.Optional[str]` — A Google Maps place URL.
    
</dd>
</dl>

<dl>
<dd>

**lang:** `typing.Optional[str]` — Interface language.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.google.<a href="src/apinoa/google/client.py">reviews</a>(...) -> PlaceReviewsPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `PlaceReviewsPage` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/google/reviews
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.google.reviews()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**place:** `typing.Optional[str]` — The place's id, as `places` returns it.
    
</dd>
</dl>

<dl>
<dd>

**url:** `typing.Optional[str]` — A Google Maps place URL.
    
</dd>
</dl>

<dl>
<dd>

**sort:** `typing.Optional[ReviewsGoogleRequestSort]` — Review order: most relevant (default), newest, highest or lowest rated. Each order gives its own five reviews.
    
</dd>
</dl>

<dl>
<dd>

**lang:** `typing.Optional[str]` — Interface language.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.google.<a href="src/apinoa/google/client.py">goto</a>(...) -> ResolvedLinkResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `ResolvedLink` in `data`. Costs 0 units. Reference: https://apinoa.com/docs/api-reference/google/goto
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.google.goto(
    url="url",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**url:** `str` — A result's `url` that is still a Google link (`https://www.google.com/goto?url=…`), as a search, an AI Overview or AI Mode returned it.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## GoogleAds
<details><summary><code>client.google_ads.<a href="src/apinoa/google_ads/client.py">advertisers</a>(...) -> AdvertiserPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `AdvertiserPage` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/google-ads/advertisers
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.google_ads.advertisers()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**query:** `typing.Optional[str]` — An advertiser's name or a website: the advertisers whose name matches, each with the `id` that `ads?advertiser=` takes, and the matching websites (for `ads?domain=`).
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[str]` — Only advertisers whose ads were shown in this country (ISO 3166-1 alpha-2). Default: anywhere.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Advertisers per page, 1–100. Up to 10 (the default) also lists matching websites; more pages through every advertiser that matches.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — Opaque cursor from the previous page's `cursor`. Pass it alone for the next page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.google_ads.<a href="src/apinoa/google_ads/client.py">advertiser</a>(...) -> AdvertiserResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Advertiser` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/google-ads/advertiser
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.google_ads.advertiser()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `typing.Optional[str]` — The advertiser id (AR…), or its Transparency Center URL.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[str]` — The country to read the advertiser for (ISO 3166-1 alpha-2). Default: anywhere.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.google_ads.<a href="src/apinoa/google_ads/client.py">ads</a>(...) -> AdPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `AdPage` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/google-ads/ads
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.google_ads.ads()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**advertiser:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Every ad these advertisers ran: up to 10 advertiser ids (AR…), comma-separated (`advertisers?query=` finds one by name).
    
</dd>
</dl>

<dl>
<dd>

**domain:** `typing.Optional[str]` — Every ad that leads to this website (nike.com), whichever advertiser ran it.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[str]` — Only ads shown in this country (ISO 3166-1 alpha-2). Default: anywhere.
    
</dd>
</dl>

<dl>
<dd>

**platform:** `typing.Optional[AdsGoogleAdsRequestPlatform]` — Only ads shown on this Google platform: search, youtube, shopping, maps or play.
    
</dd>
</dl>

<dl>
<dd>

**format:** `typing.Optional[AdsGoogleAdsRequestFormat]` — Only ads of this format: text, image or video.
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `typing.Optional[str]` — Only ads shown on or after this day (YYYY-MM-DD).
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Only ads shown on or before this day (YYYY-MM-DD).
    
</dd>
</dl>

<dl>
<dd>

**political:** `typing.Optional[bool]` — Political ads only (the Transparency Center's political ads report): these state impressions, spend and regions.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Ads per page, 1–100 (default 40).
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — Opaque cursor from the previous page's `cursor`. Pass it alone for the next page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.google_ads.<a href="src/apinoa/google_ads/client.py">ad</a>(...) -> AdResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Ad` in `data`. Costs 1 unit, up to 11 units. Reference: https://apinoa.com/docs/api-reference/google-ads/ad
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.google_ads.ad()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `typing.Optional[str]` — The ad's id (CR…) with `advertiser`, or the ad's Transparency Center URL (…/advertiser/AR…/creative/CR…).
    
</dd>
</dl>

<dl>
<dd>

**advertiser:** `typing.Optional[str]` — The advertiser id (AR…) that ran the ad; not needed with the ad's URL.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[str]` — The country to read the ad for: it decides which countries come back, and in the EU their impressions. Default: the URL's region, else anywhere.
    
</dd>
</dl>

<dl>
<dd>

**political:** `typing.Optional[bool]` — Read the ad from the political ads report (as `ads?political=true` lists it).
    
</dd>
</dl>

<dl>
<dd>

**include:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — content: also read each version's preview — the ad's text and pictures as it shows them, in `cards`. Best-effort: one unit per preview read; a preview that cannot be read is not billed and the ad is still returned.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Google AI Mode
<details><summary><code>client.google_ai_mode.<a href="src/apinoa/google_ai_mode/client.py">answer</a>(...) -> AnswerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Answer` in `data`. Costs 1 unit. POST only, with a JSON body. Reference: https://apinoa.com/docs/api-reference/google-ai-mode/answer
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.google_ai_mode.answer(
    prompt="prompt",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**prompt:** `str` — The question, as a person would type it.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[str]` — The market the answer is asked from, as an ISO 3166 country code. Each engine's page lists its countries.
    
</dd>
</dl>

<dl>
<dd>

**language:** `typing.Optional[str]` — The language to answer in, as a language tag (`en`, `ko-KR`).
    
</dd>
</dl>

<dl>
<dd>

**conversation:** `typing.Optional[str]` — An earlier answer's `conversation.id`: ask a follow-up in the same conversation.
    
</dd>
</dl>

<dl>
<dd>

**include:** `typing.Optional[AnswerGoogleAiModeRequestInclude]` — `page`: also return the answer as a self-contained HTML page, in `page`.
    
</dd>
</dl>

<dl>
<dd>

**near:** `typing.Optional[str]` — Ask as if from this place: a city, region or US state ("Austin, Texas", "Austin, TX", "Texas"), or Google's canonical location name ("Austin,Texas,United States"). A name that matches more than one place is refused with the candidates. The place must be in the country asked.
    
</dd>
</dl>

<dl>
<dd>

**uule:** `typing.Optional[str]` — Ask as if from this place, as Google's own `uule` value (`w+…`). Instead of `near`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## GoogleAio
<details><summary><code>client.google_aio.<a href="src/apinoa/google_aio/client.py">answer</a>(...) -> AnswerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Answer` in `data`. Costs 1 unit. POST only, with a JSON body. Reference: https://apinoa.com/docs/api-reference/google-aio/answer
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.google_aio.answer(
    prompt="prompt",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**prompt:** `str` — The question, as a person would type it.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[str]` — The market the answer is asked from, as an ISO 3166 country code. Each engine's page lists its countries.
    
</dd>
</dl>

<dl>
<dd>

**language:** `typing.Optional[str]` — The language to answer in, as a language tag (`en`, `ko-KR`).
    
</dd>
</dl>

<dl>
<dd>

**include:** `typing.Optional[AnswerGoogleAioRequestInclude]` — `page`: also return the answer as a self-contained HTML page, in `page`.
    
</dd>
</dl>

<dl>
<dd>

**near:** `typing.Optional[str]` — Ask as if from this place: a city, region or US state ("Austin, Texas", "Austin, TX", "Texas"), or Google's canonical location name ("Austin,Texas,United States"). A name that matches more than one place is refused with the candidates. The place must be in the country asked.
    
</dd>
</dl>

<dl>
<dd>

**uule:** `typing.Optional[str]` — Ask as if from this place, as Google's own `uule` value (`w+…`). Instead of `near`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Google Play
<details><summary><code>client.google_play.<a href="src/apinoa/google_play/client.py">search</a>(...) -> AppsPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `AppsPage` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/google-play/search
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.google_play.search()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**q:** `typing.Optional[str]` — The query, search operators included.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[SearchGooglePlayRequestCountry]` — The market, as an ISO 3166 country code.
    
</dd>
</dl>

<dl>
<dd>

**lang:** `typing.Optional[str]` — Interface language.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Results wanted (default 30, at most 30). More than one page is charged per page.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The previous page's `cursor`. Pass it alone for the next page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.google_play.<a href="src/apinoa/google_play/client.py">app</a>(...) -> AppResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `App` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/google-play/app
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.google_play.app()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `typing.Optional[str]` — The app's Play id: its package name (`com.strava`).
    
</dd>
</dl>

<dl>
<dd>

**url:** `typing.Optional[str]` — The app's Play link, instead of `id`.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[AppGooglePlayRequestCountry]` — The market, as an ISO 3166 country code.
    
</dd>
</dl>

<dl>
<dd>

**lang:** `typing.Optional[str]` — Interface language.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.google_play.<a href="src/apinoa/google_play/client.py">reviews</a>(...) -> AppReviewsPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `AppReviewsPage` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/google-play/reviews
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.google_play.reviews()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `typing.Optional[str]` — The app's Play id: its package name (`com.strava`).
    
</dd>
</dl>

<dl>
<dd>

**url:** `typing.Optional[str]` — The app's Play link, instead of `id`.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[ReviewsGooglePlayRequestCountry]` — The market, as an ISO 3166 country code.
    
</dd>
</dl>

<dl>
<dd>

**lang:** `typing.Optional[str]` — Interface language.
    
</dd>
</dl>

<dl>
<dd>

**sort:** `typing.Optional[ReviewsGooglePlayRequestSort]` — Review order.
    
</dd>
</dl>

<dl>
<dd>

**rating:** `typing.Optional[int]` — Only reviews with this many stars (1-5).
    
</dd>
</dl>

<dl>
<dd>

**device:** `typing.Optional[ReviewsGooglePlayRequestDevice]` — Reviews written on this kind of device (default phone).
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Results wanted (default 40, at most 200). More than one page is charged per page.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The previous page's `cursor`. Pass it alone for the next page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Google Shopping
<details><summary><code>client.google_shopping.<a href="src/apinoa/google_shopping/client.py">search</a>(...) -> SearchResultResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `SearchResult` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/google-shopping/search
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.google_shopping.search()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**query:** `typing.Optional[str]` — Keywords to search for.
    
</dd>
</dl>

<dl>
<dd>

**price_min:** `typing.Optional[float]` — Lowest price, in the market's currency (decimal major units).
    
</dd>
</dl>

<dl>
<dd>

**price_max:** `typing.Optional[float]` — Highest price, in the market's currency (decimal major units).
    
</dd>
</dl>

<dl>
<dd>

**facets:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — One value from a result's `facets` (include=facets), e.g. facets=Brand:<value>. Google applies one at a time.
    
</dd>
</dl>

<dl>
<dd>

**include:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — `facets` — the filter rail Google shows beside the results, on the same page (no extra request).
    
</dd>
</dl>

<dl>
<dd>

**region:** `typing.Optional[SearchGoogleShoppingRequestRegion]` — The market, ISO 3166-1 alpha-2: US (default), GB, CA, AU, BR, DE, FR, JP, ES. Sets the shops, prices and currency.
    
</dd>
</dl>

<dl>
<dd>

**near:** `typing.Optional[str]` — Shop as if from this place: a city, region or US state ("Austin, Texas", "Austin, TX", "Texas"), or Google's canonical location name. It must be in the market asked (`region`). A name that matches more than one place is refused with the candidates.
    
</dd>
</dl>

<dl>
<dd>

**uule:** `typing.Optional[str]` — Search as if from this place, as Google's own `uule` value (`w+…`). Instead of `near`.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — Next page: pass the previous result's `cursor` alone.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.google_shopping.<a href="src/apinoa/google_shopping/client.py">product</a>(...) -> ProductResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Product` in `data`. Costs 1 unit, up to 21 units. Reference: https://apinoa.com/docs/api-reference/google-shopping/product
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.google_shopping.product()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `typing.Optional[str]` — The product, as a search item's `id` carries it.
    
</dd>
</dl>

<dl>
<dd>

**url:** `typing.Optional[str]` — A Google Shopping product link instead of `id` (the `url` a search item carries).
    
</dd>
</dl>

<dl>
<dd>

**include:** `typing.Optional[str]` — `offers` · `offers:5` · `offers:all` — every merchant selling the product, 10 per request after the 3 the page shows. Depth counts requests and each is charged; `all` walks to the end, capped at 20.
    
</dd>
</dl>

<dl>
<dd>

**region:** `typing.Optional[ProductGoogleShoppingRequestRegion]` — The market, ISO 3166-1 alpha-2: US (default), GB, CA, AU, BR, DE, FR, JP, ES. Sets the shops, prices and currency.
    
</dd>
</dl>

<dl>
<dd>

**near:** `typing.Optional[str]` — Shop as if from this place: a city, region or US state ("Austin, Texas", "Austin, TX", "Texas"), or Google's canonical location name. It must be in the market asked (`region`). A name that matches more than one place is refused with the candidates.
    
</dd>
</dl>

<dl>
<dd>

**uule:** `typing.Optional[str]` — Search as if from this place, as Google's own `uule` value (`w+…`). Instead of `near`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.google_shopping.<a href="src/apinoa/google_shopping/client.py">reviews</a>(...) -> ReviewPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `ReviewPage` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/google-shopping/reviews
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.google_shopping.reviews()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `typing.Optional[str]` — The product, as a search item's `id` carries it. Only a product Google groups across stores (an id of digits only) has reviews.
    
</dd>
</dl>

<dl>
<dd>

**url:** `typing.Optional[str]` — A Google Shopping product link instead of `id` (the `url` a search item carries).
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — Next page: pass the previous result's `cursor` alone.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Google Trends
<details><summary><code>client.google_trends.<a href="src/apinoa/google_trends/client.py">explore</a>(...) -> TrendsExploreResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `TrendsExplore` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/google-trends/explore
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.google_trends.explore(
    terms="terms",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**terms:** `str` — Up to five search terms to compare, separated by commas.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[ExploreGoogleTrendsRequestCountry]` — The country, as an ISO 3166 code. Absent: worldwide.
    
</dd>
</dl>

<dl>
<dd>

**subregion:** `typing.Optional[str]` — A state, province or US metro inside `country` (`US-CA`, `US-CA-807`), instead of the whole country.
    
</dd>
</dl>

<dl>
<dd>

**time_range:** `typing.Optional[ExploreGoogleTrendsRequestTimeRange]` — The period: the past hour, 4 hours, day, week (7 days), month, quarter (3 months), year (12 months, the default), 5 years, or `all` (since 2004).
    
</dd>
</dl>

<dl>
<dd>

**from:** `typing.Optional[str]` — A custom period's first day (`YYYY-MM-DD`), or hour within the past week (`YYYY-MM-DDTHH`), with `to`.
    
</dd>
</dl>

<dl>
<dd>

**to:** `typing.Optional[str]` — A custom period's last day (`YYYY-MM-DD`) or hour (`YYYY-MM-DDTHH`), with `from`.
    
</dd>
</dl>

<dl>
<dd>

**category:** `typing.Optional[int]` — A Trends category id, to measure the terms within it (0 = all categories).
    
</dd>
</dl>

<dl>
<dd>

**property:** `typing.Optional[ExploreGoogleTrendsRequestProperty]` — Which Google search: web (default), images, news, shopping or youtube.
    
</dd>
</dl>

<dl>
<dd>

**lang:** `typing.Optional[str]` — Interface language: the language of topic names and labels (`en`, `pt-BR`).
    
</dd>
</dl>

<dl>
<dd>

**resolution:** `typing.Optional[ExploreGoogleTrendsRequestResolution]` — Interest by region by country, region, metro (US only) or city. Default: the next level below the place asked.
    
</dd>
</dl>

<dl>
<dd>

**low_volume:** `typing.Optional[bool]` — Include regions with low search volume in interest by region.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.google_trends.<a href="src/apinoa/google_trends/client.py">trending</a>(...) -> TrendingPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `TrendingPage` in `data`. Costs 1 unit, up to 2 units. Reference: https://apinoa.com/docs/api-reference/google-trends/trending
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.google_trends.trending(
    country="AE",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**country:** `TrendingGoogleTrendsRequestCountry` — The country, as an ISO 3166 code.
    
</dd>
</dl>

<dl>
<dd>

**subregion:** `typing.Optional[str]` — A state or province inside `country` (`US-CA`).
    
</dd>
</dl>

<dl>
<dd>

**window:** `typing.Optional[TrendingGoogleTrendsRequestWindow]` — The period: past 4 hours, 24 hours (default), 48 hours or 7 days.
    
</dd>
</dl>

<dl>
<dd>

**category:** `typing.Optional[int]` — Only trends in this category (trending now's own 1-20; 0 = all).
    
</dd>
</dl>

<dl>
<dd>

**lang:** `typing.Optional[str]` — Interface language: the language of topic names and labels (`en`, `pt-BR`).
    
</dd>
</dl>

<dl>
<dd>

**include:** `typing.Optional[TrendingGoogleTrendsRequestInclude]` — `articles`: every news article Trends holds for each trend, for the first 300 trends (charged as one more unit).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Instagram
<details><summary><code>client.instagram.<a href="src/apinoa/instagram/client.py">profile</a>(...) -> AccountResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Account` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/instagram/profile
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.instagram.profile()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**username:** `typing.Optional[str]` — Creator @handle (with or without @), or the profile URL.
    
</dd>
</dl>

<dl>
<dd>

**include:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Attach from the same page, at no extra cost: posts (the creator's latest posts, ext.posts).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.instagram.<a href="src/apinoa/instagram/client.py">post</a>(...) -> PostResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Post` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/instagram/post
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.instagram.post()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `typing.Optional[str]` — Post shortcode, or the post URL (…/p/<code>/, …/reel/<code>/, …/tv/<code>/).
    
</dd>
</dl>

<dl>
<dd>

**include:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Attach from the same page, at no extra cost: comments (the first comments, ext.comments), authorPosts (the author's other recent posts, ext.authorPosts).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.instagram.<a href="src/apinoa/instagram/client.py">posts</a>(...) -> PostPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `PostPage` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/instagram/posts
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.instagram.posts()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**username:** `typing.Optional[str]` — Creator @handle (with or without @), or the profile URL.
    
</dd>
</dl>

<dl>
<dd>

**type:** `typing.Optional[PostsInstagramRequestType]` — username: the creator's posts (default) or reels.
    
</dd>
</dl>

<dl>
<dd>

**hashtag:** `typing.Optional[str]` — Top posts under a hashtag: with or without #, or its page URL.
    
</dd>
</dl>

<dl>
<dd>

**location:** `typing.Optional[str]` — Posts at a location: numeric location id or URL (…/explore/locations/<id>/). One page: Instagram shows the rest only to signed-in users.
    
</dd>
</dl>

<dl>
<dd>

**query:** `typing.Optional[str]` — Search posts by keyword — a word, a phrase, a hashtag word or a brand name (mostly reels, Instagram's top results). `ext` carries Instagram's description of the keyword and its related searches. Some keywords Instagram shows only to signed-in users.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — Opaque cursor from the previous page's `cursor`. Pass it alone for the next page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.instagram.<a href="src/apinoa/instagram/client.py">comments</a>(...) -> CommentPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `CommentPage` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/instagram/comments
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.instagram.comments()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**post:** `typing.Optional[str]` — The post's comments: shortcode or URL.
    
</dd>
</dl>

<dl>
<dd>

**sort:** `typing.Optional[CommentsInstagramRequestSort]` — recent (newest first) — the only order Instagram serves logged-out visitors.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — Opaque cursor from the previous page's `cursor`. Pass it alone for the next page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.instagram.<a href="src/apinoa/instagram/client.py">group</a>(...) -> GroupResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Group` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/instagram/group
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.instagram.group()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**hashtag:** `typing.Optional[str]` — A hashtag: with or without #, or its page URL.
    
</dd>
</dl>

<dl>
<dd>

**location:** `typing.Optional[str]` — A location: numeric id or URL (…/explore/locations/<id>/).
    
</dd>
</dl>

<dl>
<dd>

**sound:** `typing.Optional[str]` — A sound: audio id or its page URL (…/reels/audio/<id>/). Returns the track — `audio.url` is the full-length audio file, with title, artist and length — licensed music or a creator's original audio.
    
</dd>
</dl>

<dl>
<dd>

**include:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Attach from the same page, at no extra cost: posts (the tag's top posts / the location's posts / the reels using the sound, ext.posts).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.instagram.<a href="src/apinoa/instagram/client.py">groups</a>(...) -> GroupPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `GroupPage` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/instagram/groups
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.instagram.groups()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**username:** `typing.Optional[str]` — Creator @handle (with or without @), or the profile URL.
    
</dd>
</dl>

<dl>
<dd>

**type:** `typing.Optional[GroupsInstagramRequestType]` — highlights (a creator's highlight reels).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## LinkedIn
<details><summary><code>client.linkedin.<a href="src/apinoa/linkedin/client.py">profile</a>(...) -> AccountResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Account` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/linkedin/profile
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.linkedin.profile()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**username:** `typing.Optional[str]` — Person vanity handle (with or without in/, e.g. williamhgates), or the profile URL.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.linkedin.<a href="src/apinoa/linkedin/client.py">post</a>(...) -> PostResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Post` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/linkedin/post
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.linkedin.post()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `typing.Optional[str]` — Activity id, urn:li:activity:<id>, or the post URL.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.linkedin.<a href="src/apinoa/linkedin/client.py">posts</a>(...) -> PostPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `PostPage` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/linkedin/posts
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.linkedin.posts()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**username:** `typing.Optional[str]` — Person vanity handle (with or without in/, e.g. williamhgates), or the profile URL.
    
</dd>
</dl>

<dl>
<dd>

**company:** `typing.Optional[str]` — Company vanity name (with or without company/, e.g. microsoft), or the company URL.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Most posts to return (LinkedIn shows the most recent few).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.linkedin.<a href="src/apinoa/linkedin/client.py">comments</a>(...) -> CommentPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `CommentPage` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/linkedin/comments
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.linkedin.comments()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**post:** `typing.Optional[str]` — The post's comments: activity id, urn:li:activity:<id>, or URL.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Most comments to return (LinkedIn shows a post's top few).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.linkedin.<a href="src/apinoa/linkedin/client.py">group</a>(...) -> GroupResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Group` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/linkedin/group
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.linkedin.group()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**company:** `typing.Optional[str]` — Company vanity name (with or without company/, e.g. microsoft), or the company URL.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.linkedin.<a href="src/apinoa/linkedin/client.py">job</a>(...) -> JobResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Job` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/linkedin/job
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.linkedin.job()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `typing.Optional[str]` — Numeric job id, urn:li:jobPosting:<id>, or the job URL.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.linkedin.<a href="src/apinoa/linkedin/client.py">jobs</a>(...) -> JobPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `JobPage` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/linkedin/jobs
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.linkedin.jobs()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**query:** `typing.Optional[str]` — Job search keywords (e.g. software engineer).
    
</dd>
</dl>

<dl>
<dd>

**company:** `typing.Optional[str]` — Only this company's jobs: its vanity name (e.g. stripe), its company URL, or its numeric LinkedIn company id.
    
</dd>
</dl>

<dl>
<dd>

**location:** `typing.Optional[str]` — Location name (e.g. United States). Default: worldwide.
    
</dd>
</dl>

<dl>
<dd>

**posted_within:** `typing.Optional[JobsLinkedinRequestPostedWithin]` — Only jobs posted within the past day, week, or month.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — Opaque cursor from the previous page's `cursor`. Pass it alone for the next page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## LinkedinAds
<details><summary><code>client.linkedin_ads.<a href="src/apinoa/linkedin_ads/client.py">ads</a>(...) -> AdPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `AdPage` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/linkedin-ads/ads
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.linkedin_ads.ads()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**query:** `typing.Optional[str]` — Keywords to search the Ad Library for.
    
</dd>
</dl>

<dl>
<dd>

**advertiser:** `typing.Optional[str]` — Every ad one company runs, by its numeric LinkedIn company id (an ad's `advertiser.id`).
    
</dd>
</dl>

<dl>
<dd>

**company:** `typing.Optional[str]` — Every ad one company runs: its vanity name (e.g. microsoft), its company URL, or its numeric LinkedIn company id.
    
</dd>
</dl>

<dl>
<dd>

**advertiser_name:** `typing.Optional[str]` — Ads from advertisers whose name matches this one (LinkedIn matches loosely: "Microsoft" also finds "Microsoft Azure"). For one company exactly, use `advertiser` or `company`.
    
</dd>
</dl>

<dl>
<dd>

**payer:** `typing.Optional[str]` — Ads paid for by this payer, as an ad's `paidBy` names it.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Only ads shown in these countries: ISO 3166-1 alpha-2 codes, comma-separated (e.g. DE,FR). Default: every country.
    
</dd>
</dl>

<dl>
<dd>

**date_option:** `typing.Optional[AdsLinkedinAdsRequestDateOption]` — Only ads shown in this window: last-30-days, current-month, current-year or last-year. Default: the last twelve months.
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `typing.Optional[str]` — With endDate: only ads shown from this day (YYYY-MM-DD), at most twelve months back.
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — With startDate: only ads shown up to this day (YYYY-MM-DD).
    
</dd>
</dl>

<dl>
<dd>

**sort:** `typing.Optional[AdsLinkedinAdsRequestSort]` — newest first (default) or oldest first.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — Opaque cursor from the previous page's `cursor`. Pass it alone for the next page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.linkedin_ads.<a href="src/apinoa/linkedin_ads/client.py">ad</a>(...) -> AdResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Ad` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/linkedin-ads/ad
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.linkedin_ads.ad()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `typing.Optional[str]` — The ad's Ad Library id, or its Ad Library URL (linkedin.com/ad-library/detail/<id>).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## MetaAds
<details><summary><code>client.meta_ads.<a href="src/apinoa/meta_ads/client.py">ads</a>(...) -> AdPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `AdPage` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/meta-ads/ads
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.meta_ads.ads()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**query:** `typing.Optional[str]` — Keywords to search the Ad Library for.
    
</dd>
</dl>

<dl>
<dd>

**advertiser:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — The advertiser's id, as `advertisers` returns it (or an ad's `advertiser.id`): every ad it runs. With `query`, up to 10 ids, comma-separated, narrow the keyword search to those advertisers.
    
</dd>
</dl>

<dl>
<dd>

**exact:** `typing.Optional[bool]` — query: match the exact phrase instead of any of its words.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[str]` — Where the ads ran: an ISO 3166-1 alpha-2 code, or ALL (default).
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[AdsMetaAdsRequestStatus]` — active (default), inactive or all.
    
</dd>
</dl>

<dl>
<dd>

**ad_type:** `typing.Optional[AdsMetaAdsRequestAdType]` — all (default), or one special category: political (social issues, elections or politics), housing, employment, credit.
    
</dd>
</dl>

<dl>
<dd>

**media_type:** `typing.Optional[AdsMetaAdsRequestMediaType]` — all (default), image, video, meme, image_and_meme, none.
    
</dd>
</dl>

<dl>
<dd>

**platforms:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Only ads that ran on these platforms.
    
</dd>
</dl>

<dl>
<dd>

**languages:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Only ads in these languages (ISO 639-1).
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `typing.Optional[str]` — Only ads that started running on or after this day (YYYY-MM-DD).
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Only ads that started running on or before this day (YYYY-MM-DD).
    
</dd>
</dl>

<dl>
<dd>

**sort:** `typing.Optional[AdsMetaAdsRequestSort]` — relevance (default), or impressions (highest first; Facebook states impressions for political ads).
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — Opaque cursor from the previous page's `cursor`. Pass it alone for the next page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.meta_ads.<a href="src/apinoa/meta_ads/client.py">advertisers</a>(...) -> AdvertiserPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `AdvertiserPage` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/meta-ads/advertisers
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.meta_ads.advertisers(
    query="query",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**query:** `str` — An advertiser's name (or part of it): the advertisers the Ad Library's search box suggests, each with the `id` that `ads?advertiser=` takes.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[str]` — Where the ads ran: an ISO 3166-1 alpha-2 code, or ALL (default).
    
</dd>
</dl>

<dl>
<dd>

**ad_type:** `typing.Optional[AdvertisersMetaAdsRequestAdType]` — all (default), or one special category: political (social issues, elections or politics), housing, employment, credit.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Meta AI
<details><summary><code>client.meta_ai.<a href="src/apinoa/meta_ai/client.py">answer</a>(...) -> AnswerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Answer` in `data`. Costs 1 unit. POST only, with a JSON body. Reference: https://apinoa.com/docs/api-reference/meta-ai/answer
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.meta_ai.answer(
    prompt="prompt",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**prompt:** `str` — The question, as a person would type it.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[str]` — The market the answer is asked from, as an ISO 3166 country code. Each engine's page lists its countries.
    
</dd>
</dl>

<dl>
<dd>

**include:** `typing.Optional[AnswerMetaAiRequestInclude]` — `page`: also return the answer as a self-contained HTML page, in `page`.
    
</dd>
</dl>

<dl>
<dd>

**near:** `typing.Optional[str]` — Ask as if from this place: a city, region or US state ("Austin, Texas", "Austin, TX", "Texas"), or Google's canonical location name ("Austin,Texas,United States"). A name that matches more than one place is refused with the candidates. The place must be in the country asked.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Naver
<details><summary><code>client.naver.<a href="src/apinoa/naver/client.py">search</a>(...) -> ResultsPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `ResultsPage` in `data`. Costs 1 unit, up to 5 units. Reference: https://apinoa.com/docs/api-reference/naver/search
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.naver.search()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**q:** `typing.Optional[str]` — The query, search operators included.
    
</dd>
</dl>

<dl>
<dd>

**type:** `typing.Optional[SearchNaverRequestType]` — What to search: web results (default), news, images or videos.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[SearchNaverRequestCountry]` — The market, as an ISO 3166 country code.
    
</dd>
</dl>

<dl>
<dd>

**device:** `typing.Optional[SearchNaverRequestDevice]` — Which page to read: the desktop (default) or the mobile one.
    
</dd>
</dl>

<dl>
<dd>

**time_range:** `typing.Optional[SearchNaverRequestTimeRange]` — Only results from this past period.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Results wanted (default 10, at most 100). More than one page is charged per page.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The previous page's `cursor`. Pass it alone for the next page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.naver.<a href="src/apinoa/naver/client.py">suggestions</a>(...) -> SuggestionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Suggestions` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/naver/suggestions
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.naver.suggestions(
    q="q",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**q:** `str` — The query, search operators included.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[SuggestionsNaverRequestCountry]` — The market, as an ISO 3166 country code.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.naver.<a href="src/apinoa/naver/client.py">places</a>(...) -> PlacesPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `PlacesPage` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/naver/places
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.naver.places()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**q:** `typing.Optional[str]` — The query, search operators included.
    
</dd>
</dl>

<dl>
<dd>

**type:** `typing.Optional[PlacesNaverRequestType]` — The map's place list (the only one Naver has).
    
</dd>
</dl>

<dl>
<dd>

**location:** `typing.Optional[str]` — Search as if from this point: `lat,lng`.
    
</dd>
</dl>

<dl>
<dd>

**near:** `typing.Optional[str]` — Search around this place name, or a `lat,lng` point.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[PlacesNaverRequestCountry]` — The market, as an ISO 3166 country code.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Results wanted (default 20, at most 100). More than one page is charged per page.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The previous page's `cursor`. Pass it alone for the next page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.naver.<a href="src/apinoa/naver/client.py">place</a>(...) -> SerpPlaceResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `SerpPlace` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/naver/place
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.naver.place()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `typing.Optional[str]` — The place's id, as `places` returns it.
    
</dd>
</dl>

<dl>
<dd>

**url:** `typing.Optional[str]` — A Naver Map place URL.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.naver.<a href="src/apinoa/naver/client.py">reviews</a>(...) -> PlaceReviewsPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `PlaceReviewsPage` in `data`. Costs 1 unit, up to 10 units. Reference: https://apinoa.com/docs/api-reference/naver/reviews
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.naver.reviews()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**place:** `typing.Optional[str]` — The place's id, as `places` returns it.
    
</dd>
</dl>

<dl>
<dd>

**sort:** `typing.Optional[ReviewsNaverRequestSort]` — Review order: Naver's recommended order (default) or newest first.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Results wanted (default 10, at most 100). More than one page is charged per page.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The previous page's `cursor`. Pass it alone for the next page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## NaverAiBrief
<details><summary><code>client.naver_ai_brief.<a href="src/apinoa/naver_ai_brief/client.py">answer</a>(...) -> AnswerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Answer` in `data`. Costs 1 unit. POST only, with a JSON body. Reference: https://apinoa.com/docs/api-reference/naver-ai-brief/answer
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.naver_ai_brief.answer(
    prompt="prompt",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**prompt:** `str` — The question, as a person would type it.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[str]` — The market the answer is asked from, as an ISO 3166 country code. Each engine's page lists its countries.
    
</dd>
</dl>

<dl>
<dd>

**include:** `typing.Optional[AnswerNaverAiBriefRequestInclude]` — `page`: also return the answer as a self-contained HTML page, in `page`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Naver AI Tab
<details><summary><code>client.naver_ai_tab.<a href="src/apinoa/naver_ai_tab/client.py">answer</a>(...) -> AnswerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Answer` in `data`. Costs 1 unit. POST only, with a JSON body. Reference: https://apinoa.com/docs/api-reference/naver-ai-tab/answer
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.naver_ai_tab.answer(
    prompt="prompt",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**prompt:** `str` — The question, as a person would type it.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[str]` — The market the answer is asked from, as an ISO 3166 country code. Each engine's page lists its countries.
    
</dd>
</dl>

<dl>
<dd>

**conversation:** `typing.Optional[str]` — An earlier answer's `conversation.id`: ask a follow-up in the same conversation.
    
</dd>
</dl>

<dl>
<dd>

**include:** `typing.Optional[AnswerNaverAiTabRequestInclude]` — `page`: also return the answer as a self-contained HTML page, in `page`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Qwen
<details><summary><code>client.qwen.<a href="src/apinoa/qwen/client.py">answer</a>(...) -> AnswerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Answer` in `data`. Costs 1 unit. POST only, with a JSON body. Reference: https://apinoa.com/docs/api-reference/qwen/answer
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.qwen.answer(
    prompt="prompt",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**prompt:** `str` — The question, as a person would type it.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[str]` — The market the answer is asked from, as an ISO 3166 country code. Each engine's page lists its countries.
    
</dd>
</dl>

<dl>
<dd>

**conversation:** `typing.Optional[str]` — An earlier answer's `conversation.id`: ask a follow-up in the same conversation.
    
</dd>
</dl>

<dl>
<dd>

**include:** `typing.Optional[AnswerQwenRequestInclude]` — `page`: also return the answer as a self-contained HTML page, in `page`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Reader
<details><summary><code>client.reader.<a href="src/apinoa/reader/client.py">page</a>(...) -> ReaderPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `ReaderPage` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/reader/page
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.reader.page(
    url="url",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**url:** `str` — The page's address, http or https.
    
</dd>
</dl>

<dl>
<dd>

**include:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Extra fields, comma-separated: `html` (the page as fetched), `contentHtml` (its main content as HTML), `text` (its main content as plain text), `links` (the links in its main content), `images` (the images in its main content).
    
</dd>
</dl>

<dl>
<dd>

**max_chars:** `typing.Optional[int]` — Cut `markdown` (and `text`) to at most this many characters, at a paragraph break where one is near; `truncated` is then true.
    
</dd>
</dl>

<dl>
<dd>

**format:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — What to return, comma-separated, for callers used to a `format` parameter: `markdown` is always returned; any other value is the same as `include` with it.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[PageReaderRequestCountry]` — Where the page is read from.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Reddit
<details><summary><code>client.reddit.<a href="src/apinoa/reddit/client.py">profile</a>(...) -> AccountResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Account` in `data`. Costs 1 unit, up to 5 units. Reference: https://apinoa.com/docs/api-reference/reddit/profile
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.reddit.profile()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**username:** `typing.Optional[str]` — Username, with or without u/, or the profile URL.
    
</dd>
</dl>

<dl>
<dd>

**include:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Extra reads to attach under `ext`: trophies (+1 unit).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.reddit.<a href="src/apinoa/reddit/client.py">profiles</a>(...) -> AccountPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `AccountPage` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/reddit/profiles
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.reddit.profiles()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**query:** `typing.Optional[str]` — Keywords to search accounts for.
    
</dd>
</dl>

<dl>
<dd>

**type:** `typing.Optional[ProfilesRedditRequestType]` — Without query: Reddit's directory of popular or newest user profiles.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Items per page, 1–100.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — Opaque cursor from the previous page's `cursor`. Pass it alone for the next page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.reddit.<a href="src/apinoa/reddit/client.py">post</a>(...) -> PostResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Post` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/reddit/post
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.reddit.post()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `typing.Optional[str]` — Post id (base36), fullname (t3_…), or the post URL (reddit.com, old.reddit.com, redd.it).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.reddit.<a href="src/apinoa/reddit/client.py">posts</a>(...) -> PostPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `PostPage` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/reddit/posts
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.reddit.posts()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**username:** `typing.Optional[str]` — A user's posts: username (with or without u/) or profile URL.
    
</dd>
</dl>

<dl>
<dd>

**community:** `typing.Optional[str]` — A community's posts: name (with or without r/) or URL; several joined by + (SaaS+startups) for one merged feed; all or popular for the whole site. With `query`, narrows the search to one community.
    
</dd>
</dl>

<dl>
<dd>

**query:** `typing.Optional[str]` — Search posts by keyword.
    
</dd>
</dl>

<dl>
<dd>

**ids:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Specific posts: ids, fullnames (t3_…) or URLs, 1–100 in one call.
    
</dd>
</dl>

<dl>
<dd>

**domain:** `typing.Optional[str]` — Posts linking to one site, across every community: its domain (github.com, i.redd.it) or a URL on it.
    
</dd>
</dl>

<dl>
<dd>

**related_to:** `typing.Optional[str]` — A post id or URL: the posts Reddit shows beside it as related, or with type crossposts its crossposts.
    
</dd>
</dl>

<dl>
<dd>

**type:** `typing.Optional[PostsRedditRequestType]` — query: media (only posts with images or video) · relatedTo: crossposts (the post's copies in other communities).
    
</dd>
</dl>

<dl>
<dd>

**sort:** `typing.Optional[PostsRedditRequestSort]` — Order. username: new, hot, top, controversial · community: hot, new, top, rising, controversial (several joined by +: not new) · query: relevance, hot, top, new, comments · domain: hot, new, top, rising, controversial · default feed: hot, new, top, rising, best (Reddit's front page).
    
</dd>
</dl>

<dl>
<dd>

**period:** `typing.Optional[PostsRedditRequestPeriod]` — Time window for sort top or controversial: hour, day, week, month, year or all.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[str]` — Default feed only: the country whose popular feed to read (ISO alpha-2). Not with sort new or best.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Items per page, 1–100.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — Opaque cursor from the previous page's `cursor`. Pass it alone for the next page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.reddit.<a href="src/apinoa/reddit/client.py">comments</a>(...) -> CommentPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `CommentPage` in `data`. Costs 1 unit, up to 3 units. Reference: https://apinoa.com/docs/api-reference/reddit/comments
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.reddit.comments()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**post:** `typing.Optional[str]` — A post's comments: post id, fullname (t3_…) or URL.
    
</dd>
</dl>

<dl>
<dd>

**comment:** `typing.Optional[str]` — With `post`: the comment whose replies to load (base36 id or t1_ fullname) — e.g. one whose `moreReplies` says replies were held back.
    
</dd>
</dl>

<dl>
<dd>

**username:** `typing.Optional[str]` — A user's comments: username or profile URL.
    
</dd>
</dl>

<dl>
<dd>

**community:** `typing.Optional[str]` — A community's newest comments across its posts: name (with or without r/) or URL; several joined by + (SaaS+startups); all for the whole site. With `query`, narrows the search to one community.
    
</dd>
</dl>

<dl>
<dd>

**query:** `typing.Optional[str]` — Search comments by keyword.
    
</dd>
</dl>

<dl>
<dd>

**sort:** `typing.Optional[CommentsRedditRequestSort]` — Order. post: confidence (Reddit's 'best'), top, new, controversial, old, qa · username: new, hot, top, controversial · query: relevance, top, new · community: newest first, no sort.
    
</dd>
</dl>

<dl>
<dd>

**period:** `typing.Optional[CommentsRedditRequestPeriod]` — Time window for sort top or controversial: hour, day, week, month, year or all.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Items per page, 1–100.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — Opaque cursor from the previous page's `cursor`. Pass it alone for the next page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.reddit.<a href="src/apinoa/reddit/client.py">group</a>(...) -> GroupResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Group` in `data`. Costs 1 unit, up to 4 units. Reference: https://apinoa.com/docs/api-reference/reddit/group
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.reddit.group()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**community:** `typing.Optional[str]` — Community name (with or without r/) or URL.
    
</dd>
</dl>

<dl>
<dd>

**include:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Extra reads to attach under `ext`, +1 unit each: rules; widgets (the sidebar: ID card, text, buttons, menus, images, recommended communities, events, post flairs); wiki (the wiki's front page, or `available: false` with Reddit's reason). The community's style is always in `ext.style` (it comes with the community), so `style` is accepted and free.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.reddit.<a href="src/apinoa/reddit/client.py">groups</a>(...) -> GroupPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `GroupPage` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/reddit/groups
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.reddit.groups()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**query:** `typing.Optional[str]` — Search communities by keyword.
    
</dd>
</dl>

<dl>
<dd>

**prefix:** `typing.Optional[str]` — Autocomplete: communities whose name starts with this (fast, one page).
    
</dd>
</dl>

<dl>
<dd>

**username:** `typing.Optional[str]` — The communities a user is active in (with type moderated: the ones they moderate): username or profile URL.
    
</dd>
</dl>

<dl>
<dd>

**type:** `typing.Optional[GroupsRedditRequestType]` — Alone: Reddit's directory of popular, newest or default communities · with username: moderated.
    
</dd>
</dl>

<dl>
<dd>

**include_nsfw:** `typing.Optional[bool]` — prefix only: include over-18 communities.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Items per page, 1–100.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — Opaque cursor from the previous page's `cursor`. Pass it alone for the next page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Seznam
<details><summary><code>client.seznam.<a href="src/apinoa/seznam/client.py">search</a>(...) -> ResultsPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `ResultsPage` in `data`. Costs 1 unit, up to 5 units. Reference: https://apinoa.com/docs/api-reference/seznam/search
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.seznam.search()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**q:** `typing.Optional[str]` — The query, search operators included.
    
</dd>
</dl>

<dl>
<dd>

**type:** `typing.Optional[SearchSeznamRequestType]` — What to search: web results (default), news, images or videos.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[SearchSeznamRequestCountry]` — The market, as an ISO 3166 country code.
    
</dd>
</dl>

<dl>
<dd>

**device:** `typing.Optional[SearchSeznamRequestDevice]` — Which page to read: the desktop (default) or the mobile one.
    
</dd>
</dl>

<dl>
<dd>

**time_range:** `typing.Optional[SearchSeznamRequestTimeRange]` — Only results from this past period.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Results wanted (default 10, at most 100). More than one page is charged per page.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The previous page's `cursor`. Pass it alone for the next page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.seznam.<a href="src/apinoa/seznam/client.py">suggestions</a>(...) -> SuggestionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Suggestions` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/seznam/suggestions
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.seznam.suggestions(
    q="q",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**q:** `str` — The query, search operators included.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[SuggestionsSeznamRequestCountry]` — The market, as an ISO 3166 country code.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Shopify
<details><summary><code>client.shopify.<a href="src/apinoa/shopify/client.py">search</a>(...) -> SearchResultResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `SearchResult` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/shopify/search
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.shopify.search(
    query="query",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**query:** `str` — Keywords to search for. Required: Shopify search always needs a keyword, which is also why Shopify has no keyword-less `browse`.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — Opaque; comes from the previous response and carries the page index. Shopify pages by cursor rather than by number — this is the only paging knob, and `page` is refused by name.
    
</dd>
</dl>

<dl>
<dd>

**region:** `typing.Optional[str]` — Buyer country as ISO 3166-1 alpha-2; sets availability, shipping and price.
    
</dd>
</dl>

<dl>
<dd>

**category_id:** `typing.Optional[str]` — Narrow to one category, by the marketplace's own id. Opaque and per-marketplace; take it from Product.category[].id or from a result's `facets`.
    
</dd>
</dl>

<dl>
<dd>

**price_min:** `typing.Optional[float]` — Lowest price to return, in decimal major units.
    
</dd>
</dl>

<dl>
<dd>

**price_max:** `typing.Optional[float]` — Highest price to return, in decimal major units.
    
</dd>
</dl>

<dl>
<dd>

**rating_min:** `typing.Optional[float]` — Lowest average star rating to return, on the marketplace's own 0-5 scale.
    
</dd>
</dl>

<dl>
<dd>

**condition:** `typing.Optional[SearchShopifyRequestCondition]` — Item condition: `new` or `used`. `refurbished` is refused by name rather than folded into `used` — the catalog sells new and secondhand, and those are different claims.
    
</dd>
</dl>

<dl>
<dd>

**in_stock:** `typing.Optional[bool]` — Only listings the marketplace reports as purchasable now.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.shopify.<a href="src/apinoa/shopify/client.py">image_search</a>(...) -> SearchResultResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `SearchResult` in `data`. Costs 1 unit. POST only, with a JSON body. Reference: https://apinoa.com/docs/api-reference/shopify/image-search
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment
from apinoa.shopify import ImageSearchShopifyRequestImage

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.shopify.image_search(
    image=ImageSearchShopifyRequestImage(
        content_type="contentType",
        data="data",
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**image:** `ImageSearchShopifyRequestImage` — Base64 image input for visual search; the image is the anchor and `query` narrows it — the reverse of `search`. Up to ~6MB of base64; supported types are jpeg, png, webp, gif and avif.
    
</dd>
</dl>

<dl>
<dd>

**query:** `typing.Optional[str]` — Optional text that refines the image — the reverse of `search`, where the query anchors the result. For example, a sneaker photo with `query=wool` returns wool sneakers rather than any sneaker of that shape.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — Opaque; comes from the previous response and carries the page index. Shopify pages by cursor rather than by number — this is the only paging knob, and `page` is refused by name.
    
</dd>
</dl>

<dl>
<dd>

**region:** `typing.Optional[str]` — Buyer country as ISO 3166-1 alpha-2; sets availability, shipping and price.
    
</dd>
</dl>

<dl>
<dd>

**category_id:** `typing.Optional[str]` — Narrow to one category, by the marketplace's own id. Opaque and per-marketplace; take it from Product.category[].id or from a result's `facets`.
    
</dd>
</dl>

<dl>
<dd>

**price_min:** `typing.Optional[float]` — Lowest price to return, in decimal major units.
    
</dd>
</dl>

<dl>
<dd>

**price_max:** `typing.Optional[float]` — Highest price to return, in decimal major units.
    
</dd>
</dl>

<dl>
<dd>

**rating_min:** `typing.Optional[float]` — Lowest average star rating to return, on the marketplace's own 0-5 scale.
    
</dd>
</dl>

<dl>
<dd>

**condition:** `typing.Optional[ImageSearchShopifyRequestCondition]` — Item condition: `new` or `used`. `refurbished` is refused by name rather than folded into `used` — the catalog sells new and secondhand, and those are different claims.
    
</dd>
</dl>

<dl>
<dd>

**in_stock:** `typing.Optional[ImageSearchShopifyRequestInStock]` — Only listings the marketplace reports as purchasable now.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.shopify.<a href="src/apinoa/shopify/client.py">catalog</a>(...) -> SearchResultResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `SearchResult` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/shopify/catalog
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.shopify.catalog(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The store: its host (comfrt.com) or any URL on it — a product, collection or home page link.
    
</dd>
</dl>

<dl>
<dd>

**collection:** `typing.Optional[str]` — Only this collection: its handle (best-sellers) or its URL. Omitted means the whole store — unless `id` is itself a collection page link, which lists that collection.
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — 1-based page number.
    
</dd>
</dl>

<dl>
<dd>

**page_size:** `typing.Optional[int]` — Products per page, 1–250 (default 50).
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The previous page's `cursor`. Pass it for the next page; it also carries the store's total forward.
    
</dd>
</dl>

<dl>
<dd>

**currency:** `typing.Optional[str]` — Presentment currency, ISO 4217.
    
</dd>
</dl>

<dl>
<dd>

**region:** `typing.Optional[str]` — Buyer country as ISO 3166-1 alpha-2; sets availability, shipping and price.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.shopify.<a href="src/apinoa/shopify/client.py">product</a>(...) -> ProductResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Product` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/shopify/product
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.shopify.product(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — A Shopify id rather than a global identifier: the composite `shop/handle`, e.g. us.giesswein.com/wool-sneaker-women. A search item's `id` is already in this form, and a full product URL is accepted too.
    
</dd>
</dl>

<dl>
<dd>

**currency:** `typing.Optional[str]` — Presentment currency, ISO 4217.
    
</dd>
</dl>

<dl>
<dd>

**region:** `typing.Optional[str]` — Buyer country as ISO 3166-1 alpha-2; sets availability, shipping and price.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.shopify.<a href="src/apinoa/shopify/client.py">reviews</a>(...) -> ReviewPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `ReviewPage` in `data`. Costs 1 unit, up to 7 units. Reference: https://apinoa.com/docs/api-reference/shopify/reviews
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.shopify.reviews(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The composite Shopify `shop/handle` — the same id `product` takes, not a global identifier. This is the one Shopify operation whose cost varies: a first page can cost more than 1, while a page fetched with `cursor` costs 1.
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — 1-based starting page. Not every shop supports jumping to a page number; `cursor` works on every shop, so prefer it for paging.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — Opaque cursor from the previous response; the only paging knob that works on every shop, and it wins if `page` is sent too. A page fetched with a cursor costs 1.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Sogou
<details><summary><code>client.sogou.<a href="src/apinoa/sogou/client.py">search</a>(...) -> ResultsPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `ResultsPage` in `data`. Costs 1 unit, up to 10 units. Reference: https://apinoa.com/docs/api-reference/sogou/search
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.sogou.search()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**q:** `typing.Optional[str]` — The query, search operators included.
    
</dd>
</dl>

<dl>
<dd>

**type:** `typing.Optional[SearchSogouRequestType]` — What to search: web results (default), news, images or videos.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[SearchSogouRequestCountry]` — The market, as an ISO 3166 country code.
    
</dd>
</dl>

<dl>
<dd>

**time_range:** `typing.Optional[SearchSogouRequestTimeRange]` — Only results from this past period.
    
</dd>
</dl>

<dl>
<dd>

**device:** `typing.Optional[SearchSogouRequestDevice]` — The page each tab is served as, and the only value it takes: mobile for web and news, desktop for images and videos.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Results wanted (default one page: 7-10 on web, 10 news, 48 images; at most 100). More than one page is charged per page.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The previous page's `cursor`. Pass it alone for the next page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sogou.<a href="src/apinoa/sogou/client.py">suggestions</a>(...) -> SuggestionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Suggestions` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/sogou/suggestions
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.sogou.suggestions(
    q="q",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**q:** `str` — The query, search operators included.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[SuggestionsSogouRequestCountry]` — The market, as an ISO 3166 country code.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Threads
<details><summary><code>client.threads.<a href="src/apinoa/threads/client.py">profile</a>(...) -> AccountResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Account` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/threads/profile
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.threads.profile()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**username:** `typing.Optional[str]` — Creator @handle (with or without @), or the profile URL.
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `typing.Optional[str]` — Numeric Threads user id.
    
</dd>
</dl>

<dl>
<dd>

**include:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — username only. Attach from the same page, at no extra cost: posts (the creator's latest threads, ext.posts).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.threads.<a href="src/apinoa/threads/client.py">post</a>(...) -> PostResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Post` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/threads/post
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.threads.post()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `typing.Optional[str]` — Post shortcode, or the post URL (…/@user/post/<code> or …/t/<code>).
    
</dd>
</dl>

<dl>
<dd>

**include:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Attach from the same page, at no extra cost: comments (the first replies, top order, ext.comments), related (the related threads Threads suggests beside it, ext.related).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.threads.<a href="src/apinoa/threads/client.py">posts</a>(...) -> PostPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `PostPage` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/threads/posts
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.threads.posts()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**username:** `typing.Optional[str]` — Creator @handle (with or without @), or the profile URL.
    
</dd>
</dl>

<dl>
<dd>

**type:** `typing.Optional[PostsThreadsRequestType]` — username: the creator's threads (default), reposts or replies.
    
</dd>
</dl>

<dl>
<dd>

**query:** `typing.Optional[str]` — Search posts by keyword (one page).
    
</dd>
</dl>

<dl>
<dd>

**hashtag:** `typing.Optional[str]` — Posts for a topic tag, with or without # (one page). Threads often answers a tag as a keyword match over post text and topic names; the page's `ext.matchedBy` says `tag` or `keyword`.
    
</dd>
</dl>

<dl>
<dd>

**sort:** `typing.Optional[PostsThreadsRequestSort]` — query only: top (default) or recent.
    
</dd>
</dl>

<dl>
<dd>

**include:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — username only. Attach from the same page, at no extra cost: profile (the creator's profile, ext.profile).
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — Opaque cursor from the previous page's `cursor`. Pass it alone for the next page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.threads.<a href="src/apinoa/threads/client.py">comments</a>(...) -> CommentPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `CommentPage` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/threads/comments
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.threads.comments()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**post:** `typing.Optional[str]` — The post's replies: shortcode or URL.
    
</dd>
</dl>

<dl>
<dd>

**sort:** `typing.Optional[CommentsThreadsRequestSort]` — top (default) or recent.
    
</dd>
</dl>

<dl>
<dd>

**include:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Top order only. Attach from the same page, at no extra cost: post (the post itself, in `post`), related (the related threads Threads suggests beside it, ext.related).
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — Opaque cursor from the previous page's `cursor`. Pass it alone for the next page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## TikTok
<details><summary><code>client.tiktok.<a href="src/apinoa/tiktok/client.py">profile</a>(...) -> AccountResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Account` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/tiktok/profile
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.tiktok.profile()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**username:** `typing.Optional[str]` — Creator @handle (with or without @), or the profile URL.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.tiktok.<a href="src/apinoa/tiktok/client.py">profiles</a>(...) -> AccountPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `AccountPage` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/tiktok/profiles
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.tiktok.profiles()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**username:** `typing.Optional[str]` — Creator @handle (with or without @), or the profile URL.
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `typing.Optional[str]` — Creator secUid. Pass it instead of a username to save the lookup (1 unit instead of 2).
    
</dd>
</dl>

<dl>
<dd>

**type:** `typing.Optional[ProfilesTiktokRequestType]` — Which list: followers or following.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Items per page, 1–30.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — Opaque cursor from the previous page's `cursor`. Pass it alone for the next page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.tiktok.<a href="src/apinoa/tiktok/client.py">post</a>(...) -> PostResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Post` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/tiktok/post
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.tiktok.post()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `typing.Optional[str]` — Numeric video id, or the video URL / share link (vm.tiktok.com/…).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.tiktok.<a href="src/apinoa/tiktok/client.py">posts</a>(...) -> PostPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `PostPage` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/tiktok/posts
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.tiktok.posts()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**username:** `typing.Optional[str]` — Creator @handle (with or without @), or the profile URL.
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `typing.Optional[str]` — Creator secUid. Pass it instead of a username to save the lookup (1 unit instead of 2).
    
</dd>
</dl>

<dl>
<dd>

**type:** `typing.Optional[PostsTiktokRequestType]` — username/userId: the creator's posts (default), reposts or likes.
    
</dd>
</dl>

<dl>
<dd>

**hashtag:** `typing.Optional[str]` — Videos under a hashtag: its name, or its numeric id (saves the lookup). A hashtag that is itself a number takes its # (#2024).
    
</dd>
</dl>

<dl>
<dd>

**sound:** `typing.Optional[str]` — Videos using a sound: sound id or URL (…/music/-<id>).
    
</dd>
</dl>

<dl>
<dd>

**playlist:** `typing.Optional[str]` — Videos in a playlist: id or URL (…/playlist/-<id>).
    
</dd>
</dl>

<dl>
<dd>

**category:** `typing.Optional[str]` — Default feed only: explore category id (default 120).
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Items per page, 1–30.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — Opaque cursor from the previous page's `cursor`. Pass it alone for the next page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.tiktok.<a href="src/apinoa/tiktok/client.py">comments</a>(...) -> CommentPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `CommentPage` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/tiktok/comments
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.tiktok.comments()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**post:** `typing.Optional[str]` — The video's comments: numeric video id or URL.
    
</dd>
</dl>

<dl>
<dd>

**comment:** `typing.Optional[str]` — With `post`: the comment whose replies to load (its id).
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Items per page, 1–50.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — Opaque cursor from the previous page's `cursor`. Pass it alone for the next page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.tiktok.<a href="src/apinoa/tiktok/client.py">group</a>(...) -> GroupResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Group` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/tiktok/group
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.tiktok.group()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**hashtag:** `typing.Optional[str]` — A hashtag: its name, or its numeric id. A hashtag that is itself a number takes its # (#2024).
    
</dd>
</dl>

<dl>
<dd>

**sound:** `typing.Optional[str]` — A sound: id or URL (…/music/-<id>).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.tiktok.<a href="src/apinoa/tiktok/client.py">groups</a>(...) -> GroupPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `GroupPage` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/tiktok/groups
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.tiktok.groups()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**username:** `typing.Optional[str]` — Creator @handle (with or without @), or the profile URL.
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `typing.Optional[str]` — Creator secUid. Pass it instead of a username to save the lookup (1 unit instead of 2).
    
</dd>
</dl>

<dl>
<dd>

**type:** `typing.Optional[GroupsTiktokRequestType]` — playlists (the only list TikTok has).
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Items per page, 1–30.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — Opaque cursor from the previous page's `cursor`. Pass it alone for the next page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.tiktok.<a href="src/apinoa/tiktok/client.py">media</a>(...) -> MediaFileResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `MediaFile` in `data`. Costs 2 units. Reference: https://apinoa.com/docs/api-reference/tiktok/media
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.tiktok.media()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**post:** `typing.Optional[str]` — The post whose file to download: numeric id or URL. A video gives its MP4, a photo post one picture.
    
</dd>
</dl>

<dl>
<dd>

**index:** `typing.Optional[int]` — Photo posts: which picture, 1-based (default 1).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## TiktokAds
<details><summary><code>client.tiktok_ads.<a href="src/apinoa/tiktok_ads/client.py">ads</a>(...) -> AdPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `AdPage` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/tiktok-ads/ads
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.tiktok_ads.ads()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**query:** `typing.Optional[str]` — Keywords to search the library's ads for.
    
</dd>
</dl>

<dl>
<dd>

**advertiser_name:** `typing.Optional[str]` — Every ad one advertiser ran: its name exactly as `advertisers` lists it.
    
</dd>
</dl>

<dl>
<dd>

**advertiser:** `typing.Optional[str]` — With `advertiserName`: the advertiser's id (`advertisers` and an ad's `advertiser.id` give it), which saves the name lookup. A comma list where the library lists several.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[AdsTiktokAdsRequestCountry]` — Where the ads were shown (required): one of AT, BE, BG, HR, CY, CZ, DK, EE, FI, FR, DE, GR, HU, IE, IT, LV, LT, LU, MT, NL, PL, PT, RO, SK, SI, ES, SE, IS, LI, NO, CH, GB, TR, BR — the EU, the EEA, Switzerland, the UK, Turkey and Brazil (not the US), which is what the library covers.
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `typing.Optional[str]` — First day shown, YYYY-MM-DD (default: 30 days before `endDate`).
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Last day shown, YYYY-MM-DD (default: today).
    
</dd>
</dl>

<dl>
<dd>

**sort:** `typing.Optional[AdsTiktokAdsRequestSort]` — Order: the day last shown (default), creation, or impressions.
    
</dd>
</dl>

<dl>
<dd>

**order:** `typing.Optional[AdsTiktokAdsRequestOrder]` — desc (default) or asc.
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[AdsTiktokAdsRequestStatus]` — all ads (default), or only those still running.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — Opaque cursor from the previous page's `cursor`. Pass it alone for the next page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.tiktok_ads.<a href="src/apinoa/tiktok_ads/client.py">ad</a>(...) -> AdResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Ad` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/tiktok-ads/ad
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.tiktok_ads.ad()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `typing.Optional[str]` — The ad's id in the library, or its library URL (…/ads/detail/?ad_id=<id>).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.tiktok_ads.<a href="src/apinoa/tiktok_ads/client.py">advertisers</a>(...) -> AdvertiserPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `AdvertiserPage` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/tiktok-ads/advertisers
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.tiktok_ads.advertisers()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**query:** `typing.Optional[str]` — An advertiser's name, or part of it: the advertisers the library's search box suggests, each with the `name` and `id` that `ads?advertiserName=&advertiser=` take.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## TikTok Shop
<details><summary><code>client.tiktokshop.<a href="src/apinoa/tiktokshop/client.py">search</a>(...) -> SearchResultResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `SearchResult` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/tiktokshop/search
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.tiktokshop.search(
    query="query",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**query:** `str` — Keywords to search for.
    
</dd>
</dl>

<dl>
<dd>

**region:** `typing.Optional[str]` — Buyer country as ISO 3166-1 alpha-2; sets availability, shipping and price.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.tiktokshop.<a href="src/apinoa/tiktokshop/client.py">browse</a>(...) -> SearchResultResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `SearchResult` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/tiktokshop/browse
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.tiktokshop.browse(
    category_id="categoryId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**category_id:** `str` — REQUIRED. The category to list, by the marketplace's own id.
    
</dd>
</dl>

<dl>
<dd>

**region:** `typing.Optional[str]` — Buyer country as ISO 3166-1 alpha-2; sets availability, shipping and price.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.tiktokshop.<a href="src/apinoa/tiktokshop/client.py">categories</a>(...) -> CategoryListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `CategoryList` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/tiktokshop/categories
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.tiktokshop.categories()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**category_id:** `typing.Optional[str]` — Omit for the root departments; give a category id to list its children.
    
</dd>
</dl>

<dl>
<dd>

**region:** `typing.Optional[str]` — Buyer country as ISO 3166-1 alpha-2; sets availability, shipping and price.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.tiktokshop.<a href="src/apinoa/tiktokshop/client.py">catalog</a>(...) -> SearchResultResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `SearchResult` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/tiktokshop/catalog
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.tiktokshop.catalog(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The store, by the marketplace's own id (on Shopify: its host or any URL on it).
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The previous page's `cursor`, for the next 30 products.
    
</dd>
</dl>

<dl>
<dd>

**region:** `typing.Optional[str]` — Buyer country as ISO 3166-1 alpha-2; sets availability, shipping and price.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.tiktokshop.<a href="src/apinoa/tiktokshop/client.py">product</a>(...) -> ProductResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Product` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/tiktokshop/product
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.tiktokshop.product(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The marketplace's own product id, as carried by a search item.
    
</dd>
</dl>

<dl>
<dd>

**region:** `typing.Optional[str]` — Buyer country as ISO 3166-1 alpha-2; sets availability, shipping and price.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.tiktokshop.<a href="src/apinoa/tiktokshop/client.py">reviews</a>(...) -> ReviewPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `ReviewPage` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/tiktokshop/reviews
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.tiktokshop.reviews(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The product whose reviews to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Tripadvisor
<details><summary><code>client.tripadvisor.<a href="src/apinoa/tripadvisor/client.py">places</a>(...) -> PlacesPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `PlacesPage` in `data`. Costs 1 unit, up to 4 units. Reference: https://apinoa.com/docs/api-reference/tripadvisor/places
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.tripadvisor.places()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**q:** `typing.Optional[str]` — The query, search operators included.
    
</dd>
</dl>

<dl>
<dd>

**category:** `typing.Optional[PlacesTripadvisorRequestCategory]` — What to list: everything (default), restaurants, hotels, attractions (things to do, tours included), tours, destinations or airlines.
    
</dd>
</dl>

<dl>
<dd>

**location:** `typing.Optional[str]` — Search as if from this point: `lat,lng`.
    
</dd>
</dl>

<dl>
<dd>

**near:** `typing.Optional[str]` — Search around this place name, or a `lat,lng` point.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[PlacesTripadvisorRequestCountry]` — The market, as an ISO 3166 country code.
    
</dd>
</dl>

<dl>
<dd>

**lang:** `typing.Optional[str]` — Interface language.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Results wanted (default 30, at most 120). More than one page is charged per page.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The previous page's `cursor`. Pass it alone for the next page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.tripadvisor.<a href="src/apinoa/tripadvisor/client.py">place</a>(...) -> SerpPlaceResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `SerpPlace` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/tripadvisor/place
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.tripadvisor.place()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `typing.Optional[str]` — The place's id, as `places` returns it (a Tripadvisor link is taken too).
    
</dd>
</dl>

<dl>
<dd>

**url:** `typing.Optional[str]` — A Tripadvisor place link.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[PlaceTripadvisorRequestCountry]` — The market, as an ISO 3166 country code.
    
</dd>
</dl>

<dl>
<dd>

**lang:** `typing.Optional[str]` — Interface language.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.tripadvisor.<a href="src/apinoa/tripadvisor/client.py">reviews</a>(...) -> PlaceReviewsPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `PlaceReviewsPage` in `data`. Costs 1 unit, up to 5 units. Reference: https://apinoa.com/docs/api-reference/tripadvisor/reviews
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.tripadvisor.reviews()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**place:** `typing.Optional[str]` — The place's id, as `places` returns it (a Tripadvisor link is taken too).
    
</dd>
</dl>

<dl>
<dd>

**sort:** `typing.Optional[ReviewsTripadvisorRequestSort]` — Review order: Tripadvisor's own (default), newest first, or the most detailed first.
    
</dd>
</dl>

<dl>
<dd>

**rating:** `typing.Optional[str]` — Only reviews with these stars, e.g. `5` or `1,2`.
    
</dd>
</dl>

<dl>
<dd>

**visit_type:** `typing.Optional[str]` — Only reviews by these travellers: families, couples, solo, business, friends (comma-separated).
    
</dd>
</dl>

<dl>
<dd>

**months:** `typing.Optional[str]` — Only reviews of visits in these months, e.g. `6,7,8` or `june`.
    
</dd>
</dl>

<dl>
<dd>

**q:** `typing.Optional[str]` — Only reviews that mention this text.
    
</dd>
</dl>

<dl>
<dd>

**language:** `typing.Optional[str]` — Only reviews in this language — Tripadvisor counts its machine translations into it (each review says when it is one). All languages by default.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Results wanted (default 20, at most 100). More than one page is charged per page.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The previous page's `cursor`. Pass it alone for the next page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Unlocker
<details><summary><code>client.unlocker.<a href="src/apinoa/unlocker/client.py">request</a>(...) -> UnlockResultResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `UnlockResult` in `data`. Costs 1 unit, up to 10 units. POST only, with a JSON body. Reference: https://apinoa.com/docs/api-reference/unlocker/request
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.unlocker.request(
    url="url",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**url:** `str` — The address to request (http or https).
    
</dd>
</dl>

<dl>
<dd>

**method:** `typing.Optional[RequestUnlockerRequestMethod]` 
    
</dd>
</dl>

<dl>
<dd>

**headers:** `typing.Optional[typing.Dict[str, str]]` — Headers to send, as given. A real browser's own headers replace User-Agent, sec-ch-ua*, Accept-Encoding, Host, Connection and Content-Length.
    
</dd>
</dl>

<dl>
<dd>

**body:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**body_encoding:** `typing.Optional[RequestUnlockerRequestBodyEncoding]` 
    
</dd>
</dl>

<dl>
<dd>

**profile:** `typing.Optional[RequestUnlockerRequestProfile]` — Which kind of browser to present: desktop or mobile. Absent: either.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[RequestUnlockerRequestCountry]` 
    
</dd>
</dl>

<dl>
<dd>

**follow_redirects:** `typing.Optional[bool]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Walmart
<details><summary><code>client.walmart.<a href="src/apinoa/walmart/client.py">search</a>(...) -> SearchResultResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `SearchResult` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/walmart/search
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.walmart.search(
    query="query",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**query:** `str` — Keywords to search for. Required: image search is not available on Walmart, so a keyword query is the only way to search.
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — 1-based results page. There is no `pageSize` — the results page is server-fixed at about 50 organic items — and no `cursor`, since paging here is by number.
    
</dd>
</dl>

<dl>
<dd>

**region:** `typing.Optional[str]` — Buyer country as ISO 3166-1 alpha-2; sets availability, shipping and price.
    
</dd>
</dl>

<dl>
<dd>

**category_id:** `typing.Optional[str]` — Narrow to one category, by the marketplace's own id. Opaque and per-marketplace; take it from Product.category[].id or from a result's `facets`.
    
</dd>
</dl>

<dl>
<dd>

**price_min:** `typing.Optional[float]` — Lowest price to return, in decimal major units.
    
</dd>
</dl>

<dl>
<dd>

**price_max:** `typing.Optional[float]` — Highest price to return, in decimal major units.
    
</dd>
</dl>

<dl>
<dd>

**brands:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Brand names as the marketplace spells them, e.g. brands=Nike,Adidas.
    
</dd>
</dl>

<dl>
<dd>

**rating_min:** `typing.Optional[float]` — Lowest average star rating to return, on the marketplace's own 0-5 scale.
    
</dd>
</dl>

<dl>
<dd>

**facets:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Narrowings taken from a result's `facets`, e.g. facets=Color:Black. The escape hatch for filters the typed vocabulary has no word for; prefer a typed parameter where one exists.
    
</dd>
</dl>

<dl>
<dd>

**sort:** `typing.Optional[SearchWalmartRequestSort]` — Result ordering: `best_match`, `price_asc`, `price_desc`, `newly_listed`, `best_seller` or `avg_review` (highest rated). Defaults to `best_match`, Walmart's own relevance ordering.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.walmart.<a href="src/apinoa/walmart/client.py">browse</a>(...) -> SearchResultResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `SearchResult` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/walmart/browse
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.walmart.browse(
    category_id="categoryId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**category_id:** `str` — REQUIRED. The underscore-joined chain from a Walmart category URL, e.g. 3944_133251_1095191_1230614_1230478. A bare department or leaf id is refused with CATEGORY_NOT_BROWSABLE — use `categories` to walk down to a chain.
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — 1-based results page. There is no `pageSize` — the results page is server-fixed at about 50 organic items — and no `cursor`, since paging here is by number.
    
</dd>
</dl>

<dl>
<dd>

**region:** `typing.Optional[str]` — Buyer country as ISO 3166-1 alpha-2; sets availability, shipping and price.
    
</dd>
</dl>

<dl>
<dd>

**price_min:** `typing.Optional[float]` — Lowest price to return, in decimal major units.
    
</dd>
</dl>

<dl>
<dd>

**price_max:** `typing.Optional[float]` — Highest price to return, in decimal major units.
    
</dd>
</dl>

<dl>
<dd>

**brands:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Brand names as the marketplace spells them, e.g. brands=Nike,Adidas.
    
</dd>
</dl>

<dl>
<dd>

**rating_min:** `typing.Optional[float]` — Lowest average star rating to return, on the marketplace's own 0-5 scale.
    
</dd>
</dl>

<dl>
<dd>

**facets:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Narrowings taken from a result's `facets`, e.g. facets=Color:Black. The escape hatch for filters the typed vocabulary has no word for; prefer a typed parameter where one exists.
    
</dd>
</dl>

<dl>
<dd>

**sort:** `typing.Optional[BrowseWalmartRequestSort]` — Result ordering: `best_match`, `price_asc`, `price_desc`, `newly_listed`, `best_seller` or `avg_review` (highest rated). Defaults to `best_match`, Walmart's own relevance ordering.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.walmart.<a href="src/apinoa/walmart/client.py">categories</a>(...) -> CategoryListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `CategoryList` in `data`. Costs 1 unit, up to 2 units. Reference: https://apinoa.com/docs/api-reference/walmart/categories
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.walmart.categories()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**category_id:** `typing.Optional[str]` — Omit for the 42 departments; give a bare department id (`4171`) or an underscore chain to list that category's children. Unlike `browse`, a bare id is accepted here — descending from one is how a client reaches the chains `browse` takes.
    
</dd>
</dl>

<dl>
<dd>

**region:** `typing.Optional[str]` — Buyer country as ISO 3166-1 alpha-2; sets availability, shipping and price.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.walmart.<a href="src/apinoa/walmart/client.py">product</a>(...) -> ProductResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Product` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/walmart/product
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.walmart.product()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `typing.Optional[str]` — Walmart's `usItemId`, all digits, as carried by a search item — chain straight in. Pass this or `url`.
    
</dd>
</dl>

<dl>
<dd>

**url:** `typing.Optional[str]` — A Walmart product page link instead of `id`, e.g. https://www.walmart.com/ip/<name>/5402638498. A `selectedSellerId` in the link sets `seller`.
    
</dd>
</dl>

<dl>
<dd>

**seller:** `typing.Optional[str]` — Walmart's numeric seller id (`seller.ext.catalogSellerId`, or `selectedSellerId` in a Walmart link; `0` is Walmart.com): the product's offer from that seller. A seller that does not sell the item gets Walmart's default offer, so compare the returned `seller.ext.catalogSellerId`.
    
</dd>
</dl>

<dl>
<dd>

**region:** `typing.Optional[str]` — Buyer country as ISO 3166-1 alpha-2; sets availability, shipping and price.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.walmart.<a href="src/apinoa/walmart/client.py">reviews</a>(...) -> ReviewPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `ReviewPage` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/walmart/reviews
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.walmart.reviews(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — Walmart's `usItemId`, all digits, as carried by a search item.
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — 1-based review page; Walmart returns 10 reviews per page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## X
<details><summary><code>client.x.<a href="src/apinoa/x/client.py">profile</a>(...) -> AccountResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Account` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/x/profile
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.x.profile()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**username:** `typing.Optional[str]` — @handle (with or without @), or the profile URL.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.x.<a href="src/apinoa/x/client.py">post</a>(...) -> PostResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Post` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/x/post
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.x.post()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `typing.Optional[str]` — Numeric post id, or the post URL (x.com/<handle>/status/<id>).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.x.<a href="src/apinoa/x/client.py">posts</a>(...) -> PostPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `PostPage` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/x/posts
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.x.posts()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**username:** `typing.Optional[str]` — @handle (with or without @), or the profile URL.
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `typing.Optional[str]` — Numeric user id. Pass it instead of a username to save the lookup.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Items per page, 1–100 — a hint only: X decides the page size (about 20, or ~100 for the most-liked list).
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — Opaque cursor from the previous page's `cursor`. Pass it alone for the next page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.x.<a href="src/apinoa/x/client.py">group</a>(...) -> GroupResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Group` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/x/group
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.x.group()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**community:** `typing.Optional[str]` — Numeric community id, or the community URL (x.com/i/communities/<id>).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Xiaohongshu
<details><summary><code>client.xiaohongshu.<a href="src/apinoa/xiaohongshu/client.py">profile</a>(...) -> AccountResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Account` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/xiaohongshu/profile
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.xiaohongshu.profile()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**username:** `typing.Optional[str]` — The account's user id (24 hex characters, from its profile link), or the profile link.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.xiaohongshu.<a href="src/apinoa/xiaohongshu/client.py">post</a>(...) -> PostResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Post` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/xiaohongshu/post
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.xiaohongshu.post()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `typing.Optional[str]` — The note's id (24 hex characters), or its link.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.xiaohongshu.<a href="src/apinoa/xiaohongshu/client.py">posts</a>(...) -> PostPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `PostPage` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/xiaohongshu/posts
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.xiaohongshu.posts()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**username:** `typing.Optional[str]` — Not served: the profile page lists a creator's posts without their ids. Ask `profile`, whose `ext.posts` gives each one's title, date, likes and cover.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Yahoo
<details><summary><code>client.yahoo.<a href="src/apinoa/yahoo/client.py">search</a>(...) -> ResultsPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `ResultsPage` in `data`. Costs 1 unit, up to 9 units. Reference: https://apinoa.com/docs/api-reference/yahoo/search
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.yahoo.search()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**q:** `typing.Optional[str]` — The query, search operators included.
    
</dd>
</dl>

<dl>
<dd>

**type:** `typing.Optional[SearchYahooRequestType]` — What to search: web results (default), news, images or videos.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[SearchYahooRequestCountry]` — The market, as an ISO 3166 country code.
    
</dd>
</dl>

<dl>
<dd>

**device:** `typing.Optional[SearchYahooRequestDevice]` — Which page to read: the desktop (default) or the mobile one.
    
</dd>
</dl>

<dl>
<dd>

**time_range:** `typing.Optional[SearchYahooRequestTimeRange]` — Only results from this past period.
    
</dd>
</dl>

<dl>
<dd>

**safe:** `typing.Optional[SearchYahooRequestSafe]` — Safe search.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Results wanted (default 7, at most 60). More than one page is charged per page.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The previous page's `cursor`. Pass it alone for the next page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.yahoo.<a href="src/apinoa/yahoo/client.py">suggestions</a>(...) -> SuggestionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Suggestions` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/yahoo/suggestions
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.yahoo.suggestions(
    q="q",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**q:** `str` — The query, search operators included.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[SuggestionsYahooRequestCountry]` — The market, as an ISO 3166 country code.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## YahooJapan
<details><summary><code>client.yahoo_japan.<a href="src/apinoa/yahoo_japan/client.py">search</a>(...) -> ResultsPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `ResultsPage` in `data`. Costs 1 unit, up to 10 units. Reference: https://apinoa.com/docs/api-reference/yahoo-japan/search
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.yahoo_japan.search()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**q:** `typing.Optional[str]` — The query, search operators included.
    
</dd>
</dl>

<dl>
<dd>

**type:** `typing.Optional[SearchYahooJapanRequestType]` — What to search: web results (default), news, images or videos.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[SearchYahooJapanRequestCountry]` — The market, as an ISO 3166 country code.
    
</dd>
</dl>

<dl>
<dd>

**device:** `typing.Optional[SearchYahooJapanRequestDevice]` — Which page to read: the desktop (default) or the mobile one.
    
</dd>
</dl>

<dl>
<dd>

**time_range:** `typing.Optional[SearchYahooJapanRequestTimeRange]` — Only results from this past period.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Results wanted (default 10, at most 100). More than one page is charged per page.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The previous page's `cursor`. Pass it alone for the next page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.yahoo_japan.<a href="src/apinoa/yahoo_japan/client.py">suggestions</a>(...) -> SuggestionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Suggestions` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/yahoo-japan/suggestions
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.yahoo_japan.suggestions(
    q="q",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**q:** `str` — The query, search operators included.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[SuggestionsYahooJapanRequestCountry]` — The market, as an ISO 3166 country code.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Yandex
<details><summary><code>client.yandex.<a href="src/apinoa/yandex/client.py">search</a>(...) -> ResultsPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `ResultsPage` in `data`. Costs 1 unit, up to 5 units. Reference: https://apinoa.com/docs/api-reference/yandex/search
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.yandex.search()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**q:** `typing.Optional[str]` — The query, search operators included.
    
</dd>
</dl>

<dl>
<dd>

**image:** `typing.Optional[str]` — An image URL: a reverse-image search instead of `q` (`type=image`).
    
</dd>
</dl>

<dl>
<dd>

**type:** `typing.Optional[SearchYandexRequestType]` — What to search: news, images, videos, or `image` for a reverse-image search. Yandex's web results are not offered.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[SearchYandexRequestCountry]` — The market, as an ISO 3166 country code.
    
</dd>
</dl>

<dl>
<dd>

**lang:** `typing.Optional[SearchYandexRequestLang]` — Interface language: en (yandex.com, the default) or ru (yandex.ru).
    
</dd>
</dl>

<dl>
<dd>

**device:** `typing.Optional[SearchYandexRequestDevice]` — Which page to read: the desktop (default) or the mobile one.
    
</dd>
</dl>

<dl>
<dd>

**time_range:** `typing.Optional[SearchYandexRequestTimeRange]` — Only results from this past period.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Results wanted (default 20, at most 100). More than one page is charged per page.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The previous page's `cursor`. Pass it alone for the next page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.yandex.<a href="src/apinoa/yandex/client.py">suggestions</a>(...) -> SuggestionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Suggestions` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/yandex/suggestions
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.yandex.suggestions(
    q="q",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**q:** `str` — The query, search operators included.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[SuggestionsYandexRequestCountry]` — The market, as an ISO 3166 country code.
    
</dd>
</dl>

<dl>
<dd>

**lang:** `typing.Optional[SuggestionsYandexRequestLang]` — Interface language: en (yandex.com, the default) or ru (yandex.ru).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.yandex.<a href="src/apinoa/yandex/client.py">places</a>(...) -> PlacesPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `PlacesPage` in `data`. Costs 1 unit, up to 4 units. Reference: https://apinoa.com/docs/api-reference/yandex/places
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.yandex.places()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**q:** `typing.Optional[str]` — The query, search operators included.
    
</dd>
</dl>

<dl>
<dd>

**type:** `typing.Optional[PlacesYandexRequestType]` — The map's list of places (the only one Yandex has).
    
</dd>
</dl>

<dl>
<dd>

**location:** `typing.Optional[str]` — Search as if from this point: `lat,lng`.
    
</dd>
</dl>

<dl>
<dd>

**near:** `typing.Optional[str]` — Search around this place name, or a `lat,lng` point.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Results wanted (default 20, at most 100). More than one page is charged per page.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The previous page's `cursor`. Pass it alone for the next page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.yandex.<a href="src/apinoa/yandex/client.py">place</a>(...) -> SerpPlaceResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `SerpPlace` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/yandex/place
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.yandex.place()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `typing.Optional[str]` — The place's id, as `places` returns it.
    
</dd>
</dl>

<dl>
<dd>

**url:** `typing.Optional[str]` — A Yandex Maps organisation link.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.yandex.<a href="src/apinoa/yandex/client.py">reviews</a>(...) -> PlaceReviewsPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `PlaceReviewsPage` in `data`. Costs 1 unit, up to 4 units. Reference: https://apinoa.com/docs/api-reference/yandex/reviews
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.yandex.reviews()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**place:** `typing.Optional[str]` — The place's id, as `places` returns it.
    
</dd>
</dl>

<dl>
<dd>

**sort:** `typing.Optional[ReviewsYandexRequestSort]` — Review order.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Results wanted (default 50, at most 200). More than one page is charged per page.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The previous page's `cursor`. Pass it alone for the next page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## YouTube
<details><summary><code>client.youtube.<a href="src/apinoa/youtube/client.py">profile</a>(...) -> AccountResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Account` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/youtube/profile
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.youtube.profile()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**username:** `typing.Optional[str]` — Channel @handle (with or without @), or the channel URL (/@handle, /channel/UC…, /c/…, /user/…).
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `typing.Optional[str]` — Channel id (UC…).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.youtube.<a href="src/apinoa/youtube/client.py">profiles</a>(...) -> AccountPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `AccountPage` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/youtube/profiles
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.youtube.profiles()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**query:** `typing.Optional[str]` — Search channels by keyword.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[str]` — The country YouTube ranks the search for (ISO alpha-2, default US; it biases the ranking, it does not restrict it).
    
</dd>
</dl>

<dl>
<dd>

**exact_spelling:** `typing.Optional[bool]` — Search the query exactly as typed: no "Showing results for" spelling correction (when YouTube does correct, page 1's ext.correctedQuery names what it searched).
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — Opaque cursor from the previous page's `cursor`. Pass it alone for the next page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.youtube.<a href="src/apinoa/youtube/client.py">post</a>(...) -> PostResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `Post` in `data`. Costs 1 unit, up to 2 units. Reference: https://apinoa.com/docs/api-reference/youtube/post
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.youtube.post()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `typing.Optional[str]` — Video id (11 chars), or the video URL (watch?v=…, youtu.be/…, /shorts/…).
    
</dd>
</dl>

<dl>
<dd>

**include:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Extra reads to attach under `ext`: transcript (the video's captions as timed segments, with every caption track it ships; +1 unit) · related (the videos YouTube recommends beside it, ext.related; no extra cost).
    
</dd>
</dl>

<dl>
<dd>

**lang:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — include=transcript only: preferred caption languages, in order (comma-separated): en, ko, pt-BR … `en` also matches en-US. Default: the video's own caption language.
    
</dd>
</dl>

<dl>
<dd>

**generated:** `typing.Optional[bool]` — include=transcript only: true for the auto-generated (speech recognition) track, false for a track the creator supplied. Default: the creator's first.
    
</dd>
</dl>

<dl>
<dd>

**track_name:** `typing.Optional[str]` — include=transcript only: read the caption track of this name, when several share a language (a track's `ext.trackName` or `ext.name` in `ext.transcript.tracks`, case-insensitive).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.youtube.<a href="src/apinoa/youtube/client.py">posts</a>(...) -> PostPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `PostPage` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/youtube/posts
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.youtube.posts()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**username:** `typing.Optional[str]` — Channel @handle (with or without @), or the channel URL (/@handle, /channel/UC…, /c/…, /user/…).
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `typing.Optional[str]` — Channel id (UC…).
    
</dd>
</dl>

<dl>
<dd>

**query:** `typing.Optional[str]` — Search videos by keyword.
    
</dd>
</dl>

<dl>
<dd>

**hashtag:** `typing.Optional[str]` — Videos under a hashtag, with or without #.
    
</dd>
</dl>

<dl>
<dd>

**related_to:** `typing.Optional[str]` — A video id or URL; returns the videos YouTube recommends beside it.
    
</dd>
</dl>

<dl>
<dd>

**type:** `typing.Optional[PostsYoutubeRequestType]` — username/userId: which channel tab — videos (default), shorts, live or community · query: only videos, only shorts or only movies (omitted: YouTube's mixed results page, Shorts shelves included) · hashtag: shorts (the hashtag's Shorts tab; omitted: all its videos).
    
</dd>
</dl>

<dl>
<dd>

**sort:** `typing.Optional[PostsYoutubeRequestSort]` — query: relevance (default) or top (YouTube's Popularity order, which leans on views; not a strict view-count sort) · username/userId (videos, shorts or live): recent (default, newest first), top (the channel's Popular order) or oldest.
    
</dd>
</dl>

<dl>
<dd>

**period:** `typing.Optional[PostsYoutubeRequestPeriod]` — query only: uploaded within the last hour, today, this week, this month or this year (YouTube's upload-date filter; it has no other windows).
    
</dd>
</dl>

<dl>
<dd>

**duration:** `typing.Optional[PostsYoutubeRequestDuration]` — query only: short (under 3 minutes), medium (3–20 minutes) or long (over 20 minutes).
    
</dd>
</dl>

<dl>
<dd>

**features:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — query only: results that have every one of these (comma-separated) — live, hd, 4k, subtitles (subtitles/CC), creative_commons, 360, vr180, 3d, hdr, location, purchased.
    
</dd>
</dl>

<dl>
<dd>

**exact_spelling:** `typing.Optional[bool]` — Search the query exactly as typed: no "Showing results for" spelling correction (when YouTube does correct, page 1's ext.correctedQuery names what it searched).
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[str]` — query, hashtag, relatedTo: the country YouTube ranks the results for (ISO alpha-2, default US; it biases the ranking, it does not restrict it) · default feed: the country whose trending feed to read (default US).
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — Opaque cursor from the previous page's `cursor`. Pass it alone for the next page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.youtube.<a href="src/apinoa/youtube/client.py">comments</a>(...) -> CommentPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `CommentPage` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/youtube/comments
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.youtube.comments()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**post:** `typing.Optional[str]` — The video's comments: video id or URL.
    
</dd>
</dl>

<dl>
<dd>

**comment:** `typing.Optional[str]` — A comment's replies: the comment's `moreReplies.cursor`.
    
</dd>
</dl>

<dl>
<dd>

**sort:** `typing.Optional[CommentsYoutubeRequestSort]` — post: top (default — YouTube's most-liked first, with each comment's likes) or recent (newest first). First page only; the cursor keeps its order.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — Opaque cursor from the previous page's `cursor`. Pass it alone for the next page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.youtube.<a href="src/apinoa/youtube/client.py">groups</a>(...) -> GroupPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns `GroupPage` in `data`. Costs 1 unit. Reference: https://apinoa.com/docs/api-reference/youtube/groups
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.youtube.groups()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**username:** `typing.Optional[str]` — Channel @handle (with or without @), or the channel URL (/@handle, /channel/UC…, /c/…, /user/…).
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `typing.Optional[str]` — Channel id (UC…).
    
</dd>
</dl>

<dl>
<dd>

**query:** `typing.Optional[str]` — Search playlists by keyword (playlists, Mixes and podcasts).
    
</dd>
</dl>

<dl>
<dd>

**type:** `typing.Optional[GroupsYoutubeRequestType]` — playlists (a channel's playlists, or the playlists a search finds).
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[str]` — query only: the country YouTube ranks the search for (ISO alpha-2, default US; it biases, it does not restrict).
    
</dd>
</dl>

<dl>
<dd>

**exact_spelling:** `typing.Optional[bool]` — query only: search the query exactly as typed (no "Showing results for" correction).
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — Opaque cursor from the previous page's `cursor`. Pass it alone for the next page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Marketplaces
<details><summary><code>client.marketplaces.<a href="src/apinoa/marketplaces/client.py">list</a>() -> CatalogResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Public: works without a key. Reference: https://apinoa.com/docs/api-reference/marketplaces
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.marketplaces.list()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Image translate
<details><summary><code>client.image_translate.<a href="src/apinoa/image_translate/client.py">translate</a>(...) -> typing.Iterator[bytes]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Replaces the text inside a product image with a translation, keeping weight, colours, layout and badge backdrops. Returns the translated JPEG, or with render=false the cleaned image and every text region as JSON. Most calls take 1.5–3 s; allow up to 300 s. Reference: https://apinoa.com/docs/api-reference/image-translate/translate
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
client.image_translate.translate(...)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**source_language:** `TranslateImageTranslateRequestSourceLanguage` — The text's language: ch, zh, zh-CN, zh-TW, chinese_cht, ja, japan, en, or auto.
    
</dd>
</dl>

<dl>
<dd>

**target_language:** `str` — The language to translate into (ISO 639-style code, e.g. ko, en, ja, zh-CN).
    
</dd>
</dl>

<dl>
<dd>

**request:** `typing.Union[bytes, typing.Iterator[bytes], typing.AsyncIterator[bytes]]` — The image as raw bytes (not JSON, not base64). JPEG, PNG or WebP, up to 20 MB and 8192 × 8192 px.
    
</dd>
</dl>

<dl>
<dd>

**font:** `typing.Optional[str]` — A value from allFonts in supported-fonts, or user/<id> for an uploaded font. Default Pretendard.
    
</dd>
</dl>

<dl>
<dd>

**font_weight:** `typing.Optional[TranslateImageTranslateRequestFontWeight]` — auto matches each region's original weight. Default ExtraBold.
    
</dd>
</dl>

<dl>
<dd>

**render:** `typing.Optional[bool]` — true (default) returns the finished image; false returns the regions as JSON.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.image_translate.<a href="src/apinoa/image_translate/client.py">ocr</a>(...) -> OcrResultResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The OCR API's old address: the same call as POST /v1/ocr, at the same price. Use POST /v1/ocr. Reference: https://apinoa.com/docs/api-reference/ocr
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
client.image_translate.ocr(...)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**source_language:** `OcrImageTranslateRequestSourceLanguage` — The text's language: ch, zh, zh-CN, zh-TW, chinese_cht, ja, japan, en, or auto.
    
</dd>
</dl>

<dl>
<dd>

**request:** `typing.Union[bytes, typing.Iterator[bytes], typing.AsyncIterator[bytes]]` — The image as raw bytes (not JSON, not base64). JPEG, PNG or WebP, up to 20 MB and 8192 × 8192 px.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.image_translate.<a href="src/apinoa/image_translate/client.py">supported_fonts</a>() -> SupportedFontsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Reference: https://apinoa.com/docs/api-reference/image-translate/supported-fonts
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.image_translate.supported_fonts()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## OCR
<details><summary><code>client.ocr.<a href="src/apinoa/ocr/client.py">read</a>(...) -> OcrResultResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns every text region in the image with its polygon, bounding box, text and confidence. Reads Chinese (Simplified and Traditional), Japanese, English and other Latin-script languages. One credit per image; an image whose long side is 2.5 times its short side or more is read in sections of twice its short side, one credit each. Reference: https://apinoa.com/docs/api-reference/ocr
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
client.ocr.read(...)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `typing.Union[bytes, typing.Iterator[bytes], typing.AsyncIterator[bytes]]` — The image as raw bytes (not JSON, not base64). JPEG, PNG or WebP, up to 20 MB and 8192 × 8192 px.
    
</dd>
</dl>

<dl>
<dd>

**language:** `typing.Optional[ReadOcrRequestLanguage]` — auto (default) returns all the text. Any other value returns only the regions with text in that language's script, and leaves out regions that are only numbers or symbols.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Feedback
<details><summary><code>client.feedback.<a href="src/apinoa/feedback/client.py">send</a>(...) -> FeedbackReceiptResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Tell us something is wrong or missing, or ask for something new. Free, and works without an API key; send your key and the report is linked to your account, so we can look at the call you name in requestId. For a problem, include platform, operation, the params you sent and the requestId of the response; for wrong or missing data, also what you received and what you expected (or a url that shows it). For a feature request, describe what you need in message. Give contact to get our reply by email; the reply and status are also at GET /v1/feedback/{id}. Sending the same message again within a day returns the first report (200) rather than a new one (201). Reference: https://apinoa.com/docs/api-reference/feedback
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.feedback.send(
    type="feature_request",
    message="message",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**type:** `FeedbackInputType` — feature_request: an API or option we do not have. error: a call failed or behaved wrongly. wrong_data: a field holds the wrong value. missing_data: something on the page is not in the response. other: anything else.
    
</dd>
</dl>

<dl>
<dd>

**message:** `str` — What happened, or what you need, in your own words.
    
</dd>
</dl>

<dl>
<dd>

**platform:** `typing.Optional[str]` — The platform it is about, as in the path: amazon, tiktok, google…
    
</dd>
</dl>

<dl>
<dd>

**operation:** `typing.Optional[str]` — The operation it is about, as in the path: search, product, posts…
    
</dd>
</dl>

<dl>
<dd>

**params:** `typing.Optional[typing.Dict[str, typing.Any]]` — The parameters you called it with. At most 8 KB.
    
</dd>
</dl>

<dl>
<dd>

**request_id:** `typing.Optional[str]` — The requestId of the response you are reporting. Sent with your key, it lets us look at that call.
    
</dd>
</dl>

<dl>
<dd>

**url:** `typing.Optional[str]` — A page showing the right data, or the item the report is about.
    
</dd>
</dl>

<dl>
<dd>

**received:** `typing.Optional[typing.Any]` — What you received: the part of the response that is wrong, as text or as the JSON value itself. At most 16 KB.
    
</dd>
</dl>

<dl>
<dd>

**expected:** `typing.Optional[typing.Any]` — What you expected instead, as text or as a JSON value. At most 4,000 characters.
    
</dd>
</dl>

<dl>
<dd>

**contact:** `typing.Optional[str]` — Where to email our reply. Without it, a report sent with a key is answered at the account's email.
    
</dd>
</dl>

<dl>
<dd>

**source:** `typing.Optional[str]` — What sent it, such as your agent's or app's name.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.feedback.<a href="src/apinoa/feedback/client.py">get</a>(...) -> FeedbackStatusResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The status of a report and our reply, for anyone holding its id. Nothing you sent is returned. Free. Reference: https://apinoa.com/docs/api-reference/feedback
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from apinoa import Apinoa
from apinoa.environment import ApinoaEnvironment

client = Apinoa(
    api_key="<value>",
    environment=ApinoaEnvironment.DEFAULT,
)

client.feedback.get(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The id POST /v1/feedback returned.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

