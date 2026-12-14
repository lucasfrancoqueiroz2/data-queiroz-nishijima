# data-queiroz-nishijima
Dataset on films and their respective box office performance, containing aggregated statistical analyses, sentiment analysis, and social media engagement.

## Dataset
The dataset is available in [data_queiroz_nishijima_rev.xlsx](data_queiroz_nishijima_rev.xlsx) (`Sheet1`).

### Data Dictionary

| Column | Field | Description |
| --- | --- | --- |
| A | `A` | 0-based row index |
| B | `file` | Source JSON Lines (`.jl`) filename containing the film's tweets for that day |
| C | `id` | Box Office Mojo film identifier |
| D | `full_date` | Observation date (Excel serial date format) |
| E | `year` | Observation year |
| F | `month` | Observation month (1–12) |
| G | `day` | Observation day of the month (1–31) |
| H | `day_name` | Observation day of the week (e.g., Friday, Saturday) |
| I | `day_index` | Temporal index relative to the US release date (`-14` to `14`, with `0` as the release date) |
| J | `dummy_release_date` | Binary indicator equal to `1` on the US release date (`day_index = 0`) and `0` otherwise |
| K | `distributor` | Film distributor (Box Office Mojo) |
| L | `opening_theaters` | Number of theaters screening the film on opening day (Box Office Mojo; ~4% missing values imputed with the median in modeling) |
| M | `mpaa` | MPAA content rating (e.g., `PG`, `PG-13`, `R`) |
| N | `running_time` | Film runtime in seconds (converted from hours/minutes) |
| O | `genres` | List of film genres (Box Office Mojo) |
| P | `War` | Binary genre indicator (`1` if War, `0` otherwise) |
| Q | `Comedy` | Binary genre indicator (`1` if Comedy, `0` otherwise) |
| R | `Crime` | Binary genre indicator (`1` if Crime, `0` otherwise) |
| S | `Fantasy` | Binary genre indicator (`1` if Fantasy, `0` otherwise) |
| T | `Western` | Binary genre indicator (`1` if Western, `0` otherwise) |
| U | `Musical` | Binary genre indicator (`1` if Musical, `0` otherwise) |
| V | `Drama` | Binary genre indicator (`1` if Drama, `0` otherwise) |
| W | `Family` | Binary genre indicator (`1` if Family, `0` otherwise) |
| X | `Music` | Binary genre indicator (`1` if Music, `0` otherwise) |
| Y | `Documentary` | Binary genre indicator (`1` if Documentary, `0` otherwise) |
| Z | `Action` | Binary genre indicator (`1` if Action, `0` otherwise) |
| AA | `Adventure` | Binary genre indicator (`1` if Adventure, `0` otherwise) |
| AB | `Animation` | Binary genre indicator (`1` if Animation, `0` otherwise) |
| AC | `Horror` | Binary genre indicator (`1` if Horror, `0` otherwise) |
| AD | `History` | Binary genre indicator (`1` if History, `0` otherwise) |
| AE | `Thriller` | Binary genre indicator (`1` if Thriller, `0` otherwise) |
| AF | `Biography` | Binary genre indicator (`1` if Biography, `0` otherwise) |
| AG | `Sport` | Binary genre indicator (`1` if Sport, `0` otherwise) |
| AH | `SciFi` | Binary genre indicator (`1` if Sci-Fi, `0` otherwise) |
| AI | `Romance` | Binary genre indicator (`1` if Romance, `0` otherwise) |
| AJ | `Mystery` | Binary genre indicator (`1` if Mystery, `0` otherwise) |
| AK | `in_release` | Total days in theatrical release (Box Office Mojo) |
| AL | `widest_release` | Maximum number of theaters screening the film (Box Office Mojo) |
| AM | `daily_gross` | Daily box office revenue in USD (Box Office Mojo; `0` before release, when not in release, or when unavailable; weekly figures assigned to the first day of the week) |
| AN | `concurrancy_rank` | Film's daily ordinal box office revenue rank among films in release (Box Office Mojo) |
| AO | `is_fresh_top` | Daily count of positive (`Fresh`) Rotten Tomatoes reviews by `Top` critics |
| AP | `is_rotten_top` | Daily count of negative (`Rotten`) Rotten Tomatoes reviews by `Top` critics |
| AQ | `is_fresh_not_top` | Daily count of positive (`Fresh`) Rotten Tomatoes reviews by non-`Top` critics |
| AR | `is_rotten_not_top` | Daily count of negative (`Rotten`) Rotten Tomatoes reviews by non-`Top` critics |
| AS | `audience_score` | Rotten Tomatoes Audience Score (0–100; excluded from models) |
| AT | `tomatometer_score` | Rotten Tomatoes Tomatometer Score (0–100) |
| AU | `sentiment_score_sum` | Daily sum of tweet sentiment scores (0–1 scale from SmallBERT + sigmoid, where 0 is most negative and 1 is most positive) |
| AV | `sentiment_score_average` | Daily mean of tweet sentiment scores (0–1 scale) |
| AW | `retweet_sum` | Daily sum of retweets across all tweets for the film |
| AX | `retweet_avg` | Daily mean number of retweets per tweet for the film |
| AY | `likes_sum` | Daily sum of likes across all tweets for the film |
| AZ | `likes_avg` | Daily mean number of likes per tweet for the film |
| BA | `reply_sum` | Daily sum of replies across all tweets for the film |
| BB | `reply_avg` | Daily mean number of replies per tweet for the film |
| BC | `nr_tweets` | Daily total number of tweets collected for the film |
| BD | `sentiment_score_sum_verified` | Daily sum of tweet sentiment scores from verified Twitter accounts |
| BE | `sentiment_score_average_verified` | Daily mean of tweet sentiment scores from verified Twitter accounts |
| BF | `retweet_sum_verified` | Daily sum of retweets on tweets from verified Twitter accounts |
| BG | `retweet_avg_verified` | Daily mean retweets per tweet from verified Twitter accounts |
| BH | `likes_sum_verified` | Daily sum of likes on tweets from verified Twitter accounts |
| BI | `likes_avg_verified` | Daily mean likes per tweet from verified Twitter accounts |
| BJ | `reply_sum_verified` | Daily sum of replies on tweets from verified Twitter accounts |
| BK | `reply_avg_verified` | Daily mean replies per tweet from verified Twitter accounts |
| BL | `nr_tweets_verified` | Daily number of tweets from verified Twitter accounts |
| BM | `sentiment_score_sum_not_verified` | Daily sum of tweet sentiment scores from non-verified Twitter accounts |
| BN | `sentiment_score_average_not_veri` | Daily mean of tweet sentiment scores from non-verified Twitter accounts |
| BO | `retweet_sum_not_verified` | Daily sum of retweets on tweets from non-verified Twitter accounts |
| BP | `retweet_avg_not_verified` | Daily mean retweets per tweet from non-verified Twitter accounts |
| BQ | `likes_sum_not_verified` | Daily sum of likes on tweets from non-verified Twitter accounts |
| BR | `likes_avg_not_verified` | Daily mean likes per tweet from non-verified Twitter accounts |
| BS | `reply_sum_not_verified` | Daily sum of replies on tweets from non-verified Twitter accounts |
| BT | `reply_avg_not_verified` | Daily mean replies per tweet from non-verified Twitter accounts |
| BU | `nr_tweets_not_verified` | Daily number of tweets from non-verified Twitter accounts |
| BV | `name` | Film title |
| BW | `id_cod` | Film identifier code used as the panel unit ID in fixed-effects regressions |
| BX | `ldaily_gross_def` | Natural logarithm (`ln(1 + x)`) of inflation-adjusted daily box office revenue (deflated by US CPI); model target variable |
| BY | `lbudget_def` | Natural logarithm of inflation-adjusted production budget (deflated by US CPI; missing for ~35% of films) |
| BZ | `lopening_theaters` | Natural logarithm (`ln(1 + x)`) of `opening_theaters` |
| CA | `lrunning_time` | Natural logarithm (`ln(1 + x)`) of `running_time` in seconds |
| CB | `lretweet_avg` | Natural logarithm (`ln(1 + x)`) of `retweet_avg` |
| CC | `llikes_avg` | Natural logarithm (`ln(1 + x)`) of `likes_avg` |
| CD | `lreply_avg` | Natural logarithm (`ln(1 + x)`) of `reply_avg` |
| CE | `lretweet_sum` | Natural logarithm (`ln(1 + x)`) of `retweet_sum` |
| CF | `llikes_sum` | Natural logarithm (`ln(1 + x)`) of `likes_sum` |
| CG | `lreply_sum` | Natural logarithm (`ln(1 + x)`) of `reply_sum` |
| CH | `lis_fresh` | Natural logarithm (`ln(1 + x)`) of total daily positive (`Fresh`) Rotten Tomatoes reviews |
| CI | `lis_rotten` | Natural logarithm (`ln(1 + x)`) of total daily negative (`Rotten`) Rotten Tomatoes reviews |
| CJ | `day_week` | Observation day of the week (used for day-of-week dummy variables) |
