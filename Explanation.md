## Welcome to the QA-Exercise wiki!

### Explanation:
What I did is basically a simple test in Cypress that check and endpoint with GET method and verifies that if the country is RU the status should be 403.
Later I did another test but this time using another country supossing that the response should be 200.
I had my doubts about this on the exercise: "Authorized users can have limited or all permissions for countries", as I didn't have more information about users and permissions I only add them to the request call, but for sure is a MUST do these tests with different types of roles users in order to have 100% test coverage, also to test all the different countries available 



## Technical Information

### Technology used
* Javascript
* Cypress framework


### Setup Environment:
1. Install Node.js and npm (Node Package Manager).

### Download Cypress repository:

1. Clone this [repository](https://github.com/RoigChristian1/QA-Exercise.git) on the same folder you installed Node.js

### Run Cypress Test:
1.  Execute the following command to open the Cypress Test Runner:
`npx cypress open`
2. Select "**E2E Testing**"
3. Select your browser
4. Click on the **_exercise.cy.js_** file to run the test.