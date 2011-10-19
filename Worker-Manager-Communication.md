Workers will communicate with the manager via the website using json.

get requests
============

Workers need to request the following information:

api_get_task
------------

The worker will request a task.

    // get request
    http://aichallenge.org/api_get_task.php?api_key=<string>

A task can be one of the following:

### Compilation Task

    // json response
    { 'task': 'compile',
      'submission_id': <number> }

The worker should then proceed to download the submission using api_get_submission.php and compile it using the compile_anything.py script.  It should return the success or failure of the compile using api_compile_result.

### Game Task

    // json response
    { 'task': 'game',
      'matchup_id': <number>,
      'options': <string>,
      'map_url': <string>,
      'players': [<number>, <number>] // list of submission_id's    
    }

The worker should then proceed to download the map and submissions, run the game and send the results back to the manager using api_record_game.php.  *Note:* programming language types will not be passed to the worker.  The worker will always detect the language.  It will only report a language name, which is a string.


api_get_submission
------------------

    // get request
    http://aichallenge.org/api_get_submission.php?api_key=<string>&submission_id=<number>

    // get response
    Content-type: application/x-compressed

To ensure the file was downloaded entirely, the worker should issue a second request for the hash of the file and compare it with the results of submission_hash.py.

    // get request
    http://aichallenge.org/api_get_submission_hash.php?api_key=<string>&submission_id=<number>

    // get response
    { 'hash': <string> } // hash of submission using submission_hash.py

map_files
---------

Maps do not need an api_key to access and will be available at:

    http://aichallenge.org/maps/<string>

Post Requests
=============

Upon post requests by the worker, the manager should return the md5 hash of the data passed to inform the worker that it received all of the data.  If the hash is different, the worker should resend the request.  The post_id sent by the worker should be a unique number for the life of the worker, so that the server can ignore duplicate posts if sent.

api_compile_result
------------------

    // post request
    http://aichallenge.org/api_compile_result.php?api_key=<string>
    { 'post_id': <number>,
      'submission_id': <number>,
      'status_id': <number>,
      'language': <string> }

    // post response
    { 'hash': <string> } // hash of full json string sent to server

api_record_game
---------------

After completing a game, the worker will pass the following info to the manager:

    // post request
    http://aichallenge.org/api_game_result.php?api_key=<string>
    { 'post_id': <number>,
      'matchup_id': <number>,
      'player_info': [ { 'errors': <string>,   // invalid, unparsable, etc...
                         'stderr': <string>,   // first 1024 characters only
                         'valid': <boolean> }, 
                       {} ],                   // additional players
      'rank': [<number>,<number>],
      'scores': [<number>,<number>],
      'replay': <string> }

    // post response
    { 'md5_hash': <string> }

If there is an error setting up or running the game, the worker will pass the following:

    // post request
    http://aichallenge.org/api_game_result.php?api_key=<string>
    { 'post_id': <number>,
      'matchup_id': <number>,
      'error': <string> }

    // post response
    { 'hash': <string> }

The server can then reassign the game to a different worker, or notify the admins if something needs to be fixed.