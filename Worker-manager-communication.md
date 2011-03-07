Workers will communicate with the manager via the website using json.

Upon post request by the worker, the manager should return the md5 hash of the data passed to ensure it received all of the data.

Workers need to request the following information:

api_get_task
------------

A task can be one of the following:

### Compilation Task

    // get request
    http://ai-contest.com/api_get_task.php?api_key=<string>

    // json response
    { 'task': 'compile',
      'submission_id': <number> }

The worker should then proceed to download the submission using api_get_submission.php and compile it using the compile_anything.py script.  It should return the success or failure of the compile.

    // post request
    http://ai-contest.com/api_compile_result.php?api_key=<string>
    { 'submission_id': <number>,
      'status_id': <number> }

    // post response
    { 'md5hash': <string> } // hash of full json string sent to server


api_get_submission
------------------

Workers will report back to the manager with the following information:

api_record_game
---------------

after completing a game, the worker will pass the following info to the manager:

    // post request
    http://ai-contest.com/api_game_result.php?api_key=<string>
    { 'game_id': <number>,
      'player_info': [ { 'errors': <string>,   // invalid, unparsable, etc...
                         'stderr': <string>,   // first 1024 characters only
                         'valid': <boolean> }, 
                       {} ],                   // additional players
      'rank': [<number>,<number>],
      'scores': [<number>,<number>],
      'replay': <string> }

    // post response
    { 'md5_hash': <string> }