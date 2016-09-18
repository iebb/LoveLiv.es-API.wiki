# 预测线 API v2

API v2: `http://predict.loveliv.es/api/json`

	{
		"timestamp": 1474220229,  /* UNIX 时间戳 */
		"timeago": 29, /* 预测和现在所间隔时间，一般不超过 60 */
		"tiers": {
			"T1": 2300,
			"T2": 11500,
			"T3": 23000
		}, /* 档位列表 */
		"predictions": {
			"2300" : {"predict": 28273, "current": 10403},
			"11500": {"predict": 15299, "current": 4896 },
			"23000": {"predict": 8162,  "current": 2903 }
		}, /* 预测 */
		"event_info": {
			"event_id": 58,
			"type": 0,
			"title": "Loving you\uff01",
			"begin": "2016-09-14 15:00:00",
			"end": "2016-09-23 14:00:00"
		}, /* 活动信息 */
		"event_rewards": {
			"point_count_sr": [
				{"pt"  : 11000, "unit_number": 695}
			],
			"point_tier_sr": [
				{"rank":  2300, "unit_number": 695},
				{"rank": 11500, "unit_number": 695}
			]
		} /* 活动奖励 */
	}