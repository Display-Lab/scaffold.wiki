# Starting the Server
1. Open the command prompt: hit the windows key, type `cmd`, then hit `Enter`
2. Change directories to your pipeline main folder. Example:
> cd C:\Users\YamiYugi\.PythonStuff\performance-feedback-pipeline-main
3. Have uvicorn via poetry open up a local server. Type `poetry run uvicorn main:app --reload`
4. Wait for startup to complete without any errors. Dance if you would like.
# Running Postman
1. Open postman and navigate to `My Workspaces`
2. Open up your pipeline testing request template ([see here](https://github.com/Display-Lab/precision-feedback-pipeline/wiki/Setting-Up-Local-Pipeline-Testing---Windows-OS#setting-up-a-pipeline-testing-workspace) if you don't have one setup)
3. Check your debug settings (in the request body) to ensure you have it as you would like (yes vs. no)
4. Click the `Send` button to send a POST request to your now-running uvicorn server.
5. Check the response body section for the correct message based on your input_message.json specifications

You are now ready to test the pipeline! If you are editing the codebase on your machine in a text editor, make sure you have the uvicorn running with the auto-reload setting. You can use `cls` to clear text from your command prompt, and `Ctrl`+`C` to force quit uvicorn's hosting process.
