#osu!api

## https://osu.ppy.sh/api/

## Api Version: 1.0

###Overview

The osu! API is intended to allow the creation of third-party awesomeness. It is still in its infancy and primarily been written based on requests of users. If you have any additions you would like to see in the API, please file issues in this GitHub repository. Including a use case will help speed up implementation – if I see that it is going to be used for something cool I will be more likely to add it immediately.

###Terms of Use

Use the API for good. Don't overdo it. If in doubt, ask before (ab)using :). _this section may expand as necessary_.

Current rate limit is set at an insanely high 1200 requests per minute, with burst capability of up to 200 beyond that. If you require more, you probably fall into the above category of abuse. If you are doing more than 60 requests a minute, you should probably give [peppy](mailto:pe@ppy.sh) a yell.

###Requesting Access

You may request an API key from https://osu.ppy.sh/p/api.

## Beatmap

### /api/get_beatmaps

##### Overview
Retrieve general beatmap information.

###### URL
    /api/get_beatmaps
###### Parameters
- **k** - api key **(required)**.
- **since** - return all beatmaps ranked since this date; must be a MySQL date.
- **s** - specify a beatmapset_id to return metadata from.
- **b** - specify a beatmap_id to return metadata from.
- **u** - specify a user_id to return metadata from.

###### Response

A JSON list containing all beatmaps (one per difficulty) matching criteria.

	[{
		"approved"         : "1",                   // 1 = ranked, 2 = approved, 0 = pending, -1 = WIP, -2 = graveyard
		"approved_date"    : "2013-07-02 01:01:12", // date ranked, UTC+8 for now
		"artist"           : "Artist Name",
		"beatmap_id"       : "252002",              // beatmap_id is per difficulty
		"beatmapset_id"    : "93398",               // beatmapset_id groups difficulties into a set
		"bpm"              : "196",
		"creator"          : "RikiH_",
		"difficultyrating" : "4.79106",             // out of a possible 5
		"hit_length"       : "113",                 // seconds from first note to last note not including breaks
		"source"           : "BMS",
		"title"            : "Luxion",
		"total_length"     : "145",                 // seconds from first note to last note including breaks
		"version"          : "Overkill"
		"mode"             : "0"                    // game mode
	}, { ... }, ...]


## User

### /api/get_user

##### Overview
Retrieve general user information.

###### URL
    /api/get_user
###### Parameters
- **k** - api key **(required)**.
- **u** - specify a user_id or a username to return metadata from.
- **m** - mode (0 = osu!, 1 = Taiko, 2 = CtB, 3 = osu!mania). Equals to 0 if not defined.
- Adding `type=string` or `type=id` to the query parameter will force to look the **u** parameter either as a string or a user ID number. (See [issue #21](https://github.com/peppy/osu-api/issues/21) for details).

###### Response

A JSON list containing user information.

	[{
		"user_id"      : "1",
		"username"     : "User name",
		"count300"     : "1337",      // Total amount for all ranked and approved beatmaps played
		"count100      : "123",       // Total amount for all ranked and approved beatmaps played
		"count50"      : "69",        // Total amount for all ranked and approved beatmaps played
		"playcount"    : "42",        // Only counts ranked and approved beatmaps
		"ranked_score" : "666666",    // Counts the best individual score on each ranked and approved beatmaps
		"total_score"  : "999999998", // Counts every score on ranked and approved beatmaps
		"pp_rank"      : "2442",
		"level"        : "50.5050",
		"pp_raw"       : "3113",
		"accuracy"     : "98.1234",
		"country"      : "DE"
		"events"       : [{           // Contains the five latest events for this user
			"display_html":"<img src='\/images\/A_small.png'\/>...",
			"beatmap_id":"222342",
			"beatmapset_id":"54851",
			"date":"2013-07-07 22:34:04",
			"epicfactor":"1"      // How "epic" this event is (between 1 and 32)
		}, { ... }, ...]
	}]



## Scores

### /api/get_scores

##### Overview
Retrieve information about the top 50 scores of a specified beatmap.

###### URL
    /api/get_scores
###### Parameters
- **k** - api key **(required)**.
- **b** - specify a beatmap_id to return score information from.
- **m** - mode (0 = osu!, 1 = Taiko, 2 = CtB, 3 = osu!mania). Equals to 0 if not defined.

###### Response

A JSON list containing the top 50 scores of the specified beatmap.

	[{
		"score"        : "1234567",
		"username"     : "User name",
		"count300"     : "300",
		"count100      : "50",
		"count50"      : "10",
		"countmiss"    : "1",
		"maxcombo"     : "321",
		"countkatu"    : "10",
		"countgeki"    : "50",
		"perfect"      : "0",          // 1 = maximum combo of map reached, 0 otherwise
		"enabled_mods" : "76",         // bitwise flag representation of mods used. see reference
		"user_id"      : "1",
		"date"         : "2013-06-22 9:11:16",
		"rank"         : "SH"
	}, { ... }, ...]

###Reference

####Mods
Bitwise enum representing a combination of enabled mods.

    enum Mods
    {
        None           = 0,
        NoFail         = 1,
        Easy           = 2,
        //NoVideo      = 4,
        Hidden         = 8,
        HardRock       = 16,
        SuddenDeath    = 32,
        DoubleTime     = 64,
        Relax          = 128,
        HalfTime       = 256,
        Nightcore      = 512,
        Flashlight     = 1024,
        Autoplay       = 2048,
        SpunOut        = 4096,
        Relax2         = 8192,
        Perfect        = 16384,
        Key4           = 32768,
        Key5           = 65536,
        Key6           = 131072,
        Key7           = 262144,
        Key8           = 524288,
        keyMod         = Key4 | Key5 | Key6 | Key7 | Key8,
        FadeIn         = 1048576,
        Random         = 2097152,
        LastMod        = 4194304,
        FreeModAllowed = NoFail | Easy | Hidden | HardRock | SuddenDeath | Flashlight | FadeIn | Relax | Relax2 | SpunOut | keyMod
    }