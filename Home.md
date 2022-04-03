# Guidelines
Welcome to the the-graphus wiki! This is the place where you can find all the information related to how the project is developed. We hope it is useful for everyone involved in the project.
## Workflow
This project follows a slightly modified version of the **GitHub Workflow**. In order to _add a new change to the project_, it is necessary to create a new branch where these changes are implemented, this branch can be uploaded to the repository, and there a _GitHub Actions Workflow_ will be triggered with each push to this branch.

Once you feel comfortable with the changes, they have passed all the unit and integration tests, it is time to _add these changes to the target branch_, in order to to do this, you create a pull request (PR) from your branch to the target branch, this triggers another workflow that verifies that your code can be built successfully and that passes all tests, then it performs static analysis to help you create the best code possible. Once you have passed the stages a final review may be required to commit your changes and merge your pull request.
