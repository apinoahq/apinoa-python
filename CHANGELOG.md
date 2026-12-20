# Changelog

## 0.1.37

Follows the API as of 2026-12-20:

- `image_translate.ocr()` is gone: use `ocr.read(request=image, language=...)`, the same read at the same price. `language` is what `source_language` was: `auto`, `zh-CN`, `zh-TW`, `ja` or `en`. Earlier versions of this package keep working.

## 0.1.36

Follows the API as of 2026-12-16:

- Google Shopping `search` and `product` take five more regions: `BR`, `DE`, `FR`, `JP` and `ES`.

## 0.1.35

Follows the API as of 2026-12-16:

- `reader.page` takes `format`, for callers used to a `format` parameter: `markdown` is always returned, and any other value works like `include` with it.
- Google `search`, `suggestions` and `places` and Bing `search` and `suggestions` take five more countries: `BR`, `ES`, `MX`, `IN` and `NL`.

## 0.1.34

Follows the API as of 2026-12-12:

- New operations: `GET /v1/google/goto`.
- New type `ResolvedLink`.
- New type `ResolvedLinkResponse`.

## 0.1.33

Follows the API as of 2026-11-26:

- New operations: `GET /v1/xiaohongshu/profile`, `GET /v1/xiaohongshu/post`, `GET /v1/xiaohongshu/posts`.

## 0.1.32

Follows the API as of 2026-11-26.

## 0.1.31

Follows the API as of 2026-11-26:

- New operations: `GET /v1/google/reviews`.

## 0.1.30

Follows the API as of 2026-11-26:

- New operations: `GET /v1/google-ads/advertisers`, `GET /v1/google-ads/advertiser`, `GET /v1/google-ads/ads`, `GET /v1/google-ads/ad`, `GET /v1/linkedin-ads/ads`, `GET /v1/linkedin-ads/ad`, `GET /v1/meta-ads/ads`, `GET /v1/meta-ads/advertisers`, `GET /v1/tiktok-ads/ads`, `GET /v1/tiktok-ads/ad`, `GET /v1/tiktok-ads/advertisers`.
- Operations removed: `GET /v1/facebook/profiles`, `GET /v1/facebook/ads`.
- New type `Ad`.
- New type `AdAdvertiserRef`.
- New type `AdCard`.
- New type `AdCountry`.
- New type `AdImage`.
- New type `AdLibrary`.
- New type `AdPage`.
- New type `AdPageResponse`.
- New type `AdRange`.
- New type `AdResponse`.
- New type `AdVideo`.
- New type `Advertiser`.
- New type `AdvertiserPage`.
- New type `AdvertiserPageResponse`.
- New type `AdvertiserResponse`.
- Type `FacebookAd` removed.
- Type `FacebookAdCard` removed.
- Type `FacebookAdDisclaimer` removed.
- Type `FacebookAdImage` removed.
- Type `FacebookAdPage` removed.
- Type `FacebookAdVideo` removed.
- Type `FacebookAdsPage` removed.
- Type `FacebookAdsPageResponse` removed.
- Type `FacebookRange` removed.
- `ReaderPage`: new `text`, `links`, `images`.

## 0.1.29

Follows the API as of 2026-11-21:

