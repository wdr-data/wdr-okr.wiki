# Database Tables

## Instagram

**Okr Insta**
| name | type | description |
| -------- | -------- | -------- |
| Id     | int     |     |
| Name | string | Instagram account name|
| Quintly Profile ID | int | |


**Okr Instacollaboration**
| name | type | description |
|------|------|--------|
|Id | int | |
|Influencer | name | Account-Name|
|Followers | int | # Follower of Influencer|
|Insta Id | int | Okr Insta ID|
|Time | date | Date of collaboration |
|Description | str | Description of collaboration |


**Okr Instapost**
|name | type | description |
|-----|------|-----|
|Id|int||
|Insta ID | int | Okr Insta Id|
|External Id | str | Instragram Id of post |
|Link | str | Link to post |
|Message | str | Message of post |
|Post Type | Enum | _Video, Image_ or _Carousel_|
|Time | date | Date of post |
|Impressions | int | |
|Comments | int || 
|Likes| int | |
|Reach | int | |

**Okr Instastory**
|name | type | description |
|-----|------|-----|
|Id|int||
|Insta ID | int | Okr Insta Id|
|External Id | str | Instragram Id of Story |
|Link | str | Link to Story |
|Caption | str | |
|Story Type | Enum | _Video, Story_ or _Photo_|
|Time | date | Date of post |
|Impressions | int | |
|Replies | int || 
|Exits| int | |
|Reach | int | |

**Okr Instainsight**
|name | type | description |
|-----|------|-----|
|Id|int||
|Insta ID | int | Okr Insta Id|
|Interval | Enum | _daily, weekly_ or _monthly_|
|Time | date | Date of post |
|Impressions | int | |
|Email Contacts Day | int | Send Email Button clicks| 
|Followers| int | Total followers  |
|Followers Change| int | diffenrenz since last time|
|Reach | int | Total reach in time |
|Posts Change|int| # new posts in time|
|Text Message Clicks Day | int | Send direct Message Button clicks |