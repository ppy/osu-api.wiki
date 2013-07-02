#osu!api


## https://osu.ppy.sh/api/

## Api Version: 1.0

###Overview

The osu! API is intended to allow the creation of third-party awesomeness. It is still in its infancy and primarily been written based on requests of users. If you have any additions you would like to see in the API, please file issues in this GitHub repository. Including a use case will help speed up implementation – if I see that it is going to be used for something cool I will be more likely to add it immediately.

###Terms of Use

Use the API for good. Don't overdo it. If in doubt, ask before (ab)using :). _this section may expand as necessary_.

###Requesting Access

You may request an API key from https://osu.ppy.sh/p/api.

## Beatmap

### /api/get_beatmaps.php

##### Overview
Retrieve general beatmap information. Currently limited to ranked beatmaps.

###### URL
    /api/get_beatmaps.php
###### Parameters
- **k** - api key **(required)**.
- **since** - return all new beatmaps since this date.
- **s** - specify a beatmapset_id to return metadata from.

###### Response

A JSON list containing all beatmaps (one per difficulty) matching criteria.

	[{
		"approved" : "1",                          // 1 = ranked, 2 = approved
	    "approved_date" : "2013-07-02 01:01:12", // date ranked, UTC+8 for now
	    "artist" : "Artist Name",
	    "beatmap_id" : "252002",                 // beatmap_id is per difficulty
	    "beatmapset_id" : "93398",               // beatmapset_id groups difficulties into a set
	    "bpm" : "196",
	    "creator" : "RikiH_",
	    "difficultyrating" : "4.79106",          // out of a possible 5
	    "hit_length" : "113",                    // seconds from first note to last note not including breaks
	    "source" : "BMS",
	    "title" : "Luxion",
	    "total_length" : "145",	                  // seconds from first note to last note including breaks
	    "version" : "Overkill"
	}]


## User

### /api/get_user.php

##### Overview
Retrieve general user information. Currently limited to users which are not banned.

###### URL
    /api/get_user.php
###### Parameters
- **k** - api key **(required)**.
- **u** - specify a user_id or an username to return metadata from.

###### Response

A JSON list containing user information. Banned users return an empty JSON list ([]).

	[{
		"user_id" : "1",
	    "username" : "User name",
	    "count300" : "1337",                     // Total amount for all ranked and approved beatmaps played
	    "count100 : "123",                       // Total amount for all ranked and approved beatmaps played
	    "count50" : "69",                        // Total amount for all ranked and approved beatmaps played
	    "playcount" : "42",                      // Only counts ranked and approved beatmaps
	    "ranked_score" : "666666",               // Counts the best individual score on each ranked and approved beatmaps
	    "total_score" : "999999998",               // Counts every score on ranked and approved beatmaps
	    "pp_rank" : "2442",
	    "level" : "50.5050",
	    "pp_raw" : "3113",
	    "accuracy" : "98.1234",
	    "country" : "DE"
	}]