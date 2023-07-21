# Testing with Google Cloud
## Verify Access
The first step to testing in the cloud is making sure you have access to the platform. Try to open up the following links:

[PFP Testing]( https://pfp.test.app.med.umich.edu/)		[PFP Lab]( https://pfp.lab.app.med.umich.edu/)		[PFP Production](https://pfp.prod.app.med.umich.edu/)

If the request fails and you do not have access, reach out to the Display Lab admin for help!

## Postman
To send post requests for the pipeline to process, we use a program called Postman. You can use either the Postman program found [here](https://www.postman.com/downloads/), or create an account and use the browser version [here](https://web.postman.co/home). 

## Setting up a pipeline testing workspace
Here we will setup a workspace that you can use repeatedly for testing the pipeline on your own machine. 
1. Open Postman
2. Go to the **workspaces** tab, which should open up to "my workspace"
3. Click on the **"New" button in the top-left corner** of the Postman window. Click **HTTP** to start a new HTTP request. This will create a new request tab and open it up for you.
4. In the new request tab, you'll see a dropdown menu next to the **request URL** field. Click the arrow next to **GET** and select **POST** from the dropdown menu to set the request method to `POST`.
5. In the request URL field, we need to add the IP address of where we want the post request to go. Paste the links for the pipeline API hosted in the Michigan Med Google Cloud (listed below): 
> https://pfp.test.app.med.umich.edu/
> https://pfp.lab.app.med.umich.edu/
> https://pfp.prod.app.med.umich.edu/

6. To send data in the body of the POST request, **click on the "Body" tab**, located below the request URL field. **Click the bubble next to `raw`**, then in the blue dropdown menu that appears to the right, **select `JSON`**. This sets your request body data type to JSON.
7. **Enter the body data** in the field - click on this link to take you to the [input_message.json](https://github.com/Display-Lab/precision-feedback-pipeline/blob/main/input_message.json) file. On the right side of the top of the code block interface, next to `Raw` is a copy symbol. Click it to copy the full raw code to your clipboard. Go back to Postman, and paste the raw code into the body data interface. If everything is set up correctly, the JSON syntax should highlight in different colors. If not, check your data type (step 6).
8. **Save your post request** by clicking the save icon (floppy disk) near the top of the postman interface. Name it whatever you would like, but keep it in your workspace so you know how to get back to it.

We are now ready to use Postman! Hit the send button to send your post request.

### Debugging
There is an option in the current `main.py` that looks for a defined "debug" value in the postman request. As of 7/18/23, this means you need to go into the postman request and define a variable as debug, and set a value to "yes" or "no".