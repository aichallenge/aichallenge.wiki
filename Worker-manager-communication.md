Workers will communicate with the manager via the website using json.

Workers need to request the following information:

api_get_matchup

api_get_submission

Workers will report back to the manager with the following information:

**api_record_game**, after completing a game, the worker will pass the following info to the manager:

    { 'game_id': <number>,
      'player_info': [ { 'errors': <string>,   // invalid, unparsable, etc...
                         'stderr': <string>,   // first 1024 characters only
                         'valid': <boolean> }, 
                       {} ],                   // additional players
      'rank': [<number>,<number>],
      'scores': [<number>,<number>],
      'replay': <string> }

the manager should return the md5 hash of the data passed to ensure it received all of the data:

    { 'md5_hash': <string> }