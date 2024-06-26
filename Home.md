Welcome to the Maven-Project- wiki!
Create a Maven project and perform the following steps:
1) Automate Login Journey (by parametrization technique and Validate it)
2) Verify the Toast/Popup message after the PunchIn
3) Add Customer (using parametrization and Validate it)

To accomplish these tasks, you'll need to set up a Maven project and include necessary dependencies for your automation. Below are the steps to achieve each of the tasks you mentioned:

Step 1: Set Up Maven Project

Create Maven Project:
Use your preferred IDE (Eclipse, IntelliJ, etc.) or command-line tools to create a new Maven project. You can also use Maven archetypes for quick setup.

Add Dependencies:
Include dependencies like Selenium WebDriver (for web automation), TestNG (for testing), and any other required libraries. Add these dependencies in your pom.xml file.

Create Test Classes:
Create Java classes for your test scenarios under the src/test/java directory.
Task 1: Automate Login Journey
Parametrize Login Credentials:
Use TestNG's @DataProvider or @Parameters annotation to parametrize your login tests. This allows you to run the same test with different sets of data.

Write Login Test:
Implement test methods to automate the login journey:
Navigate to the login page.
Enter username and password (using parameters).
Click login button.
Validate if login is successful (e.g., by checking for elements on the next page).

Task 2: Verify Toast/Popup Message after PunchIn

Handle Toast/Popup Messages:
Use Selenium WebDriver's methods to interact with elements and retrieve text from the toast or popup message.
You may need to wait for the message to appear (using explicit waits) before fetching its text.

Assert Message Content:
Verify the expected content of the toast or popup message using assertions (e.g., TestNG assertions).
Task 3: Add Customer using Parametrization

Parametrize Customer Data:
Similar to login, use @DataProvider or @Parameters to provide different sets of customer data for testing.

Implement Add Customer Test:
Create test methods to automate the process of adding a customer:
Navigate to the add customer page.
Enter customer details (using parameters).
Submit the form.
Validate if the customer is successfully added (e.g., by checking for success messages or updated customer list).
