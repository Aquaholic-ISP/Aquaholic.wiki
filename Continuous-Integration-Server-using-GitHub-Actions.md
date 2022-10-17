GitHub Actions is a continuous integration and continuous delivery (CI/CD) platform that allows you to automate your build, test, and deployment pipeline.

## The components of GitHub Actions
1. Workflows A workflow is a configurable automated process that will run one or more jobs. Workflows are defined by a YAML file checked in to your repository and will run when triggered by an event in your repository. Workflows are defined in the .github/workflows directory in a repository, and a repository can have multiple workflows, each of which can perform a different set of tasks.
2. Events is a specific activity in a repository that triggers a workflow run. For example, someone creates a pull request, opens an issue, or pushes a commit to a repository. 
3. Jobs is a set of steps in a workflow that execute in a workflow upon being triggered by an event. Each step is either a shell script that will be executed, or an action that will be run. Steps are executed in order and are dependent on each other. 
4. Actions is a custom application that performs a complex that you can call multiple times. Use an action to help reduce the amount of repetitive code.You can build your own actions or you can reuse some open-source actions from the GitHub Marketplace.
5. Runners is a server that runs your workflows when they're triggered. Each runner can run a single job at a time.


## Creating workflow
creat on your repository
1. Create a .github/workflows directory in your repository on GitHub.
2. In the .github/workflows directory, create a yml file.
3. Copy the following YAML contents into the yml file.
4. Commit these change to git repository

or
Use Action to create
1. Go to Action page and select the CI package that you would like to use
2. Change your yml file if you want.
3. click on start commit button.







## Reference
https://towardsdatascience.com/github-actions-everything-you-need-to-know-to-get-started-537f1dffa0ed
https://docs.github.com/en/actions/learn-github-actions/understanding-github-actions#the-components-of-github-actions
