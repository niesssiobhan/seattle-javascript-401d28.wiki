# Testing and Deployment
* snapshot test case for a mobile app renders a UI component, takes a snapshot, then compares it to a reference snapshot file stored alongside the test
* The first step to creating our pipeline is to create the actual React application that we will be deploying
* Git push triggering: Start a build whenever push new commits to our repository
* npm build: need a node environment that can run the create-react-app build script to generate the js, html, and css files for our application
* s3: need a place to store and host the files
* The first draft of our CloudFormation template will just consist of the S3 bucket will need to host our application
* To run the React npm build script we need a node environment with npm installed
* build-steps: 1)pre-build which installs npm dependencies 2)build where we run npm run build 3)post-build which copies over the build artifacts to S3
* CodeBuild: configures the node build container and the build spec