Workers will communicate with the manager via the website using json.

Workers need to request the following information:

api_get_matchup

api_get_submission

Workers will report back to the manager with the following information:

api_record_game, after completing a game, the worker will pass the following info to the manager:

    { 'game_id': <game_id:number>,
      'player_info': [ { 'errors': <engine_errors:string>, # invalid, unparsable, ect...
                         'stderr': <bot_stderr:string>,    # first 1024 characters only
                         'valid': <flag:boolean> }, 
                       {} # additional players ],
      'rank': [2,0,1,3],
      'scores': [38,12,21,72] }

