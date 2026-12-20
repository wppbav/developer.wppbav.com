---
sidebar_label: Social Data
---

# Social Data MCP Server

The Social Data MCP Server combines real-time data listening with brand perception. Our partner
[Sightly](https://www.sightly.com) provides the data through its Brand Mentality platform.

The server gives AI agents a set of Model Context Protocol (MCP) tools. Agents can use them to read brand profiles,
discover cultural trends, and pull insights from news articles, social media posts, TikTok and YouTube.

## Market and language availability

Each tool supports its own set of markets. The table shows which tools can filter results to a market.

| Market                                                                                                                                                                                                                       | News articles | Social posts and narratives | TikTok hashtags | YouTube videos and channels | YouTube creator insights |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------:|:---------------------------:|:---------------:|:---------------------------:|:------------------------:|
| United States, United Kingdom, Canada, Germany, Spain, Turkey, South Africa, Nigeria, China, India, Philippines, Thailand, Mexico, Brazil, Argentina, France, Italy, Netherlands, Australia, Poland, Japan, United Arab Emirates |       ✅       |              ✅              |        ✅        |              ✅              |            ✅             |
| Portugal, South Korea, Vietnam                                                                                                                                                                                               |       —       |              ✅              |        ✅        |              ✅              |            ✅             |
| Taiwan, Hong Kong, Puerto Rico                                                                                                                                                                                               |       —       |              ✅              |        —        |              ✅              |            —             |
| Any other market                                                                                                                                                                                                             |       —       |              ✅              |        —        |              ✅              |            ✅             |

`get_trends`, `get_news_moments`, `get_audience_targeting` and `get_brand_profile` have no market filter. They cover
all markets together.

Coverage is uneven, even where a tool supports a market:

- About half of social posts carry a country. The filter leaves out posts without one.
- Most social posts come from the United States, Thailand, the United Kingdom, India, Brazil, France, Turkey and Mexico.
- Posts from the United States, the United Kingdom, Canada, Australia and Japan carry the most detail, such as themes,
  entities and follower counts.

See [Countries](#countries) for the country format each tool expects.

### Languages

All social posts come back in English. The server machine-translates non-English posts when it ingests them. Agents can
request the original text with the `include_original_text` parameter.

News articles carry an English translation next to the original text. Searches match both, so English search terms
also find coverage in other languages. You can filter articles by 18 source languages: English, Spanish, German, French,
Italian, Polish, Dutch, Arabic, Japanese, Portuguese, Chinese, Hindi, Turkish, Thai, Russian, Korean, Persian and
Vietnamese.

## Data sources

| Data                    | Source                                                                         | Data available from                                     |
|-------------------------|--------------------------------------------------------------------------------|---------------------------------------------------------|
| News articles           | News publishers in the markets listed above                                    | 1 January 2026                                          |
| Social media posts      | X, Reddit, Truth Social, Pinterest, Instagram, Bluesky, TikTok and Threads     | 1 January 2026                                          |
| News moments            | Clusters of related news articles                                              | 1 January 2026                                          |
| Social media narratives | Clusters of related social media posts                                         | 1 January 2026                                          |
| Trends                  | Moments and narratives grouped into long-term patterns                         | 1 January 2026                                          |
| TikTok hashtags         | TikTok trending hashtag rankings                                               | 1 January 2026                                          |
| YouTube videos and channels | Sightly's curated YouTube dataset                                          | 2005                                                    |
| YouTube creator insights | Google's YouTube advertising data                                             | 2005 (trend history covers the last 36 months)          |
| Brand profiles          | Profiles created and submitted in Sightly's Brand Mentality platform            | Not time based                                          |

All data sources have data from 1 January 2026, except YouTube. YouTube data goes back to 2005.

### How the data fits together

The server organizes data in three levels:

- **Individual level**: Articles and social media posts give detailed, granular content.
- **Cluster level**: Moments group related news articles. Narratives group related social media posts.
- **Trend level**: Trends combine moments and narratives to show long-term cultural patterns.

```
     Social Posts ──► Narratives ──┐
                                   │
                                   ├──► Trends
                                   │
      Articles ──► Moments ────────┘
```

## Key capabilities

- **Brand intelligence**: Read brand profiles, including values, mission, vision and brand positioning.
- **Cultural trend analysis**: Discover long-term cultural trends from news moments and social media narratives.
- **Real-time news insights**: Find news moments (day-to-day events) and search individual news articles.
- **Social media intelligence**: Track social media narratives (day-to-day conversations) and analyze individual posts.
- **TikTok trend discovery**: Get trending TikTok hashtags by category, date range, country and search terms.
- **YouTube intelligence**: Search YouTube videos and channels by language, country, category and engagement.
- **YouTube creator discovery**: Find creators by topic or audience, and profile channels with audience demographics.
- **Audience targeting**: Generate audience segments for ad campaigns on many advertising platforms.

## Access and authorization

:::info Using WPP Open?
You can use this server in the [WPP Open](./connecting-clients.md#wpp-open) agent builder without any of the steps in
this section. WPP Open handles the connection for you.
:::

Access to this server outside WPP Open needs approval. The server uses usage-based consumption pricing, so each request
has a cost.

To get access, please [get in touch with us](mailto:bavsupport@wpp.com). Describe your idea and how you plan to use
the data. After we approve your request, we send you the server URL and an access token.

### Authorization headers

The server uses bearer token authorization. Every request must include these two headers:

| Header          | Required | Value                                                       |
|-----------------|:--------:|-------------------------------------------------------------|
| `Authorization` |   Yes    | `Bearer YOUR_ACCESS_TOKEN`                                  |
| `X-User-Email`  |   Yes    | The email address of the user who makes the request         |

You can also send an optional header:

| Header                 | Required | Value                                                                                                                                                                                                                                  |
|------------------------|:--------:|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `X-Include-Image-URLs` |    No    | `true` adds an `image_url` field to results from `get_news_articles`, `get_news_moments`, `get_trends`, `get_youtube_videos` and `get_youtube_channels`. Leave it out unless your client shows images, because it makes responses larger. |

For example:

```
Authorization: Bearer YOUR_ACCESS_TOKEN
X-User-Email: jane.doe@wpp.com
```

:::note
The authorization method may change in future versions. We will tell you in advance.
:::

### Array parameters

Every parameter that takes an `array` also accepts a string. This helps clients that cannot send JSON arrays.

- A JSON-encoded array, such as `"[\"Nike\", \"Adidas\"]"`, becomes the matching array.
- Any other string, such as `"Nike"`, becomes an array with one item.

Send a real array when you can. The server never splits values on commas, so `"Nike, Adidas"` is one value.

## Tools

Pick a tool by the question you want to answer:

| Question                                                     | Tool                                                            |
|--------------------------------------------------------------|-----------------------------------------------------------------|
| What does a brand stand for?                                 | [`get_brand_profile`](#get_brand_profile)                       |
| What are the long-term trends in news and social media?      | [`get_trends`](#get_trends)                                     |
| Which news stories are happening?                            | [`get_news_moments`](#get_news_moments)                         |
| Which conversations are happening on social media?           | [`get_social_media_narratives`](#get_social_media_narratives)   |
| What do individual news articles say?                        | [`get_news_articles`](#get_news_articles)                       |
| What do individual social media posts say?                   | [`get_social_media_posts`](#get_social_media_posts)             |
| Which TikTok hashtags are trending?                          | [`get_tiktok_hashtags`](#get_tiktok_hashtags)                   |
| Which ad targeting segments fit an audience?                 | [`get_audience_targeting`](#get_audience_targeting)             |
| Which YouTube videos match a keyword?                        | [`get_youtube_videos`](#get_youtube_videos)                     |
| Which YouTube channels match a keyword?                      | [`get_youtube_channels`](#get_youtube_channels)                 |
| Which YouTube creators fit a partnership, and who watches them? | [`get_youtube_creator_insights`](#get_youtube_creator_insights) |

Open a tool below to see its parameters, response fields and examples.

### get_brand_profile

Gets a brand's profile: industry, business and mentality summaries, mission, vision and values, key terms, related
entities, and the brand's answers to opinion and scenario questions.

<details>
<summary>Parameters, response and example</summary>

Brand profiles must be created and submitted in Brand Mentality first. The tool returns only profiles that belong to
your account or its child accounts. The tool matches `brand_name` approximately, so close variants of the name still
work.

**Parameters**:

- `brand_name` (string, required): Brand name

**Returns** plain text, not JSON. The text starts with a `BRAND NAME: <name>` line. Bracketed sections follow, and empty
sections are left out:

- `[BRAND_INFORMATION]`: `Label: value` lines for industry, business summary, mentality summary, mission, vision and
  value statements, and key terms
- `[COMPANIES]`, `[INFLUENCERS]`, `[EVENTS]`, `[SOCIAL_CAUSES]`, `[PHILANTHROPIC_ORGANIZATIONS]`: one
  `name → relationship (type)` line per related entity
- `[OPINION_QUESTIONS]`, `[SCENARIO_QUESTIONS]`: one `question → answer` line per question

When no profile matches, the response is the message `No profile found for <brand_name>`.

**Example**:

```json
{
  "tool": "get_brand_profile",
  "arguments": {
    "brand_name": "Nike"
  }
}
```

</details>

### get_trends

Discovers long-term cultural trends from news and social media. It does not cover YouTube. For YouTube topic trends,
use `get_youtube_creator_insights` with `insight_type="trends"`.

<details>
<summary>Parameters, response and examples</summary>

**Parameters**:

- `search_terms` (array, 0-3 terms, optional): Search terms. Without search terms, the tool returns the top trends by
  total article count. Do not send `sort_by` together with `search_terms`.
- `start_date` (string, optional): `YYYY-MM-DD` format, earliest `2026-01-01`
- `end_date` (string, optional): `YYYY-MM-DD` format, earliest `2026-01-01`
- `brand` (array, optional): Trends that mention these brands (max 5, OR'd). Case-insensitive substring match against
  every brand on the trend, not only the 10 in `top_brands`
- `person` (array, optional): Trends that mention these people (max 5, OR'd). Case-insensitive substring match against
  every person on the trend, not only the 10 in `top_people`
- `sort_by` (string, optional): Only valid without `search_terms`; sending both returns an error. `"size"` (default)
  sorts by total article count. `"recency"` puts the most recent trends first.
- `limit` (int, optional): Results per search term (default: 3, max: 5)
- `include_total_statistics` (bool, optional, default `true`): Include the `aggregate_stats` block. Set `false` for
  sample records only, which is much faster. See [Aggregate statistics](#aggregate-statistics).

**Returns**: Each trend in `sample_trends` includes `title`, `overview`, `bullet_points`, `start_date`, `end_date`,
`total_moment_count`, `total_narrative_count`, `total_article_count`, `total_post_count`, `article_count_timeline` and
`post_count_timeline` (see [Timelines](#timelines)), `top_brands` and `top_people` (up to 10 names each), and
`representative_moments` and `representative_narratives` (up to 3 each).

**Example with search terms**:

```json
{
  "tool": "get_trends",
  "arguments": {
    "search_terms": ["AI", "automation"],
    "brand": ["Microsoft", "Google"],
    "limit": 5
  }
}
```

**Example without search terms** (browse top trends):

```json
{
  "tool": "get_trends",
  "arguments": {
    "start_date": "2026-03-01",
    "end_date": "2026-03-31",
    "limit": 5
  }
}
```

</details>

### get_news_moments

Finds clusters of news articles about a topic. Each cluster is a moment, a day-to-day news event.

<details>
<summary>Parameters, response and examples</summary>

**Parameters**:

- `search_terms` (array, 0-3 terms, optional): Search terms. Without search terms, the tool returns the top moments by
  article count. Do not send `sort_by` together with `search_terms`.
- `start_date` (string, optional): UTC datetime `YYYY-MM-DDTHH:MM:SS`, earliest `2026-01-01T00:00:00`. Supports hour and
  minute precision. For a whole day, use `T00:00:00`.
- `end_date` (string, optional): UTC datetime `YYYY-MM-DDTHH:MM:SS`, earliest `2026-01-01T00:00:00`. For a whole day,
  use `T23:59:59`.
- `category` (array, optional): Content categories (max 5)
- `entity` (array, optional): Entity names (max 5)
- `sort_by` (string, optional): Only valid without `search_terms`. `"size"` (default) sorts by article count.
  `"recency"` puts the most recent moments first.
- `limit` (int, optional): Results per search term (default: 8, max: 20)
- `include_total_statistics` (bool, optional, default `true`): Include the `aggregate_stats` block. Set `false` for
  sample records only, which is much faster.

**Returns**: Each moment in `sample_news_moments` includes `title`, `summary`, `start_date`, `end_date`,
`total_article_count`, `article_count_timeline`, and a `representative_article` with `title`, `url`, `published_at`,
`publisher_name`, `publisher_domain` and `publisher_location`.

**Sensitive topics**: A moment can include `sensitive_topics`, the brand-safety topics it involves. Values: `sex`,
`drugs`, `crime`, `death`, `hacking`, `terrorism`, `tobacco`, `alcohol`, `military conflict`, `politics`, `obscenity`,
`conspiracy`, `guns`, `human rights`, `kids channel`, `racism`. An empty list means the server checked the moment and
flagged nothing. The field is missing when the server has not checked the moment yet.

**Example with search terms**:

```json
{
  "tool": "get_news_moments",
  "arguments": {
    "search_terms": ["climate change"],
    "start_date": "2026-03-01T00:00:00",
    "end_date": "2026-03-31T23:59:59",
    "category": ["environment"],
    "limit": 10
  }
}
```

**Example for a specific hour band**:

```json
{
  "tool": "get_news_moments",
  "arguments": {
    "search_terms": ["breaking news"],
    "start_date": "2026-05-13T08:00:00",
    "end_date": "2026-05-13T10:00:00",
    "limit": 10
  }
}
```

**Example without search terms** (browse top moments):

```json
{
  "tool": "get_news_moments",
  "arguments": {
    "start_date": "2026-03-01T00:00:00",
    "end_date": "2026-03-31T23:59:59",
    "limit": 10
  }
}
```

</details>

### get_social_media_narratives

Finds clusters of social media posts about a topic. Each cluster is a narrative, a day-to-day conversation.

<details>
<summary>Parameters, response and examples</summary>

**Parameters**:

- `search_terms` (array, 0-3 terms, optional): Search terms. Without search terms, the tool returns the top narratives
  by post count. Do not send `sort_by` together with `search_terms`.
- `start_date` (string, optional): `YYYY-MM-DD` format, earliest `2026-01-01`
- `end_date` (string, optional): `YYYY-MM-DD` format, earliest `2026-01-01`
- `sentiment` (string, optional): `very_positive`, `positive`, `neutral`, `negative` or `very_negative`
- `platform` (array, optional): Platforms (max 5): X, Reddit, Truth Social, Pinterest, Instagram, Bluesky, TikTok,
  Threads
- `theme` (array, optional): Themes (max 5): discounts, purchase, appearance, churn, cost, ads, experience,
  craftmanship, transaction, criminal, loyalty, stock, taste, temperature, ambiance, delivery, fit, injury, knowledge,
  leadership, comfort, access, illness, location, restrooms, speed, satisfaction, wait times, cleanliness, durability,
  friendliness, selection
- `entity` (array, optional): Narratives about a specific named person, brand, organization, product, event or place
  (max 5), such as `["Messi", "Nike"]`. Case-insensitive substring match, OR'd. About two thirds of narratives have a
  detected entity. For broad topics or moods, use `search_terms`.
- `min_likes` (int, optional): Minimum total likes across the narrative's posts. Narratives without a like total are
  excluded.
- `min_comments` (int, optional): Minimum total comments across the narrative's posts. Narratives without a comment
  total are excluded.
- `min_shares` (int, optional): Minimum total shares across the narrative's posts. Only about a quarter of narratives
  have share data, so prefer `min_likes` or `min_comments`.
- `country` (array, optional): Narratives with at least one post from these countries, as ISO 3166-1 alpha-2 codes
  (max 5, OR'd, any case), such as `["gb", "au"]`. See the note below.
- `sort_by` (string, optional): Only valid without `search_terms`. `"size"` (default) sorts by post count. `"recency"`
  puts the most recent narratives first.
- `limit` (int, optional): Results per search term (default: 8, max: 20)
- `include_total_statistics` (bool, optional, default `true`): Include the `aggregate_stats` block. Set `false` for
  sample records only, which is much faster.
- `include_original_text` (bool, optional, default `false`): Add `original_text` to each `representative_post`, in the
  language the post was written in. Non-Latin scripts cost about four times the tokens of English.

:::note The country filter includes, it does not rank
A global narrative with one UK post matches `["gb"]`. Results rank by total post count, so the top results are often
large global narratives. To see what one market talks about, compare that country's `country_counts` entry with
`total_post_count` on each narrative. About a third of posts have no known country.
:::

**Returns**: Each narrative in `sample_social_media_narratives` includes:

- `title`, `summary`, `start_date`, `end_date` and `total_post_count`
- a `representative_post` with `text`, `platform`, `post_publish_date`, and usually `url` and `author_name`
- `source_counts`: posts per source, as `source_type` and `post_count` entries. Sources use stored spellings, such as
  `twitter.com`.
- `sentiment_score`: overall sentiment from -100 (most negative) to 100 (most positive). The `sentiment` filter uses
  these bands: `very_negative` below -75, `negative` below -25, `neutral` from -25 to 25, `positive` above 25,
  `very_positive` above 75.
- `total_likes`, `total_comments` and `total_shares`
- `country_counts`: the top 10 countries by post count, with the rest grouped as `other`. The
  `country_unclassified_count` field counts posts with no known country.

The `representative_post` text is in English. The server machine-translates non-English posts, so treat the text as a
translation.

**Example with search terms**:

```json
{
  "tool": "get_social_media_narratives",
  "arguments": {
    "search_terms": ["AI"],
    "start_date": "2026-03-01",
    "end_date": "2026-03-31",
    "sentiment": "positive",
    "platform": ["X", "Reddit"]
  }
}
```

**Example without search terms** (browse top narratives):

```json
{
  "tool": "get_social_media_narratives",
  "arguments": {
    "start_date": "2026-03-01",
    "end_date": "2026-03-31",
    "platform": ["X"],
    "limit": 10
  }
}
```

</details>

### get_news_articles

Searches individual news articles.

<details>
<summary>Parameters, response and examples</summary>

**Parameters**:

- `search_terms` (array, 0-3 terms, optional): Keep complete concepts together, such as `"renewable energy policy"`
  rather than `["renewable", "energy"]`. Without search terms, the tool returns the most recent articles. Searches match
  the original text and its English translation, so English terms also find articles in other languages.
- `start_date` (string, optional): UTC datetime `YYYY-MM-DDTHH:MM:SS`, earliest `2026-01-01T00:00:00`. For a whole
  day, use `T00:00:00`.
- `end_date` (string, optional): UTC datetime `YYYY-MM-DDTHH:MM:SS`, earliest `2026-01-01T00:00:00`. For a whole day,
  use `T23:59:59`.
- `publisher` (string, optional): Publisher name
- `category` (array, optional): Content categories (max 5). Do not prefix values with `news/`.
- `entity` (array, optional): Entity names (max 5)
- `publisher_location` (string, optional): The publisher's country, as one full English name: United States, United
  Kingdom, Canada, Germany, Spain, Turkey, South Africa, Nigeria, China, India, Philippines, Thailand, Mexico, Brazil,
  Argentina, France, Italy, Netherlands, Australia, Poland, United Arab Emirates, Japan. Articles without a publisher
  location never match.
- `language_code` (array, optional): The article's original language, as lowercase ISO 639-3 codes (max 5, OR'd), such
  as `["spa", "deu"]`. Supported: `eng`, `spa`, `deu`, `fra`, `ita`, `pol`, `nld`, `ara`, `jpn`, `por`, `zho`, `hin`,
  `tur`, `tha`, `rus`, `kor`, `fas`, `vie`. Only newer articles have a language code, and the filter excludes the
  rest.
- `limit` (int, optional): Results per search term (default: 10, max: 50)
- `include_total_statistics` (bool, optional, default `true`): Include the `aggregate_stats` block. Set `false` for
  sample records only, which is much faster.
- `include_full_body` (bool, optional, default `false`): Return the full article text. By default the tool cuts `body`
  to 2,000 characters. Non-English articles also have `original_title` and `original_body`, cut to about 500
  characters whatever this flag says.

**Returns**: Each article in `sample_news_articles` includes `title`, `body`, `url`, `published_at`, `publisher_name`,
`publisher_domain`, `publisher_location`, `categories`, `entities`, `scenarios` and `language_code`.

**Example with search terms**:

```json
{
  "tool": "get_news_articles",
  "arguments": {
    "search_terms": ["renewable energy policy"],
    "publisher_location": "United States",
    "limit": 20
  }
}
```

**Example for a specific hour band**:

```json
{
  "tool": "get_news_articles",
  "arguments": {
    "search_terms": ["product launch"],
    "start_date": "2026-05-13T08:00:00",
    "end_date": "2026-05-13T10:00:00",
    "limit": 20
  }
}
```

**Example without search terms** (browse recent articles):

```json
{
  "tool": "get_news_articles",
  "arguments": {
    "publisher_location": "United States",
    "category": ["technology"],
    "limit": 20
  }
}
```

</details>

### get_social_media_posts

Searches individual social media posts.

<details>
<summary>Parameters, response and examples</summary>

**Parameters**:

- `search_terms` (array, 0-3 terms, optional): Topics, themes, concepts or moods. Keep complete concepts together.
  Without search terms, the tool returns the most recent posts. For a specific named subject, use `entity`. Combine both
  to find a topic about a named subject.
- `start_date` (string, optional): UTC datetime `YYYY-MM-DDTHH:MM:SS`, earliest `2026-01-01T00:00:00`. For a whole
  day, use `T00:00:00`.
- `end_date` (string, optional): UTC datetime `YYYY-MM-DDTHH:MM:SS`, earliest `2026-01-01T00:00:00`. For a whole day,
  use `T23:59:59`.
- `platform` (array, optional): Platforms (max 5): X, Reddit, Truth Social, Pinterest, Instagram, Bluesky, TikTok,
  Threads
- `theme` (array, optional): Themes (max 5). Same values as for `get_social_media_narratives`.
- `entity` (array, optional): Posts about a specific named person, brand, organization, product, event or place (max
  5), such as `"Messi"` or `"FIFA World Cup"`. Case-insensitive substring match, OR'd, so `"messi"` matches
  `"Lionel Messi"`. About half of posts have a detected entity. Avoid very short values such as `"cup"`.
- `min_likes` (int, optional): Minimum likes per post. Posts without a like count are excluded.
- `min_comments` (int, optional): Minimum comments per post. Posts without a comment count are excluded.
- `min_shares` (int, optional): Minimum shares per post. Many platforms do not report shares, so this filter excludes
  most posts.
- `min_author_followers` (int, optional): Minimum followers of the post's author. Use it to find influential accounts.
  Platforms without followers, such as Reddit, drop out entirely.
- `country` (array, optional): The post's country of origin, as ISO 3166-1 alpha-2 codes (max 5, OR'd, any case),
  such as `["us", "gb"]`. About half of posts have a country. Best covered: `us`, `th`, `gb`, `in`, `br`, `fr`, `tr`,
  `mx`.
- `language_code` (array, optional): The post's detected language, as lowercase ISO 639-1 codes (max 5, OR'd), such
  as `["en", "ja"]`. Uppercase values match nothing. About 88% of posts have a language. Combine with `country` to get
  one language in a market.
- `limit` (int, optional): Results per search term (default: 10, max: 50)
- `include_total_statistics` (bool, optional, default `true`): Include the `aggregate_stats` block. Set `false` for
  sample records only, which is much faster.
- `include_full_body` (bool, optional, default `false`): Return the full post text. By default the tool cuts text to
  2,000 characters.
- `include_original_text` (bool, optional, default `false`): Add `original_text` to each post, in the language it was
  written in. The field is missing for posts written in English.

**Returns**: Each post in `sample_social_media_posts` includes `text`, `platform`, `url`, `post_publish_date`,
`author_name`, `themes`, `likes`, `comments`, `shares`, `author_followers`, `entities`, `country` and `language_code`.
Fields without a value are left out.

Post text is in English. The server machine-translates other languages when it ingests posts. Search matches keywords
and meaning, so a query in one language finds posts written in another.

**Example with search terms**:

```json
{
  "tool": "get_social_media_posts",
  "arguments": {
    "search_terms": ["climate action"],
    "platform": ["X"],
    "theme": ["experience"],
    "limit": 25
  }
}
```

**Example for a specific hour band**:

```json
{
  "tool": "get_social_media_posts",
  "arguments": {
    "search_terms": ["product launch"],
    "start_date": "2026-05-13T08:00:00",
    "end_date": "2026-05-13T10:00:00",
    "limit": 25
  }
}
```

**Example without search terms** (browse recent posts):

```json
{
  "tool": "get_social_media_posts",
  "arguments": {
    "platform": ["Reddit"],
    "theme": ["experience"],
    "limit": 25
  }
}
```

**Example filtering by entity**:

```json
{
  "tool": "get_social_media_posts",
  "arguments": {
    "entity": ["Messi", "World Cup"],
    "limit": 25
  }
}
```

**Example filtering by engagement**:

```json
{
  "tool": "get_social_media_posts",
  "arguments": {
    "search_terms": ["product launch"],
    "min_likes": 100,
    "min_comments": 10,
    "limit": 25
  }
}
```

**Example filtering by market and language** (Japanese-language posts from Japan):

```json
{
  "tool": "get_social_media_posts",
  "arguments": {
    "search_terms": ["product launch"],
    "country": ["jp"],
    "language_code": ["ja"],
    "limit": 25
  }
}
```

</details>

### get_tiktok_hashtags

Gets trending TikTok hashtags by search term, category, date range and country.

<details>
<summary>Parameters, response and examples</summary>

**Parameters**:

- `search_terms` (array, 0-3 terms, optional): Search terms. Without search terms, the tool returns the top hashtags
  for the other parameters.
- `category_name` (string, optional): TikTok category. With search terms and no category, the tool searches all
  categories. Without either, it uses the `ALL` leaderboard. Categories: ALL, ACADEMIC_RESOURCES,
  ANIMATION_AND_COMICS, APPAREL_AND_ACCESSORIES, ART, AUTOMOTIVE, BABY_CARE, BABY_KIDS_AND_MATERNITY, BEAUTY,
  BEAUTY_AND_PERSONAL_CARE, BEAUTY_SERVICES, BUSINESS_AND_FINANCE, BUSINESS_SERVICES, CARD_AND_BOARD_GAMES,
  CAREER_AND_PROFESSIONAL_GROWTH, COLLEGE, COMEDY, COMMUNITY_UPDATES_AND_ISSUES, CONVENTIONAL_AND_MAINSTREAM_SPORTS,
  COOKING, CRAFTING_AND_CREATIONS, CULTURE, DANCE, DIARY_AND_VLOG, DRINKS, EATING_EXPERIENCES, EDUCATION,
  ENTERTAINMENT_AND_SPORTS_NEWS, ENVIRONMENT, EXERCISE_AND_FITNESS, EXTREME_AND_ADVENTURE_SPORTS, FAMILY,
  FINANCIAL_SERVICES, FOOD, FOOD_AND_BEVERAGE, FOOD_RECOMMENDATIONS, GADGETS_AND_INNOVATION, GAMES, GENERAL_TRAVEL,
  HAIR_CARE, HEALTH, HEALTH_AND_WELLNESS, HISTORY_AND_LITERATURE, HOME_AND_GARDEN, HOME_IMPROVEMENT,
  HOUSEHOLD_PRODUCTS, LEARNING_AND_DEVELOPMENT, LEISURE_AND_RECREATION_FACILITIES, LIFE_SERVICES,
  LIVESTOCK_AND_FARMING, MISCELLANEOUS_PERFORMANCES, MOVIES_AND_TV, MUSIC, NEWS_AND_ENTERTAINMENT, OTHER_BEAUTY,
  OTHER_FASHION, OTHER_TRANSPORTATION, OUTDOOR_RECREATION, OUTFITS, PERFORMING_ARTS, PERSONAL_PHOTOGRAPHY, PETS,
  PET_CARE_AND_ACCESSORIES, PHOTOGRAPHY, PRODUCTIVITY_AND_EFFICIENCY, ROMANCE, SCIENCE, SENSORY_EXPERIENCES,
  SHOWS_FESTIVALS_AND_EXHIBITIONS, SOFTWARE_AND_APPS, SPECIAL_EFFECTS, SPORTS, SPORTS_AND_OUTDOOR,
  SUPERNATURAL_AND_HORROR, TECHNOLOGY, TOYS_COLLECTIBLES_AND_MEMORABILIA, TRAVEL, VEHICLE_AND_TRANSPORTATION,
  VIDEO_GAMES, WILDLIFE_AND_EXOTIC_PETS
- `date_range` (string, optional): `"1DAY"` (default), `"7DAY"`, `"30DAY"` or `"120DAY"`
- `country` (array, optional): Uppercase ISO 3166-1 alpha-2 codes (max 5). Without a country, the tool returns
  hashtags from all countries. See [Market and language availability](#market-and-language-availability) for the
  markets we support.
- `limit` (int, optional): Results per search term, or in total without search terms (default: 50, max: 200)
- `include_total_statistics` (bool, optional, default `true`): Include the `aggregate_stats` block. These statistics
  describe only the returned rows, so turning them off makes responses smaller but not faster.

**Returns**: `search_results` holds one entry per search term. Each entry has a `hashtags` list and an
`aggregate_stats` block. Each hashtag row includes `hashtag_name`, `rank_position`, `rank_change` (`"NEW"` or a signed
change), `posts`, `posts_global_lifetime`, `views`, `views_global_lifetime`, `category_name`, `country_code`,
`date_range`, `created_at`, `top_country_list`, `audience_ages` and `trending_history`.

The `aggregate_stats` block holds `views_distribution`, `posts_distribution`, `rank_change_distribution` and
`top_country_distribution`. Expect `new` to lead `rank_change_distribution`, because most hashtags are new on any day.

**Example**:

```json
{
  "tool": "get_tiktok_hashtags",
  "arguments": {
    "search_terms": ["fitness"],
    "category_name": "EXERCISE_AND_FITNESS",
    "date_range": "7DAY",
    "limit": 20
  }
}
```

**Example without search terms**:

```json
{
  "tool": "get_tiktok_hashtags",
  "arguments": {
    "category_name": "BEAUTY",
    "date_range": "1DAY",
    "limit": 15
  }
}
```

</details>

### get_audience_targeting

Generates audience targeting segments for an ad platform from an audience description.

<details>
<summary>Parameters, response and examples</summary>

**Parameters**:

- `audience_name` (string, required): Name of the audience, such as `"Tech Enthusiasts"`
- `audience_description` (string, required): Description of the audience, such as `"Young professionals interested in
  technology and innovation"`
- `platform` (string, required): `Programmatic`, `YouTube`, `Pinterest`, `LinkedIn`, `TikTok`, `Snapchat`, `Meta`,
  `X`, `Reddit`, `Spotify` or `Search`. Case-insensitive. Use `X` for Twitter. Other values return an error.

**Targeting types per platform**:

| Platform     | Targeting types                                                                                    |
|--------------|----------------------------------------------------------------------------------------------------|
| YouTube      | detailed_demographics, life_events, affinity_audiences, in_market_audiences, topics, keywords     |
| Programmatic | categories, genres, ctv_segments, olv_segments                                                     |
| TikTok       | interests, video_interactions, creator_interactions, hashtags                                      |
| Meta         | detailed_demographics, interests, behaviors                                                        |
| Snapchat     | lifestyles, shoppers, visitors                                                                     |
| LinkedIn     | company_industries, member_interests, member_traits                                                |
| X            | interests, keywords, hashtags                                                                      |
| Pinterest    | interests, keywords                                                                                |
| Spotify      | interests, music_genres, playlist_themes, podcast_topics                                           |
| Reddit       | interest_groups, keywords                                                                          |
| Search       | keywords                                                                                           |

The tool writes keywords and hashtags for the audience. It picks every other targeting type from the platform's
published segment list.

**Returns**: A JSON object with two keys. `demographics` holds options such as age, gender, income and parental
status. `segments` holds one list per targeting type.

**Example**:

```json
{
  "tool": "get_audience_targeting",
  "arguments": {
    "audience_name": "Tech Enthusiasts",
    "audience_description": "Young professionals aged 25-35 interested in technology, innovation, and startups",
    "platform": "Meta"
  }
}
```

**Example for YouTube**:

```json
{
  "tool": "get_audience_targeting",
  "arguments": {
    "audience_name": "Fitness Enthusiasts",
    "audience_description": "Adults interested in fitness, health, and wellness",
    "platform": "YouTube"
  }
}
```

</details>

### get_youtube_videos

Searches YouTube videos by keyword and publish date in Sightly's curated YouTube dataset. For audience, engagement or
partnership questions, use `get_youtube_creator_insights`.

<details>
<summary>Parameters, response and examples</summary>

**Parameters**:

- `search_terms` (array, 0-3 terms, optional): Search terms for the video title and description. Without search terms,
  the tool returns the most viewed videos. Do not send `sort_by` together with `search_terms`.
- `start_date` (string, optional): `YYYY-MM-DD` format, earliest `2005-02-14`. See the note below about the 180-day
  limit.
- `end_date` (string, optional): `YYYY-MM-DD` format, earliest `2005-02-14`
- `language` (array, optional): Language codes, such as `"en"` or `"es"` (max 5)
- `country` (array, optional): The channel's country, as uppercase ISO 3166-1 alpha-2 codes, such as `"US"` or
  `"GB"` (max 5). Lowercase codes match nothing.
- `iab_category` (array, optional): IAB category names, such as `"Sports"` (max 5). Case-insensitive substring match.
- `is_short` (boolean, optional): `true` for Shorts, `false` for long-form videos. Leave it out for both.
- `exclude_kids_content` (boolean, optional): Exclude content for children when `true`
- `min_views` (int, optional): Minimum view count
- `min_channel_subscribers` (int, optional): Minimum subscriber count of the channel
- `sort_by` (string, optional): Only valid without `search_terms`. `"size"` (default) sorts by view count.
  `"recency"` puts the newest videos first.
- `limit` (int, optional): Results per search term (default: 10, max: 50)
- `include_total_statistics` (bool, optional, default `true`): Include the `aggregate_stats` block. Set `false` for
  sample records only, which is much faster.

:::note 180-day limit
When `include_total_statistics` is `true`, the date range can be at most 180 days. Without a `start_date`, the tool
searches the 180 days that end at `end_date` or today. Set `include_total_statistics` to `false` to search all history
back to 2005.
:::

**Returns**: Each video in `sample_youtube_videos` includes `title`, `description`, `video_id`, `url`, `published`,
`views`, `likes`, `duration` (seconds), `is_short`, `language`, `country`, `categories`, `channel_id`, `channel_title`
and `channel_subscribers`.

**Example with search terms**:

```json
{
  "tool": "get_youtube_videos",
  "arguments": {
    "search_terms": ["tech reviews"],
    "language": ["en"],
    "country": ["US"],
    "min_views": 10000,
    "limit": 20
  }
}
```

**Example with a subscriber filter** (videos from larger channels):

```json
{
  "tool": "get_youtube_videos",
  "arguments": {
    "search_terms": ["weight loss treatments"],
    "min_channel_subscribers": 100000,
    "limit": 20
  }
}
```

**Example without search terms** (browse top videos):

```json
{
  "tool": "get_youtube_videos",
  "arguments": {
    "iab_category": ["Sports"],
    "is_short": false,
    "exclude_kids_content": true,
    "limit": 25
  }
}
```

</details>

### get_youtube_channels

Searches YouTube channels by keyword in their title or description in Sightly's curated YouTube dataset. The results
have no audience or engagement data. Pass a `channel_id` to `get_youtube_creator_insights` for a full profile.

<details>
<summary>Parameters, response and examples</summary>

**Parameters**:

- `search_terms` (array, 0-3 terms, optional): Search terms for the channel title and description. Without search
  terms, the tool returns the channels with the most subscribers. Do not send `sort_by` together with `search_terms`.
- `start_date` (string, optional): Filters on the date of the channel's latest video. `YYYY-MM-DD` format, earliest
  `2005-02-14`. The same 180-day limit applies as for `get_youtube_videos`.
- `end_date` (string, optional): `YYYY-MM-DD` format, earliest `2005-02-14`
- `language` (array, optional): Language codes, such as `"en"` or `"es"` (max 5)
- `country` (array, optional): Uppercase ISO 3166-1 alpha-2 codes, such as `"US"` or `"GB"` (max 5)
- `exclude_kids_content` (boolean, optional): Exclude content for children when `true`
- `min_subscribers` (int, optional): Minimum subscriber count
- `min_views` (int, optional): Minimum total view count
- `min_video_count` (int, optional): Minimum number of videos on the channel
- `sort_by` (string, optional): Only valid without `search_terms`. `"size"` (default) sorts by subscriber count.
  `"recency"` puts recently active channels first.
- `limit` (int, optional): Results per search term (default: 10, max: 50)
- `include_total_statistics` (bool, optional, default `true`): Include the `aggregate_stats` block. Set `false` for
  sample records only, which is much faster.

**Returns**: Each channel in `sample_youtube_channels` includes `title`, `description`, `channel_id`, `url`,
`subscribers`, `video_count`, `total_views`, `latest_video_published`, `language`, `country` and `categories`.

**Example with search terms**:

```json
{
  "tool": "get_youtube_channels",
  "arguments": {
    "search_terms": ["cooking recipes"],
    "language": ["en"],
    "min_views": 1000000,
    "limit": 15
  }
}
```

**Example with a subscriber filter** (larger channels only):

```json
{
  "tool": "get_youtube_channels",
  "arguments": {
    "search_terms": ["personal finance"],
    "country": ["US"],
    "language": ["en"],
    "min_subscribers": 5000,
    "limit": 20
  }
}
```

**Example without search terms** (browse top channels):

```json
{
  "tool": "get_youtube_channels",
  "arguments": {
    "country": ["US"],
    "exclude_kids_content": true,
    "min_video_count": 50,
    "limit": 20
  }
}
```

</details>

### get_youtube_creator_insights

Finds and profiles YouTube creators, and tracks topic trends on YouTube, with Google's YouTube advertising data. Use it
to find creators, judge partnership fit, see who watches a channel, or follow a topic over time.

<details>
<summary>Parameters, response and examples</summary>

The tool has three creator modes. Send exactly one of `topic`, `channel_ids` or the audience filters:

| Mode             | Use when                             | Returns                                                         |
|------------------|--------------------------------------|-----------------------------------------------------------------|
| `topic`          | You want creators who cover a subject | Creators ranked by relevance to the topic                       |
| `channel_ids`    | You already know the channels         | Full profiles. Only this mode returns audience data and top videos |
| Audience filters | You want creators by who watches them | Creators whose viewers match the profile                        |

**Parameters**:

- `insight_type` (string, optional, default `"creators"`): `"creators"` finds or profiles creators. `"trends"` returns
  three years of monthly history for a topic, or what is trending for an audience.
- `topic` (string, optional): A subject in plain words, such as `"electric vehicles"` or `"Nike"`. The tool matches it
  to a Google Knowledge Graph entity and returns the match as `resolved_topic`.
- `channel_ids` (array, optional, max 50): YouTube channel IDs, such as `"UCX6OQ3DkcsbYNE6H8uQQuVA"`. Get IDs from
  `get_youtube_channels` first. The tool profiles only the first `limit` IDs (10 by default) and drops the rest
  silently. Not valid with `insight_type="trends"`.
- `audience_age_ranges` (array, optional, max 5): `18-24`, `25-34`, `35-44`, `45-54`, `55-64`, `65+`
- `audience_genders` (array, optional, max 5): `male`, `female`
- `audience_interests` (array, optional, max 5): Viewer interests in plain words, such as `"cooking"`. An interest
  without a Knowledge Graph match returns an error.
- `country` (string, optional, default `"us"`): ISO 3166-1 alpha-2 code, any case. All results are specific to this
  country.
- `limit` (int, optional): 15 by default for creator searches and 10 for channel profiles. Max 50 for profiles and 100
  otherwise. Trends return at most 5.
- `include_brand_sentiment` (bool, optional, default `false`): Only with `insight_type="trends"` and a brand topic.
  Returns up to 6 months of positive, neutral and negative view share, with summaries of what drove each. Based on
  video content only, never comments.
- `include_top_videos` (bool, optional, default `true`): Only for channel profiles. Set `false` to about halve the
  response size.

:::note Data sharing consent
Google shows some fields only when the creator consents. When `data_sharing_consent` is `false`, the fields
`engagement_rate`, the per-video averages, `languages` and `audience` are missing, not zero. About a quarter of
creators withhold consent.
:::

Google returns about a thousand creators per search, with no paging. `total_available` shows how many matched. Raise
`limit` to get more.

**Returns**:

- `country`: the country searched
- `resolved_topic`: the Knowledge Graph match for your topic, with `other_matches` for alternatives
- `total_available` and `returned`: how many results matched and how many came back
- `channels_not_found`: channel IDs that Google did not recognize
- `creators[]`: name, channel_id, handle, channel_created, country, languages, relevance, data_sharing_consent,
  metrics
- `profiles[]`: the creator fields, plus `channel_type`, `audience` (viewer share by age, gender, device and country),
  `content_topics` and up to 5 `top_videos`
- `trends[]`: name, trend direction, views, views_indexed, audience_share, change_percent, monthly `history` and
  `brand_sentiment`
- `metrics`: subscribers, views, videos, likes, comments, Shorts views and videos, engagement_rate, per-video averages,
  Shorts and live activity, and `partnership_opportunities`

**Reading trends**:

- Trend data lags by about two months.
- `change_percent` is a fraction, so `0.19` means +19%. At the top level it compares the latest month with three months
  earlier.
- `views_indexed` runs from 0 to 100 against the topic's own peak month. You cannot compare it across topics.
- `history` covers 36 months, newest first.
- `brand_sentiment` shares are proportions of views and add up to 1 per month.

**Example: find creators who cover a topic**

```json
{
  "tool": "get_youtube_creator_insights",
  "arguments": {
    "topic": "electric vehicles",
    "country": "us"
  }
}
```

**Example: profile known channels** (the only way to get audience demographics)

```json
{
  "tool": "get_youtube_creator_insights",
  "arguments": {
    "channel_ids": ["UCX6OQ3DkcsbYNE6H8uQQuVA"],
    "include_top_videos": true
  }
}
```

**Example: find creators by their audience**

```json
{
  "tool": "get_youtube_creator_insights",
  "arguments": {
    "audience_age_ranges": ["25-34", "35-44"],
    "audience_interests": ["sustainable fashion"],
    "country": "gb"
  }
}
```

**Example: brand sentiment on YouTube**

```json
{
  "tool": "get_youtube_creator_insights",
  "arguments": {
    "insight_type": "trends",
    "topic": "Nike",
    "include_brand_sentiment": true
  }
}
```

</details>

## Response structure

<details>
<summary>Output format, payloads, statistics and timelines</summary>

### Output format

Every tool returns one text block. Read the whole block.

- **Results found**: a short guide to the data, a blank line, then the payload. The payload is JSON for every tool
  except `get_brand_profile`, which returns plain text.
- **Nothing found**: a short message without JSON, such as `No News Articles found for: <terms>. Try broader search
  terms or expand the date range.` When at least one search term has results, the other terms return an empty
  `sample_*` list.
- **Invalid input**: a tool error that describes the problem, such as `sort_by` sent with `search_terms`.

### Search tool payloads

`get_trends`, `get_news_moments`, `get_social_media_narratives`, `get_news_articles`, `get_social_media_posts`,
`get_youtube_videos` and `get_youtube_channels` share one shape:

- `search_start_date` and `search_end_date`: the range the tool searched
- `search_results`: one entry per search term, or one entry without search terms. Each entry holds `search_term`,
  `aggregate_stats` and the list of sample records.

`aggregate_stats.total_matches` counts every matching record in the database. The `sample_*` list holds examples, up to
`limit`. Fields without a value are left out rather than returned as `null`.

### Aggregate statistics

The seven search tools return statistics for every record that matches each search term, not only the sample.

- `get_social_media_posts`: `total_matches`, `platform_distribution`, `top_themes_distribution`,
  `language_distribution`, `date_distribution`, `likes_stats`, `comments_stats`, `shares_stats`
- `get_news_articles`: `total_matches`, `top_publishers_distribution`, `top_categories_distribution`,
  `top_iab_categories_distribution`, `publisher_location_distribution`, `language_code_distribution`,
  `date_distribution`
- `get_youtube_videos`: `total_matches`, `language_distribution`, `country_distribution`, `category_distribution`,
  `views_distribution`, `likes_distribution`, `date_distribution`
- `get_youtube_channels`: `total_matches`, `language_distribution`, `country_distribution`,
  `subscriber_distribution`, `date_distribution`
- `get_social_media_narratives`: `total_matches`, `total_post_count`, `sentiment_distribution`,
  `platform_distribution`, `country_distribution`, `narrative_size_distribution`,
  `narratives_per_day_date_distribution`, `total_likes_stats`, `total_comments_stats`, `total_shares_stats`
- `get_news_moments`: `total_matches`, `total_article_count`, `moment_size_distribution`,
  `moments_per_day_date_distribution`
- `get_trends`: `total_matches`, `total_article_count`, `total_post_count`, `top_brands_distribution`,
  `top_people_distribution`, `trends_per_day_date_distribution`

Notes on reading them:

- **Date distributions** have up to 30 buckets. The server picks the interval, such as `1d`, `7d` or `1M`, so a
  `*_per_day_*` series is not always daily. Empty periods show as `count: 0`.
- **Cluster dates** count clusters, not their content. For article or post volume over time, use
  `get_news_articles` or `get_social_media_posts`.
- **Sentiment bands**: `sentiment_distribution` has three bands, while the `sentiment` filter has five. The
  distribution's `negative` band covers both `negative` and `very_negative`.
- **Value distributions** list only the most frequent values: 20 for post themes and narrative countries, 15 for
  article publishers and categories and video categories, and 10 for the rest.
- **Engagement stats** have `count`, `min`, `max`, `avg` and `sum`. `count` covers only records with a value, so
  compare it with `total_matches`.

### Timelines

`article_count_timeline` (trends and moments) and `post_count_timeline` (trends) show a record's volume over its life.
Records with 14 or fewer days of activity get one entry per day. Records with 15 to 90 days get 7-day entries. Longer
records get one entry per month.

### Example response

A `get_social_media_posts` response:

```json
{
  "search_start_date": "2026-05-01T00:00:00",
  "search_end_date": "2026-05-31T23:59:59",
  "search_results": [
    {
      "search_term": "AI",
      "aggregate_stats": {
        "total_matches": 15420,
        "platform_distribution": {"X": 8500, "Reddit": 4200, "TikTok": 2720},
        "top_themes_distribution": {"experience": 3200, "knowledge": 2800},
        "language_distribution": {"en": 12100, "es": 1450, "ja": 980},
        "date_distribution": {"interval": "1d", "buckets": [{"date": "2026-05-01T00:00:00", "count": 520}]},
        "likes_stats": {"count": 14200, "min": 0, "max": 84210, "avg": 312.5, "sum": 4437500},
        "comments_stats": {"count": 13980, "min": 0, "max": 9120, "avg": 27.4, "sum": 383052},
        "shares_stats": {"count": 1120, "min": 0, "max": 4300, "avg": 18.2, "sum": 20384}
      },
      "sample_social_media_posts": [
        {"text": "...", "platform": "X", "url": "...", "post_publish_date": "...", "likes": 1280, "comments": 64}
      ]
    }
  ]
}
```

</details>

## Common rules

### Dates

- `get_trends` and `get_social_media_narratives` use `YYYY-MM-DD`, earliest `2026-01-01`.
- `get_news_articles`, `get_news_moments` and `get_social_media_posts` use UTC `YYYY-MM-DDTHH:MM:SS`, earliest
  `2026-01-01T00:00:00`. Do not add a time zone offset. For a whole day, use `T00:00:00` to `T23:59:59`.
- `get_youtube_videos` and `get_youtube_channels` use `YYYY-MM-DD`, earliest `2005-02-14`. With statistics turned on,
  the range can be at most 180 days.
- Without a `start_date`, tools start at the earliest available date.

### Countries

Each tool expects its own country format:

| Tool                           | Parameter            | Format                                       |
|--------------------------------|----------------------|----------------------------------------------|
| `get_social_media_posts`       | `country`            | ISO 3166-1 alpha-2, any case                 |
| `get_social_media_narratives`  | `country`            | ISO 3166-1 alpha-2, any case                 |
| `get_news_articles`            | `publisher_location` | Full English country name, one value         |
| `get_tiktok_hashtags`          | `country`            | ISO 3166-1 alpha-2, uppercase                |
| `get_youtube_videos`           | `country`            | ISO 3166-1 alpha-2, **uppercase only**       |
| `get_youtube_channels`         | `country`            | ISO 3166-1 alpha-2, **uppercase only**       |
| `get_youtube_creator_insights` | `country`            | ISO 3166-1 alpha-2, any case (default `us`)  |

The UK's code is `gb` or `GB`, never `uk`. A `uk` value matches nothing, or returns an error on some tools.

`get_trends`, `get_news_moments`, `get_audience_targeting` and `get_brand_profile` have no country filter. See
[Market and language availability](#market-and-language-availability) for the markets we support.

### Search terms

- Send 0 to 3 terms per request. The server runs them in parallel.
- Keep complete concepts together: `["renewable energy policy"]`, not `["renewable", "energy", "policy"]`.
- Do not send `sort_by` together with `search_terms`. With search terms, the tool ranks results by relevance.
- Without search terms, tools sort by a default: trends, moments and narratives by size; articles and posts by publish
  date; TikTok hashtags by rank; YouTube videos by views; and YouTube channels by subscribers.

:::note Unstable Responses
MCP server responses may change over time, unlike traditional API responses. If your application needs stable
responses, ask the agent for a structured data response after it has called the tools.
:::
