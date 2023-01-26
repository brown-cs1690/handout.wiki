# Installation

* We will be using Github classroom to distribute assignments throughout the semester. You can find the link to create a stencil code repository in each project handout. Once you click on the link, the picture you should see something like:

    > <img src="https://user-images.githubusercontent.com/28036225/105525075-8fb4fc80-5cae-11eb-8774-c628ee4d2acf.png" width="650"/>

* After clicking “Accept this assignment”, Github will create a private repository unique to you!
    > <img src="https://user-images.githubusercontent.com/28036225/105525185-b96e2380-5cae-11eb-9aed-60f166268907.png" width="650"/>

* Click on the link highlighted in blue! This will bring you to your own repository with the stencil code imported. Once everything loads, you should be able to view your repository, like the image below. 
    > <img src="https://user-images.githubusercontent.com/28036225/105525327-f2a69380-5cae-11eb-96b4-d3d3d7a542d3.png" width="650"/>

* Click on the green “Code” button. This will pull up a module with some information on how to get the repository on your local computer from the online repository.

* Click on the clipboard icon to copy and paste the highlighted link. Navigate to the command line. Run: `git clone <what you copy and pasted>`(Please do not click “Download ZIP”. This will download the repository without version control, and render it not possible to submit your solution to Github this way.) You may need to set up your own [personal access token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token) in order to clone the repository. 

You can now open the folder in your favorite text editor and start coding!

# Handing In

You will be handing in using your Github repository through Gradescope. If this is your first time using Gradescope:
* Please sign up using your Brown email [here](https://www.gradescope.com). 
* In order to facilitate anonymous grading, we ask that you edit the Full Name field for your account into an anonymous string, feel free to use something like https://www.random.org/strings/ to generate a random string. 
    * Please make sure the email contains your name so we can keep track of who you are and assign you a grade at the end of the semester! If you already have a Gradescope account with an anonymous name, but with an anonymous email, that is also fine, just make sure to indicate that in the [Onboarding Form](https://docs.google.com/forms/d/e/1FAIpQLSecW29mWaDWj0Cuq2krowDCndsN8iv6pJq2O3Z2RPBu9ZOfvA/viewform). 

The entry code to the class (1670 and 2670) is **Y78XVV**. There are no Gradescope assignments for the projects in Weenix, as the process for grading Weenix is done separately. 

Click on the assignment that you are submitting for.
* Under “Submission Method”, please select Github. 
* Under “Repository”, you can search for your repository by typing: 
`brown-cs1690/<project name>-<your Github login>`
* Under “Branch”, you can select any branch that you want to be graded. 

Feel free to upload your assignment as many times as you like before the deadline.

Make sure to test your code in a Linux environment before submitting! Please see our guide for developing locally on the options for setup. <!--You can setup a VM (following in the [[Vagrant Guide]]), or clone the repository and work over [SSH](https://cs.brown.edu/about/system/connecting/ssh/) or [FastX](https://cs.brown.edu/about/system/connecting/fastx/) on the department machines.-->
