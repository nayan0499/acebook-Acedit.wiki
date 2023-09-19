Building a deployment pipeline in Ruby typically involves using various tools and services to automate the process of: 
* testing, 
* linting, 
* code coverage analysis, and 
* then deploying application, only if all of these checks pass. 

## How to set up a basic deployment pipeline in Ruby:

> 1. Version Control: 
Ensures that our Ruby application is hosted in a version control system like Git. 
Platforms like GitHub, GitLab, or Bitbucket are commonly used for this purpose.

> 2. Continuous Integration (CI) Service: 
Choose a CI service that can run our tests and other checks automatically whenever changes are pushed to our repository. 
Some popular options include:

> * [GitHub Actions](https://github.com/features/actions)
> * [GitLab CI/CD](https://about.gitlab.com/stages-devops-lifecycle/continuous-integration/)
> * [Travis CI](https://travis-ci.com/)
> * [CircleCI](https://circleci.com/)
> * [Jenkins](https://www.jenkins.io/), and 
> * [Codeship](https://www.cloudbees.com/products/codeship)

> These services allow us to define a configuration file that specifies the steps to build, test, and deploy our application.

> 3. Configure CI Pipeline: 
Create a CI configuration file (e.g., .github/workflows/ci.yml for GitHub Actions) that defines the following steps:

> > 3.1 Checkout Code: 
Check out the latest code from our repository.

> > 3.2 Install Dependencies: 
Install the necessary Ruby dependencies using bundler.

> > 3.3 Run Linter: 
Use a Ruby linter like RuboCop to check your code for style and linting issues.

> > 3.4 Run Tests: 
Execute your Ruby tests using a testing framework like RSpec (or Minitest).

> > 3.5 Code Coverage: 
Generate code coverage reports using SimpleCov.

> > 3.6 Deploy (-Optional- manual for safety issues-): 
If all previous steps pass, deploy our application to our desired environment (e.g., staging or production).

## Tickets Break-down:
1. Agree on using GitHub Actions platform (all of us);
2. Research on and create our first CI workflow (WITHOUT DEPLOYMENT - this can be modified later if we deem it necessary to include deployment as well- (linked with the below ticket 1)).
 A workflow is the entire set of actions and steps that GitHub Actions performs in response to specific events in your repository. 
 A workflow is defined by a YAML file, and it represents an automated process that can include various jobs, steps, and actions.
3. Research on and create a GitHub Actions configuration file (yaml file for the above CI workflow) that will define the steps and CI workflow that GitHub Actions will follow when triggered by code pushes to our repository_1_(linked with the above ticket 2).
4. Create all these locally and push it into GitHub to see how it works.

##  N.B:
In summary, the YAML file is the configuration file that defines the structure and instructions for a specific GitHub Actions workflow. 
A workflow is the execution of those instructions in response to specific events, such as code pushes, pull requests, or other repository-related activities. Multiple workflows can be defined in separate YAML files within a GitHub repository, each serving different purposes and triggered by different events.

## References:
* https://docs.github.com/en/actions/quickstart#introduction
* https://docs.github.com/en/actions/learn-github-actions/understanding-github-actions
* https://www.driftingruby.com/episodes/github-actions