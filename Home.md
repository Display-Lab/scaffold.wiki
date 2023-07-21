# Welcome to the precision-feedback-pipeline wiki!

If this is your first time, start with the [Postman Workflow Wiki](https://github.com/Display-Lab/precision-feedback-pipeline/wiki/Postman-Testing-Workflow) to learn how to get your Postman set up to send post requests.
 *** 
Why use Postman this way? There are a couple huge benefits:
- Separate collections organize your `POST` request by which platform they are sent to
  - This keeps you from documenting a bug on the wrong platform, and from changing the URLs by hand on a frequent basis
- Setting up a template makes certain that you have Vignette-accurate data sets to send the PFP instance you are testing on startup - positive controls are important!
-  Making new post requests for each test case lets you maintain those tests if you do encounter a bug
   - Saving a `POST` request that causes a bug lets you document it, but also lets you have it saved to come back to and verify our fix works when the bug fix gets implemented the bugs in GitHub easier, since you have the input conditions saved
   - Setting up separate case requests lets you easily share your input conditions or the entire post request itself to the team for verifying and fixing the bug
   - Most importantly, this setup lets you easily duplicate your bugged `Post` request and test it against the other pipeline instances with just one URL change

## Getting Started 
If you are testing a certain instance for the first time, check out the following wiki pages. use whichever seems appropriate for you, but keep in mind these are still in development as we get more workflows documented.

- Local testing folks should check out the platform-specific wikis to learn how to set up the PFP on your machine:
  - Windows users, check out [this page](https://github.com/Display-Lab/precision-feedback-pipeline/wiki/Testing-Local-Windows-Pipeline)
  - Mac users, check out [this page](https://github.com/Display-Lab/precision-feedback-pipeline/wiki/Testing-Local-MacOS-Pipeline)

- For Heroku testing, read through [this page](https://github.com/Display-Lab/precision-feedback-pipeline/wiki/Testing-with-Heroku)

- For Google Cloud testing, see [this page](https://github.com/Display-Lab/precision-feedback-pipeline/wiki/Testing-with-Google-Cloud)
  - note that this is still in development!

***

Happy bug hunting!
