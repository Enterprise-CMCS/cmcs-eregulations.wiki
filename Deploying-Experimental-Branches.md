Sometimes we want to show work done in branches before they are merged into main. This is where the deploy-experimental GitHub action comes in.

To deploy experimental branches: 
1. Push your branch to the cmcs-eregulations repo.
2. Go to "Actions"
3. Under the Workflows section on the left side of the screen, select "Deploy Experimental".
4. Click "Run Workflow" button at the right side of screen.
5. Choose your branch from the "Use workflow from" dropdown button, and then click "Run Workflow".
6. A new "Deploy Experimental" workflow should appear at the top of the workflow runs list and it should be displayed as "In Progress".
7. Click on this new in progress workflow.
8. Click on the "deploy" job.
9. Wait for the "deploy regulations site server" step to be completed, then click to expand that to display information for that step.

Looking at the action run you will see the serverless instance URL posted.