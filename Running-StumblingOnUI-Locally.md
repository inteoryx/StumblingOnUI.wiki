The purpose of this page is to describe from start to finish how to get the project running on your local machine.

# Brief overview of StumblingOnUI

The UI is a React project.  I try to minimize dependencies on other JavaScript libraries.  Other than React we're using chartsjs for the metrics page charts.  I want to keep as few dependencies as possible.

The single page app is hosted on netlify, though I am considering moving off of netlify and just hosting it entirely on the server that runs the service.

The React app uses the StumbleClient (another JavaScript file in this project) to communicate with [the StumbleServer](https://github.com/inteoryx/StumbleServer) which provides the backend functionality. 

# Requirements

* npx - You need to be able to run a react app.  https://create-react-app.dev/docs/getting-started


# Step by step process

1. Clone this repo
2. Go to cloned repo directory
2. npm install
2. npm start