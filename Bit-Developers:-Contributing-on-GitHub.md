The reviewer will assign issues to certain developers (aka you), asking you to fix the marked issues within the specified cards. To make changes, first create your own branch within the shared Bit Project repository.

## Step 1: Creating a Branch with your name

Go to the Bit Project Github repository that was shared with you. 
Under the code tab, click on the button of Branch: master. A drop down should appear and allow you to type in the search bar. 
Type in your name, as the name of the branch. Select create branch: _your name_. Once you create your branch, you will make all of your changes to the files within this branch. 

![GitHub branch](https://projectbit.s3-us-west-1.amazonaws.com/docs/Making+a+Branch.png)

## Step 2: Github Desktop

We recommend that you use Github Desktop. Refer to the Github Desktop Set-Up guide [here](https://github.com/bitprj/curriculum/wiki/Bit-Members:-Guide-to-GitHub-Desktop) for how to download and use Github Desktop for your work. Once your Github Desktop is set up with the Bit Project repository, click Fetch (or Pull) Origin at the top of the window. This “fetches” the latest version of the repository. Select your own branch that you previously created. Then open the repository in your external editor of your preference.

![Desktop Change Branch](https://projectbit.s3-us-west-1.amazonaws.com/docs/Desktop+Change+Branch.png)

![Open files in editor](https://projectbit.s3-us-west-1.amazonaws.com/docs/Open+in+editor.png)

## Step 3: Text Editor

In your choice of text editor, select the specific file for the card that requires to be edited. Once you open it, make the necessary changes to it (refer back to the issues on GitHub). Save your edits on the text editor. Github Desktop will detect the changes.

![Text Editor](https://projectbit.s3-us-west-1.amazonaws.com/docs/Text+Editor.png)

![Changes in Desktop on GitHub](https://projectbit.s3-us-west-1.amazonaws.com/docs/Changes+in+Desktop+on+GitHub.png)

## Step 4: Committing and Pushing on Github Desktop

Once you have made the required fixes to the files and saved the file, Github Desktop will allow you to commit to your branch to solidify the changes. Click on the Commit button on the bottom-left corner of Github Desktop. The changes are saved to the branch, but the changes are not registered in Github just yet. In order to do so, we must “push” the branch. There are two ways to do so. 

1: Click on the blue button "Push" that appears in the light blue box that states that you have a push. 

2: Select Repository near the top left of the screen. From the drop down, select push. This officially brings the saved changes to the Github repository.

![Desktop Commit Push](https://projectbit.s3-us-west-1.amazonaws.com/docs/Desktop+Commit+Push.png)

![Desktop Push](https://projectbit.s3-us-west-1.amazonaws.com/docs/Desktop+Push.png)

## Step 5: Pull Request

Now back to the Github website. Within the code tab, there should be a notification of your recently pushed branches. Select the green button of Compare and Pull request. 

![Start Pull Req](https://projectbit.s3-us-west-1.amazonaws.com/docs/GitHub+Start+Pull+Req.png)

Your base should be the master branch while the compare should be your branch. 

Now that you know how to use GitHub Desktop, you should head back to the general development process and continue where you left off. If you are accessing this document by itself with no previous link here, here is some information copied and pasted on how you should actually create your pull request:



When finished, developers should push their work as commits to their own branch, and start a pull request from the **developer's branch to their reviewer's branch**. Each pull request title has the following format: 

> [Activity/Lab (task_number)] (activity/lab name): (title)

> Example: [Activity 2.2.1] Bookkeeper: Styling, Visuals, Rearranging Cards

For non-core modules, simply replace (task_number) with (module_name).(activity_number). If an activity number is not given then please let Kevin know. 

> Example: [Activity Postman.1] Testing API Endpoints: Content

In the **body of a pull request**, it should close all assigned issues followed by a bullet point summary of what changes have been made, and mention your reviewer. Here is an example:   

> Closes Issues #53 #54
> * Fixes content and visuals in n-Colorable Lab
> * Fixes content and context associated with 1.md, 11.md, 111.md
> @JasonL24

A template for every pull request is provided. Please make sure to assign a stage label and an assignee (reviewer).

For making your feedback easy to understand and helpful for everyone, please click [here](https://github.blog/2015-01-21-how-to-write-the-perfect-pull-request/) for a guide on writing the perfect pull request from GitHub.

Afterwards, the pull request should be started and assigned to reviewer. The label "Stage 1: Pre-Review" needs to be attributed too.

**It is recommended to start one pull request for the entire week's work, to make reviewers' work more manageable.**


![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/fb973948-ce8b-43da-8bb4-45862bf147da/Screen_Shot_2020-01-28_at_12.29.48_AM.png](https://projectbit.s3-us-west-1.amazonaws.com/docs/Open+Pull+Req.png)

