# Standard operating procedure

1. Follow Git Message Conventions
> * All commits must follow the conventional commit message format as specified in https://www.conventionalcommits.org/en/v1.0.0/.
> * Conventional commit messages help in automating the release process and improve the readability of commit history.

2. Commit Small Changes Frequently
> * Avoid making large changes and instead commit small changes throughout the day.
> * Try to structure the work into small, manageable chunks that can be easily reviewed and tested by the team.
> * If you are working on a separate branch, don't push a huge amount of changes all at once. Instead, push the changes incrementally to the branch.

3. Issues and Branche
> * If you notice any bugs, typos, or minor code refactoring that needs to be fixed, you can create a pull request from your own branch and request a review for merging of the necessary changes. However, if you want to add new features or make significant revisions to the code, you should create an issue and discuss it with the team first.

3. *For Team Leads who can deploy to Server
> * Ensure that changes committed can compile and run without issues on the server.
> * Test changes locally before committing to ensure they compile and function correctly.
> * For now, test changes on the server until we can run a dedicated test server build.

These procedures are designed to improve the quality of the code, help in maintaining the project, and ease collaboration. Please follow these procedures strictly to keep the project healthy and maintainable.