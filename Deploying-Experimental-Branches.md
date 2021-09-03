Sometimes we want to show work done in branches before they are merged into main, such as for review by a policy and domain SME. This is where the [deploy-experimental GitHub action](https://github.com/CMSgov/cmcs-eregulations/blob/main/.github/workflows/deploy-experimental.yml) comes in.

**Note:** your branch name cannot be longer than **27 characters**.

To deploy experimental branches: 
1. Push your branch to the cmcs-eregulations repo.
2. Go to the "Actions" tab.
3. Under the Workflows section on the left side of the screen, select "Deploy Experimental".
4. Click "Run Workflow" button at the right side of screen.
5. Choose your branch from the "Use workflow from" dropdown button, and then click "Run Workflow".
6. A new "Deploy Experimental" workflow should appear at the top of the workflow runs list and it should be displayed as "In Progress".
7. Click on this new in progress workflow.
8. Click on the "deploy" job.
9. Wait for the "deploy regulations site server" step to be completed, then click to expand that to display information for that step.
10. Scroll through steps until you find the `endpoints` section.  The **first link** is the link to your branch deployed as a site.  Example:
```
endpoints:
  ANY - https://<guid>.execute-api.us-east-1.amazonaws.com/<branch-name)
  ANY - https://<guid>.execute-api.us-east-1.amazonaws.com/<branch-name>/{proxy+}
```
11. Share this link with anyone you wish!