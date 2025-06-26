If a submission is using a pull request on GitHub, here are ways to know your PR is in a good state:

- At the bottom of your PR, it should show **TWO** green check marks like this:

<img width="80%" alt="image" src="https://user-images.githubusercontent.com/252020/159424802-1b72dcc2-6c7a-4d16-9fbc-c9ad6dcf98df.png">

And if there's only one green checkmark, it means the submission bot did not run. This needs to be fixed for submission or you'll receive zero point.

- If there's one green and one red, it means some tests have failed. Go to the top of the pull request and click the "Check" to find out what has failed.

<img width="50%" alt="image" src="https://github.com/a-teaching-goose/CSS143B-2023-Winter/assets/252020/f1a68e8a-7fd6-4b4b-b640-27b6dbe7f5ab">

For a homework to be graded, the check bot step for unit tests has to run, and you can check that by looking for this step in the check bot log:

<img width="50%" alt="image" src="https://github.com/a-teaching-goose/CSS143B-2023-Winter/assets/252020/6282ec71-787a-4054-ba72-cf2c65e598f0">

If test fails before this step, it needs to be fixed or you'll receive zero pooint.
