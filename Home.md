########CYPRESS##################
I have the same problem with steps above.
Fortunately, I run cypress.
New project: mkdir foo
npm init -y
npm install --save-dev cypress

I've created script inside package.json:
{
  "scripts": {
    "test": "cypress open"
  }
}

npx cypress open

#run applitools
npm i -D @applitools/eyes-cypress
npx eyes-setup
set APPLITOOLS_API_KEY="6LYKklZffuj67hg72AYBvzkkrI8MRVec8j02fihM0tU110"
npx cypress open

#other issue
cd ./node_modules\.bin\
npm run test

###automation node#############################
cypress assertion
https://docs.cypress.io/guides/references/assertions#Length
css selector
https://saucelabs.com/resources/articles/selenium-tips-css-selectors
https://www.browserstack.com/guide/css-selectors-in-selenium
https://docs.appneta.com/Experience/experience-scripting-locators.html
selenium actions
xpath axes
appium actions
https://www.guru99.com/using-contains-sbiling-ancestor-to-find-element-in-selenium.html

#######################

Create cypress test

#######example AppCypress.js#################
describe("AppTest", () => {

    it(`myTest`, function () {
        // Navigate to the url we want to test
        // ⭐️ Note to see visual bugs, run the test using the above URL for the 1st run.
        // but then change the above URL to https://demo.applitools.com/index_v2.html
        // (for the 2nd run)
        cy.visit('https://myaccount-qa.citizen.com.vn/');

        // Call Open on eyes to initialize a test session
        cy.eyesOpen({
            appName: 'Test App - Cypress',
            testName: 'Regression Test - Cypress',
        })

        cy.get('.content').click();
		cy.get('#usernameUserInput').click();
		cy.get('#usernameUserInput').type('0966290658');
		cy.get('#password').click();
		cy.get('#password').type('Test@123');
		cy.get('.btn').click();
		// check the login page with fluent api, see more info here
        // https://applitools.com/docs/topics/sdk/the-eyes-sdk-check-fluent-api.html
        cy.eyesCheckWindow({
            tag: "Login Window",
            target: 'window',
            fully: true
        });
		cy.get(':nth-child(1) > a > .message', { timeout: 10000 }).should('be.visible');
		cy.eyesCheckWindow({
            tag: "Home Window",
            target: 'window',
            fully: true
        });
		
		//logout
		cy.get(':nth-child(9) > .nav-link').click();
		cy.get(':nth-child(9) > .nav-link > .message', { timeout: 10000 }).should('not.exist');
       
		cy.eyesCheckWindow({
            tag: "Logout Window",
            target: 'window',
            fully: true
        });
		cy.get('.btn-primary').click();
		cy.get('#usernameUserInput', { timeout: 10000 }).should('have.value', '0966290658');
		// Call Close on eyes to let the server know it should display the results
        cy.eyesClose()
    });

});
