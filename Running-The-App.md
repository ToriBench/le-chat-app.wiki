# Running the App Locally

Note: Perform the following steps once access has been granted to the grad-9 account through the CLI (via SSO or IAM user)

Since the entire app backend is built on AWS, the backend may only be accessed by the IAM user provided. 

```jsx
git clone https://github.com/ToriBench/le-chat-app.git
cd le-chat-app
```

Install the Amplify CLI globally.

```jsx
npm install -g @aws-amplify/cli
```

Secondly, pull the app to retrieve the backend endpoints and details

```jsx
amplify pull --appId d336nm9c8r8769 --envName dev
```

This will open a console session in the browser where you approve access to Amplify. Return to the command line. 

For the proceeding inputs, select 

```jsx
? Choose your default editor: Visual Studio Code
? Choose the type of app that you're building (Use arrow keys)
? Choose the type of app that you're building javascript
Please tell us about your project
? What javascript framework are you using react
? Source Directory Path:
? Distribution Directory Path: build
? Build Command:  npm.cmd run-script build
? Start Command: npm.cmd run-script start
? Do you plan on modifying this backend? (Y/n) No
```

Install the necessary packages

```jsx
npm install
```

Create a local test environment, enter the following command. This creates a mock API, Auth server, and NoSql database that you may use for testing. Look at src/aws-exports.json for the local endpoints to test. 

```jsx
amplify mock
```

While the mock environment is running, in a separate terminal session, run the app 

```jsx
npm run dev
```

open the browser to [localhost:3000](http://localhost:3000) to interact with the frontend.