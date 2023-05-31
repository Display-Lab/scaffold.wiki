## Installing Python
First, install [python V 3.10.12](https://www.python.org/downloads/release/python-31011/) - either using the windows store (managed by windows apps, harder to work with in my opinion) or from Python's website.

Verify that you have pip, which should come pre-installed with either method of python installation. Do this by using the command `where pip` and verifying that the filepath shows you `C:\...\Python310\Scripts\pip.exe`

## Installing Poetry
Now, we need to install poetry - a package manager for python. We can do this easily with a curl, which I recommend (so does poetry's documentation): 
- enter the string `curl -sSL https://install.python-poetry.org | py - `

Your command line should show a helpful message series welcoming you to Poetry (see below)


![image](https://github.com/Display-Lab/precision-feedback-pipeline/assets/133153871/93db07bc-8edc-4fc2-bd26-ed00f52650f0)


## Downloading pipeline (local copy)
Now, we need to download the codebase from github and store it locally. Easy!

Go to the precision feedback pipeline repo on GitHub, then hit the green code menu (looks like `<> Code v`) and download the whole repo as a zip file. Now just extract the zip file's contents in a place you can remember (or copy/paste somewhere). Know where you are dropping it, you will need that filepath going forward!
## Command line
Next, we need to get our directory in command line into that filepath. Use the cd command like so: `cd C:\...\precision-feedback-pipeline-main`

Next, enter `poetry install` in the command line and press enter.
- Alt: if this does not work for you, use a sneaky trick to force your command line to use python to install poetry with the command `py -m poetry install`

Now we can use poetry. Enter the string `poetry run uvicorn main:app --reload` (for errors, add the preface `py -m ...`)

You should see something like this:


![image](https://github.com/Display-Lab/precision-feedback-pipeline/assets/133153871/22429bdf-f5f8-4dd8-8925-f14f668ec5da)


Editor's note: haven't been able to complete the above step without getting kicked out with an error about "URLs not being permitted to have hostname components".

## Postman
Now we can get into using postman. Download and install postman from their website.

Next, send a POST request to the ip `127.0.0.1:8000/createprecisionfeedback/` 

NOTE: we also need to have details present in `input_message.json`[<sub>github</sub>](https://github.com/Display-Lab/precision-feedback-pipeline/blob/9377968b953fa480eb36a3a5b57577aa9557fd22/input_message.json) by using the postman app.

NOTE 2: the IP you use above is just the default that uvicorn (part of poetry) has specified (default server is 127.0.0.1:8000). You can change the IP with the commands `...poetry run uvicorn main:app --host [127.X.X.X] --port [XXXX] --reload`