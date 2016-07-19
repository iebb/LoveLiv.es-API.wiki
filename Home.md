Endpoint: https://sifcn.loveliv.es/api/

### /event_meta/[EVENT_ID=latest]/
	{
		"event_id": "51", /* Internal ID */
		"title": "\u7b2c\u4e94\u6b21 Medley Festival",
		"begin": {
			"time": "2016-06-20 15:00:00",
			"timestamp": 1466406000
		},
		"end": {
			"time": "2016-06-30 14:00:00",
			"timestamp": 1467266400
		},
		"tiers": {
			"tier1": {
				"rank": "2300",
				"pt": "99167"
			},
			"tier2": {
				"rank": "11500",
				"pt": "66636"
			}
		},
		"players": "160107", /* Ranking Board */
		"sr_players": "50193", /* pt above 1 Event SR */
		"type": "2" /* [Marathon, ScoreMatch, MedFes, ChaFes] */
	}
### /event_rewards/[EVENT_ID=latest]/
	{
		"ranking_rewards": [
			{
				"event_point_ranking_reward_id": "11",
				"event_id": "3",
				"rank_from": "1",
				"rank_to": "1000",
				"item_id": "95",
				"amount": "2",
				"item_category_id": "0"
			} /* ... */
		],
		"count_rewards": [
			{
				"event_point_count_reward_id": "69",
				"event_id": "3",
				"point_count": "8000",
				"item_id": "89",
				"amount": "1",
				"item_category_id": "0"
			}
		]
	}

## Reference:
|item_category_id|item|
|---|---|
|0|Card|
|1|勧誘チケット|
|2|友情pt|
|3|G|
|4|ラブカストーン|
|5|補助チケット|
|6|SR以上確定勧誘チケット|
|7|11連勧誘補助チケット|
|8|11連特待生勧誘チケット|
|9|SR以上確定勧誘チケット〜μ's〜|
|10|SR以上確定勧誘チケット〜Aqours〜|

