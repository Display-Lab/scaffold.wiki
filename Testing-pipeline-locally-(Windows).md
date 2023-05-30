First, install python V 3.10.12 - either using the windows store (managed by windows apps, harder to work with in my opinion) or from Python's site.

Verify that you have PIP, by going into the python interpreter by entering `python.exe` or `python` or `py`, then entering the string `help(pip)`

Now, we need to install poetry - a package manager for python. We can do this easily with a curl, which I recommend (so does poetry's documentation): 
- enter the string `curl -sSL https://install.python-poetry.org | py - `

Your command line should show a helpful message series welcoming you to Poetry (see below). All set!
![image](https://github.com/Display-Lab/precision-feedback-pipeline/assets/133153871/93db07bc-8edc-4fc2-bd26-ed00f52650f0)

Now, we need to download the codebase from github and store it locally. Make sure to install and extract the zip file in a filepath you can remember!

Next, we need to get our directory in command line into that filepath. Use the cd command like so: `cd users\...\precision-feedback-pipeline-main`

Next, enter `poetry install` in the command line and press enter.
Now we can use poetry. Enter the string `poetry run uvicorn main:app --reload`

-------