- Reddit reads more: `comments` takes `community` (a community's newest comments across its posts; several joined by `+`, or `all`) and `query` (comment search, optionally within one `community`); `posts` takes `domain` (posts linking to a site), `relatedTo` (Reddit's related posts, or with `type: "crossposts"` the post's crossposts), `type: "media"` with `query`, `sort: "best"` (the front page) and several communities joined by `+`; `groups` takes `type` (`popular`, `new`, `default`, or `moderated` with `username`); `profiles` takes `type` (`popular`, `new`); `group`'s `include` adds `widgets` and `wiki`.

## 0.1.28

Follows the API as of 2026-11-21:

- Operations removed: `GET /v1/brave/search`, `GET /v1/brave/suggestions`.

## 0.1.27

Follows the API as of 2026-11-21:

- New operations: `POST /v1/baidu-wenxin/answer`.

## 0.1.26

Follows the API as of 2026-11-20:

- New operations: `GET /v1/brave/search`, `GET /v1/brave/suggestions`: Brave Search results and suggestions.
- An answer's `engine` can be `"brave-ai-answers"`, the AI answer Brave shows above its results, returned in a `brave.search` page as an `aiOverview` item; a results page's `engine` can be `"brave"`.

## 0.1.25

Follows the API as of 2026-11-20:

- New operations: `POST /v1/meta-ai/answer`.

## 0.1.24

Follows the API as of 2026-11-20.

## 0.1.23

Follows the API as of 2026-11-20: an answer's `engine` can be `"baidu-ai-search"`, the AI answer Baidu shows above its results, returned in a `baidu.search` page as an `aiOverview` item.

## 0.1.22

Follows the API as of 2026-11-20:

- ByteDance's engine is named Doubao: `client.dola.answer` is now `client.doubao.answer` (`POST /v1/doubao/answer`), and an answer's `engine` is `"doubao"`. The server still answers `/v1/dola/answer`, so an older version keeps working.

## 0.1.21

Follows the API as of 2026-11-20:

- ChatGPT and Gemini `answer` take `followUps`: up to 4 more questions asked in the same conversation in one call, one unit per answer.
- YouTube search (`posts?query=`) takes `sort`, `period`, `duration`, `features`, `exactSpelling` and `country`; `type` adds `movies`; `groups?query=` searches playlists.
- Instagram `posts?query=` searches posts and reels by keyword.
- `Answer`: new `followUps`.

## 0.1.20

Follows the API as of 2026-11-20:

- Google search, AI Overviews and AI Mode take `near` (a city, region or US state, e.g. "Austin, Texas") or `uule` to search from a place inside the country; Google places takes `uule` and `pages` (1–3).
- `ReaderPage`: new `frameUrl`.

## 0.1.19

Follows the API as of 2026-11-20:

- New operations: `GET /v1/facebook/profiles`, `GET /v1/reader/page`, `POST /v1/unlocker/request`.
- New type `ReaderPage`.
- New type `ReaderPageResponse`.
- New type `UnlockResult`.
- New type `UnlockResultResponse`.

## 0.1.18

Follows the API as of 2026-11-16:

- New operations: `POST /v1/qwen/answer`.

## 0.1.17

- `client.feedback.send(type=..., message=...)` reports a failed call, wrong or missing data, or an API you need; `client.feedback.get(id)` reads the status and our reply. Free.

Follows the API as of 2026-11-11:

- New operations: `POST /v1/feedback`, `GET /v1/feedback/{id}`.
- New type `FeedbackInput`.
- New type `FeedbackReceipt`.
- New type `FeedbackReceiptResponse`.
- New type `FeedbackStatus`.
- New type `FeedbackStatusResponse`.

## 0.1.16

Follows the API as of 2026-11-11:

- New operations: `POST /v1/dola/answer`.

## 0.1.15

Follows the API as of 2026-11-11.

## 0.1.14

Follows the API as of 2026-11-11.

## 0.1.13

Follows the API as of 2026-11-11.

## 0.1.12

Follows the API as of 2026-11-11.

## 0.1.11

Follows the API as of 2026-11-10.

## 0.1.10

Follows the API as of 2026-11-10:

- `Group`: new `audio`.

## 0.1.9

Follows the API as of 2026-11-10:

- New operations: `POST /v1/ocr`.
- `image_translate.ocr` is deprecated: OCR is its own API now. Use `ocr.read` (`POST /v1/ocr`): the same result at the same price.

## 0.1.8

Follows the API as of 2026-11-08:

- New operations: `GET /v1/company/technologies`, `POST /v1/copilot/answer`, `GET /v1/facebook/profile`, `GET /v1/facebook/ads`.
- New type `CompanyPage`.
- New type `Dns`.
- New type `Evidence`.
- New type `FacebookAd`.
- New type `FacebookAdCard`.
- New type `FacebookAdDisclaimer`.
- New type `FacebookAdImage`.
- New type `FacebookAdPage`.
- New type `FacebookAdVideo`.
- New type `FacebookAdsPage`.
- New type `FacebookAdsPageResponse`.
- New type `FacebookRange`.
- New type `Redirect`.
- New type `Robots`.
- New type `TechnologiesResult`.
- New type `TechnologiesResultResponse`.
- New type `Technology`.

## 0.1.7

- `examples/`: four programs to copy and adapt, each one file that runs with `python` (3.9 and later): a price tracker
  (Amazon, Walmart, Shopify, AliExpress, TikTok Shop), a rank tracker (Google, Bing, DuckDuckGo, Naver),
  social listening (Reddit, Threads, YouTube) and an AI-answer monitor (ChatGPT, Gemini, Google AI
  Overviews, AI Mode).
- The README's Walmart example uses a product that is listed; the old id answered `404 PRODUCT_NOT_FOUND`.

## 0.1.6

- The README now covers every family the SDK reaches: search engines (`client.google.search`, `client.naver.search`, …) and AI answers (`client.chatgpt.answer`, `client.google_aio.answer`, …), next to marketplaces and social platforms.
- The package description and keywords name search results and AI answers.

## 0.1.5

Follows the API as of 2026-10-30:

- `google-shopping` `reviews`: `id` now says which products have reviews: only a product Google groups across stores, whose id is digits only. Another id answers `404 REVIEWS_NOT_FOUND`, with a message naming it.

## 0.1.4

Follows the API as of 2026-10-30:

- New operations: `GET /v1/app-store/search`, `GET /v1/app-store/app`, `GET /v1/app-store/reviews`, `GET /v1/baidu/search`, `GET /v1/baidu/suggestions`, `GET /v1/bing/search`, `GET /v1/bing/suggestions`, `POST /v1/chatgpt/answer`, `GET /v1/daum/search`, `GET /v1/daum/suggestions`, `GET /v1/duckduckgo/search`, `GET /v1/duckduckgo/suggestions`, `POST /v1/gemini/answer`, `GET /v1/google/search`, `GET /v1/google/suggestions`, `GET /v1/google/places`, `GET /v1/google/place`, `POST /v1/google-ai-mode/answer`, `POST /v1/google-aio/answer`, `GET /v1/google-play/search`, `GET /v1/google-play/app`, `GET /v1/google-play/reviews`, `GET /v1/google-shopping/search`, `GET /v1/google-shopping/product`, `GET /v1/google-shopping/reviews`, `GET /v1/google-trends/explore`, `GET /v1/google-trends/trending`, `GET /v1/naver/search`, `GET /v1/naver/suggestions`, `GET /v1/naver/places`, `GET /v1/naver/place`, `GET /v1/naver/reviews`, `POST /v1/naver-ai-brief/answer`, `POST /v1/naver-ai-tab/answer`, `GET /v1/seznam/search`, `GET /v1/seznam/suggestions`, `GET /v1/sogou/search`, `GET /v1/sogou/suggestions`, `GET /v1/tripadvisor/places`, `GET /v1/tripadvisor/place`, `GET /v1/tripadvisor/reviews`, `GET /v1/yahoo/search`, `GET /v1/yahoo/suggestions`, `GET /v1/yahoo-japan/search`, `GET /v1/yahoo-japan/suggestions`, `GET /v1/yandex/search`, `GET /v1/yandex/suggestions`, `GET /v1/yandex/places`, `GET /v1/yandex/place`, `GET /v1/yandex/reviews`.
- New type `Address`.
- New type `Answer`.
- New type `AnswerMention`.
- New type `AnswerResponse`.
- New type `App`.
- New type `AppResponse`.
- New type `AppReview`.
- New type `AppReviewsPage`.
- New type `AppReviewsPageResponse`.
- New type `AppsPage`.
- New type `AppsPageResponse`.
- New type `Block`.
- New type `Card`.
- New type `Citation`.
- New type `Conversation`.
- New type `Developer`.
- New type `Hours`.
- New type `PlaceReview`.
- New type `PlaceReviewsPage`.
- New type `PlaceReviewsPageResponse`.
- New type `PlacesPage`.
- New type `PlacesPageResponse`.
- New type `Price`.
- New type `Related`.
- New type `RelatedItem`.
- New type `Result`.
- New type `ResultsPage`.
- New type `ResultsPageResponse`.
- New type `SerpItem`.
- New type `SerpLink`.
- New type `SerpPlace`.
- New type `SerpPlaceResponse`.
- New type `Source`.
- New type `Suggestion`.
- New type `Suggestions`.
- New type `SuggestionsResponse`.
- New type `TrendPoint`.
- New type `TrendRegion`.
- New type `TrendingItem`.
- New type `TrendingPage`.
- New type `TrendingPageResponse`.
- New type `TrendsExplore`.
- New type `TrendsExploreResponse`.

## 0.1.3

Follows the API as of 2026-10-29:

- New type `CaptionTrack`.
- New type `MediaTag`.
- New type `ProtectionPlan`.
- `Account`: new `location`.
- `AccountPage`: no longer `total`.
- `AccountRef`: new `bio`, `bannerUrl`, `createdAt`, `links`, `private`, `category`, `location`.
- `Audio`: new `coverUrl`, `durationSec`, `original`, `album`, `ext`.
- `Broadcast`: new `ext`; no longer `scheduledAt`, `startedAt`, `endedAt`.
- `CategoryList`: new `ext`.
- `CategoryNode`: new `imageUrl`; no longer `productCount`.
- `Comment`: new `entities`, `edited`; no longer `moreReplies.ids`.
- `CommentPage`: new `order`, `post`.
- `DeliveryOption`: new `ext`; no longer `guaranteedDays`, `membership`, `tracking`.
- `FacetValue`: no longer `count`.
- `GroupPage`: new `order`; no longer `total`.
- `Job`: new `applyMethod`.
- `JobPage`: new `items.insights`.
- `LinkPreview`: new `ext`.
- `MediaVariant`: new `codec`, `sizeBytes`, `fps`, `quality`, `ext`.
- `MediaVideo`: new `ext`; no longer `creator`.
- `Mention`: new `ext`.
- `Offer`: new `shippingOptions`, `unitPrice`, `promotions`, `paymentOptions`.
- `Place`: new `type`, `ext`; no longer `region`, `postalCode`.
- `Poll`: new `ext`.
- `Post`: new `edited`; no longer `metrics.liveViewers`.
- `PostPage`: new `order`.
- `Product`: new `offersSummary.ext`, `highlights`, `protectionPlans`, `package.ext`; no longer `offersSummary.url`, `package.lengthCm`, `package.widthCm`, `package.heightCm`, `package.soldInLot`, `wholesale`, `included`.
- `Rating`: new `starCounts`.
- `Review`: new `authorAvatarUrl`, `unhelpfulCount`, `recommended`, `badges`, `syndicatedFrom`, `productId`, `productImageUrl`, `variantId`, `language`.
- `ReviewPage`: new `reviewSummary`, `reviewAspects`.
- `SearchItem`: new `subscriptionPrice`, `description`, `fulfilledBy`, `offersSummary.ext`, `offers`, `variants`; no longer `conditionNote`, `offersSummary.url`, `purchaseLimit`, `listedAt`.
- `SearchResult`: new `relatedSearches`, `ext`.
- `Seller`: new `logoUrl`, `productCount`; no longer `detailedRatings`.
- `ShippingOption`: new `ext`; no longer `guaranteedDays`, `membership`, `tracking`.
- `SocialMedia`: new `id`, `title`, `hasAudio`, `tags`, `captions`.
- `Variant`: new `name`, `images`; no longer `sku`, `bulkPrice`, `taxIncluded`.

## 0.1.2

- TikTok `posts`, `profiles` and `groups`: `limit` is documented as 1–30, TikTok's own ceiling. A larger
  limit used to come back as a misleading 404 NOT_FOUND for a real account or hashtag; the API now answers
  it with a 400 that names `limit`. Comments still take up to 50.
- Walmart `reviews` with `page` works (it was a 400 over GET until the API fix of 2026-10-26; no SDK change
  was needed for it).

## 0.1.1

- Fix: on Python 3.9, `model_dump(mode="json")`, `model_dump_json()` and `.dict()` raised a TypeError
  for every response. They work on every supported Python now.

## 0.1.0

First release.
