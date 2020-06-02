Destiny API typically returns nested list as response. For example, the end point `/{membershipType}/Profile/{destinyMembershipId}/` returns a nested list of the profiles of all of my three characters. Here is the output. Yep, it's complicated---That's the point!

```
<Bungie API /{membershipType}/Profile/{destinyMembershipId}/>
List of 6
 $ Response       :List of 1
  ..$ characters:List of 2
  .. ..$ data   :List of 3
  .. .. ..$ 2305843009283614166:List of 21
  .. .. .. ..$ membershipId            : chr "4611686018460891184"
  .. .. .. ..$ membershipType          : int 2
  .. .. .. ..$ characterId             : chr "2305843009283614166"
  .. .. .. ..$ dateLastPlayed          : chr "2020-05-30T10:43:16Z"
  .. .. .. ..$ minutesPlayedThisSession: chr "28"
  .. .. .. ..$ minutesPlayedTotal      : chr "93459"
  .. .. .. ..$ light                   : int 1005
  .. .. .. ..$ stats                   :List of 7
  .. .. .. .. ..$ 1935470627: int 1005
  .. .. .. .. ..$ 2996146975: int 47
  .. .. .. .. ..$ 392767087 : int 41
  .. .. .. .. ..$ 1943323491: int 30
  .. .. .. .. ..$ 1735777505: int 27
  .. .. .. .. ..$ 144602215 : int 43
  .. .. .. .. ..$ 4244567218: int 53
  .. .. .. ..$ raceHash                : num 2.8e+09
  .. .. .. ..$ genderHash              : num 3.11e+09
  .. .. .. ..$ classHash               : int 671679327
  .. .. .. ..$ raceType                : int 1
  .. .. .. ..$ classType               : int 1
  .. .. .. ..$ genderType              : int 0
  .. .. .. ..$ emblemPath              : chr "/common/destiny2_content/icons
/133adb28be146f75753ca1a17e7a2d9b.jpg"
  .. .. .. ..$ emblemBackgroundPath    : chr "/common/destiny2_content/icons
/409a7da2c8d9ae1eac181f2b5a47aff4.jpg"
  .. .. .. ..$ emblemHash              : num 4.19e+09
  .. .. .. ..$ emblemColor             :List of 4
  .. .. .. .. ..$ red  : int 8
  .. .. .. .. ..$ green: int 8
  .. .. .. .. ..$ blue : int 8
  .. .. .. .. ..$ alpha: int 255
  .. .. .. ..$ levelProgression        :List of 11
  .. .. .. .. ..$ progressionHash    : int 1716568313
  .. .. .. .. ..$ dailyProgress      : int 0
  .. .. .. .. ..$ dailyLimit         : int 0
  .. .. .. .. ..$ weeklyProgress     : int 0
  .. .. .. .. ..$ weeklyLimit        : int 0
  .. .. .. .. ..$ currentProgress    : int 0
  .. .. .. .. ..$ level              : int 50
  .. .. .. .. ..$ levelCap           : int 50
  .. .. .. .. ..$ stepIndex          : int 50
  .. .. .. .. ..$ progressToNextLevel: int 0
  .. .. .. .. ..$ nextLevelAt        : int 0
  .. .. .. ..$ baseCharacterLevel      : int 50
  .. .. .. ..$ percentToNextLevel      : num 0
  .. .. ..$ 2305843009452294491:List of 21
  .. .. .. ..$ membershipId            : chr "4611686018460891184"
  .. .. .. ..$ membershipType          : int 2
  .. .. .. ..$ characterId             : chr "2305843009452294491"
  .. .. .. ..$ dateLastPlayed          : chr "2020-05-02T09:26:20Z"
  .. .. .. ..$ minutesPlayedThisSession: chr "0"
  .. .. .. ..$ minutesPlayedTotal      : chr "1419"
  .. .. .. ..$ light                   : int 817
  .. .. .. ..$ stats                   :List of 7
  .. .. .. .. ..$ 1935470627: int 817
  .. .. .. .. ..$ 2996146975: int 21
  .. .. .. .. ..$ 392767087 : int 42
  .. .. .. .. ..$ 1943323491: int 49
  .. .. .. .. ..$ 1735777505: int 26
  .. .. .. .. ..$ 144602215 : int 35
  .. .. .. .. ..$ 4244567218: int 44
  .. .. .. ..$ raceHash                : num 3.89e+09
  .. .. .. ..$ genderHash              : num 2.2e+09
  .. .. .. ..$ classHash               : num 3.66e+09
  .. .. .. ..$ raceType                : int 0
  .. .. .. ..$ classType               : int 0
  .. .. .. ..$ genderType              : int 1
  .. .. .. ..$ emblemPath              : chr "/common/destiny2_content/icons
/ebca4d1e4a8c5c22897e5e07794278a9.jpg"
  .. .. .. ..$ emblemBackgroundPath    : chr "/common/destiny2_content/icons
/caed66337af9088f329aec861a16bb76.jpg"
  .. .. .. ..$ emblemHash              : int 1736897072
  .. .. .. ..$ emblemColor             :List of 4
  .. .. .. .. ..$ red  : int 0
  .. .. .. .. ..$ green: int 2
  .. .. .. .. ..$ blue : int 5
  .. .. .. .. ..$ alpha: int 255
  .. .. .. ..$ levelProgression        :List of 11
  .. .. .. .. ..$ progressionHash    : int 1716568313
  .. .. .. .. ..$ dailyProgress      : int 0
  .. .. .. .. ..$ dailyLimit         : int 0
  .. .. .. .. ..$ weeklyProgress     : int 0
  .. .. .. .. ..$ weeklyLimit        : int 0
  .. .. .. .. ..$ currentProgress    : int 0
  .. .. .. .. ..$ level              : int 50
  .. .. .. .. ..$ levelCap           : int 50
  .. .. .. .. ..$ stepIndex          : int 50
  .. .. .. .. ..$ progressToNextLevel: int 0
  .. .. .. .. ..$ nextLevelAt        : int 0
  .. .. .. ..$ baseCharacterLevel      : int 50
  .. .. .. ..$ percentToNextLevel      : num 0
  .. .. ..$ 2305843009612934251:List of 21
  .. .. .. ..$ membershipId            : chr "4611686018460891184"
  .. .. .. ..$ membershipType          : int 2
  .. .. .. ..$ characterId             : chr "2305843009612934251"
  .. .. .. ..$ dateLastPlayed          : chr "2020-05-30T10:14:17Z"
  .. .. .. ..$ minutesPlayedThisSession: chr "80"
  .. .. .. ..$ minutesPlayedTotal      : chr "14578"
  .. .. .. ..$ light                   : int 1000
  .. .. .. ..$ stats                   :List of 7
  .. .. .. .. ..$ 1935470627: int 1000
  .. .. .. .. ..$ 2996146975: int 98
  .. .. .. .. ..$ 392767087 : int 40
  .. .. .. .. ..$ 1943323491: int 100
  .. .. .. .. ..$ 1735777505: int 42
  .. .. .. .. ..$ 144602215 : int 33
  .. .. .. .. ..$ 4244567218: int 30
  .. .. .. ..$ raceHash                : num 3.89e+09
  .. .. .. ..$ genderHash              : num 2.2e+09
  .. .. .. ..$ classHash               : int 671679327
  .. .. .. ..$ raceType                : int 0
  .. .. .. ..$ classType               : int 1
  .. .. .. ..$ genderType              : int 1
  .. .. .. ..$ emblemPath              : chr "/common/destiny2_content/icons
/5dc023c8be5d682eae90be7f5d420f69.jpg"
  .. .. .. ..$ emblemBackgroundPath    : chr "/common/destiny2_content/icons
/e452c62485491a02fbc0e36f06d301d2.jpg"
  .. .. .. ..$ emblemHash              : int 1907674138
  .. .. .. ..$ emblemColor             :List of 4
  .. .. .. .. ..$ red  : int 15
  .. .. .. .. ..$ green: int 40
  .. .. .. .. ..$ blue : int 48
  .. .. .. .. ..$ alpha: int 255
  .. .. .. ..$ levelProgression        :List of 11
  .. .. .. .. ..$ progressionHash    : int 1716568313
  .. .. .. .. ..$ dailyProgress      : int 0
  .. .. .. .. ..$ dailyLimit         : int 0
  .. .. .. .. ..$ weeklyProgress     : int 0
  .. .. .. .. ..$ weeklyLimit        : int 0
  .. .. .. .. ..$ currentProgress    : int 0
  .. .. .. .. ..$ level              : int 50
  .. .. .. .. ..$ levelCap           : int 50
  .. .. .. .. ..$ stepIndex          : int 50
  .. .. .. .. ..$ progressToNextLevel: int 0
  .. .. .. .. ..$ nextLevelAt        : int 0
  .. .. .. ..$ baseCharacterLevel      : int 50
  .. .. .. ..$ percentToNextLevel      : num 0
  .. ..$ privacy: int 1
 $ ErrorCode      : int 1
 $ ThrottleSeconds: int 0
 $ ErrorStatus    : chr "Success"
 $ Message        : chr "Ok"
 $ MessageData    : Named list()
```

I wish to convert this nested list to data frame. So each column is one variable, such as `minutesPlayedTotal` and `level`. Of course, to distinguish between different characters, I rely on using the name of list.

# Use `purrr::pluck` to extract data from JSON

- Use `pluck` in simple list.
- Use `pluck` and `map` to extract multiple deeper elements at once.
- `pluck` multiple values: https://github.com/tidyverse/purrr/issues/562