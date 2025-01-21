# Getting Started

## Running Locally

The easiest way is to use [tilt](https://docs.tilt.dev/api.html) and run `tilt up` from the root of the repo. It provides a nice UI on the docker-compose files defined in `./local/`. From there you can open the bpmn resources in the [Camunda Modeler](https://camunda.com/download/modeler/) and deploy to your local zeebe: http://localhost:26500. You can initiate the process instances from the modeler and check their progress in your [local operate](localhost:8081).