To simplify the process of development, releasing of software, and also keeping the [agile](https://en.wikipedia.org/wiki/Agile_software_development) development practices in mind, we have a [CI/CD](https://en.wikipedia.org/wiki/CI/CD) workflow intact with our repository which will enforce the automation of the whole deployment process. The workflow focuses on automating the software delivery process so that the team can easily deploy their code to [production](https://nodejs.nmrxiv.org) at any time without compromising on quality.

We have used [Github Actions](https://docs.github.com/en/actions) for building the [CI/CD](https://en.wikipedia.org/wiki/CI/CD) pipeline.
### To deploy code to [**Development**](https://nodejsdev.nmrxiv.org)
- After merging the PR to the [development](https://github.com/NFDI4Chem/nmrxiv-nodejs-microservice/tree/development) branch.
- Wait for the workflow in [Github Actions](https://github.com/NFDI4Chem/nmrxiv-nodejs-microservice/actions) to finish.
- Once the workflow run is complete, refresh your [browser](https://nodejsdev.nmrxiv.org) to find the code changes.

**Please Note -** Code cannot be pushed directly to [development](https://github.com/NFDI4Chem/nmrxiv-nodejs-microservice/tree/development) branch. For any code changes, you will have to make changes in a separate branch and create a pull request to the [development](https://github.com/NFDI4Chem/nmrxiv-nodejs-microservice/tree/development) branch, which will require all the checks/tests to pass and at least one approval from the reviewer before merging.

### To deploy code to [**Production**](https://nodejsdev.nmrxiv.org)
- Create a PR from [development](https://github.com/NFDI4Chem/nmrxiv-nodejs-microservice/tree/development) to [main](https://github.com/NFDI4Chem/nmrxiv-nodejs-microservice) branch and merge the PR after all the checks has passed and approved by the reviewer.
- Once the code is merged to [main](https://github.com/NFDI4Chem/nmrxiv-nodejs-microservice) it will trigger the [release-please](https://github.com/googleapis/release-please) workflow in [Github Action](https://github.com/NFDI4Chem/nmrxiv-nodejs-microservice/actions) which will help in creating an auto-release with auto CHANGELOG generation depending on your [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/)
- Before the release-please creates the release pull request, it will need the e2etest and lint to pass first.
- Approve the release PR created by [release-please](https://github.com/googleapis/release-please) action.
- Once the PR is merged wait for a few minutes for the release to be created.
- Once the release is created, switch to branch [prod-helm-deploy](https://github.com/NFDI4Chem/nmrxiv-nodejs-microservice/tree/prod-helm-deploy) in your 
  local.
  ```bash
   git checkout prod-helm-deploy
  ```
- Pull the latest code from both [prod-helm-deploy](https://github.com/NFDI4Chem/nmrxiv-nodejs-microservice/tree/prod-helm-deploy) & [main](https://github.com/NFDI4Chem/nmrxiv-nodejs-microservice) branch.
- Finally, push all the latest commits to the [prod-helm-deploy](https://github.com/NFDI4Chem/nmrxiv-nodejs-microservice/tree/prod-helm-deploy) branch.
- Wait for the workflow to finish in [Github Action](https://github.com/NFDI4Chem/nmrxiv-nodejs-microservice/actions).
- Once the workflow run is complete, refresh your [browser](https://nodejs.nmrxiv.org) to find the code changes.

**Please Note -** Deployment would be unsuccessful or incomplete if there is any failure in [Github Action](https://github.com/NFDI4Chem/nmrxiv-nodejs-microservice/actions) at any point of the above steps.