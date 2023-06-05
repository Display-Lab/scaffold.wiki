# First-time Setup
## Installing Python
First, we need to install python locally. Open up [python V 3.10.12](https://www.python.org/downloads/release/python-31011/) and download the x86 installer executable. Run it from your downloads folder and you hsould be all set.

We now need to verify `pip` was installed with your python download. Open up a command prompt window by hitting the windows key, typing `cmd` and hitting `Enter`.

Type `where pip` into your command window, then hit `Enter`. The filepath returned should be something like `C:\...\Python310\Scripts\pip.exe`

## Installing Poetry
Now, we need to install poetry. Use a cURL command in your command prompt to do this lightning fast: In your command prompt, enter:

> curl -sSL https://install.python-poetry.org | py - `

This will install poetry to the filepath where python was installed, and is easily reverted by the command prompt itself!

Your command line should show the following:


![image](https://github.com/Display-Lab/precision-feedback-pipeline/assets/133153871/93db07bc-8edc-4fc2-bd26-ed00f52650f0)

## Downloading pipeline (local copy)
Now, we need to download the codebase from github and store it locally.

1. Go to the [precision feedback pipeline repo](https://github.com/Display-Lab/precision-feedback-pipeline/tree/main), then hit the green code menu (looks like `<> Code v`) and download the whole repo as a zip file. 
2. Extract the zip file's contents in a place you can remember (or copy/paste somewhere). 
*!! Know where you are dropping it, you will need that filepath going forward !!*
## Install windows patch
Next, we need to download and override the `main.py` file that comes in the pipeline with an altered one for local testing on windows machines. Mack has a copy of the windows `main.py` file, or the changes can be found [here](https://github.com/Display-Lab/precision-feedback-pipeline/issues/38) in the github issues section - see the last comment to know what code needs to be changed. 

Once you have the patched `main.py` file, go in file explorer to the `precision-feedback-pipeline-main` folder, and rename the existing `main.py` file to something like `old_main.py`. Paste in your patched file, making sure it is named or renamed to `main.py` and you should be all set. 

## Command line
Next, we need to get our directory in command line into that filepath. Use the cd command to get into your directory where you dropped in the pipeline files:
> cd C:\...\precision-feedback-pipeline-main

Next, enter `poetry install` in the command line and press enter. This should just say that there is nothing to update (assuming the cURL install went well).

<sup>if this does not work, try the command `py -m poetry install`</sup>

Now we can use poetry. We'll be using a part of the poetry distro called uvicorn to operate a local server to bounce emails off of. The main command you need to know is:
> poetry run uvicorn main:app --reload

You should see something like this:


![image](https://github.com/Display-Lab/precision-feedback-pipeline/assets/133153871/22429bdf-f5f8-4dd8-8925-f14f668ec5da)

# Postman
## Install Postman
Now we can get into using postman. Download and install postman from their [website](https://www.postman.com/downloads/)

This step should be easy to get through, just let the installer do it's thing, or use the web app.

## Setting up a pipeline testing workspace
Here we will setup a little workspace that you can use repeatedly for testing the pipeline on your own machine. 
1. Open Postman
2. Go to the **workspaces** tab, which should open up to "my workspace"
3. Click on the **"New" button in the top-left corner** of the Postman window. Click **HTTP** to start a new HTTP request. This will create a new request tab and open it up for you.
4. In the new request tab, you'll see a dropdown menu next to the **request URL** field. Click the arrow next to **GET** and select **POST** from the dropdown menu to set the request method to `POST`.
5. In the request URL field, **enter the IP address** to which you want to send the POST request. We use  `127.0.0.1:8000/createprecisionfeedback/`, as long as the uvicorn launch settings are unchanged/unspecified.
6. To send data in the body of the POST request, **click on the "Body" tab**, located below the request URL field. **Click the bubble next to `raw`**, then in the blue dropdown menu that appears to the right, **select `JSON`**. This sets your request body data type to JSON.
7. **Enter the body data** in the field - click on this link to take you to the [input_message.json](https://github.com/Display-Lab/precision-feedback-pipeline/blob/main/input_message.json) file. On the right side of the top of the code block interface, next to `Raw` is a copy symbol. Click it to copy the full raw code to your clipboard. Go back to Postman, and paste the raw code into the body data interface. If everything works, it should correctly highlight the syntax in the JSON body text. If not, check your data type (step 6).
8. **Save your post request** by clicking the save icon (floppy disk) near the top of the postman interface. Name it whatever you would like, but keep it in your workspace so you know how to get back to it.

We are now ready to use Postman! Hit the send button to send your post request (while uvicorn is hosting a local server).

### Debugging
There is an option in the current `main.py` that looks for a defined "debug" value in the postman request. As of 6/5/23, this means you need to go into the postman request and define a variable (I did so above preferences) as debug, and set a value to "yes" or "no".
My code looks like this:
![image](https://github.com/Display-Lab/precision-feedback-pipeline/assets/133153871/bddc46eb-5ee2-4efa-974d-f5db5d9f974b)

