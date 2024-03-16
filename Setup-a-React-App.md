# Create a React App 
## Using create-react-app
After having experimented to do all steps manually and using vite at the end I came to the conclusion that for beginners like me it is much more convenient and simplier to use the `create-react-app ` solution. 

Here are the steps: 

1. Define a folder where you wnat to install react 
2. Open that foledr in a terminal and run: `npm install -g create-react-app`
3. After the step 2 has finished run: `npx create-react-app <name of yor app>`
4. To check if the app has been created successfully: run `npm start` and you shoud see on `http://localhost:3000/`a page with a react logo
5. To use JSX instead of JS - change the `app.js` file to `App.jsx` and change in the `index.js` - `import App from "./App";` to `import App from "./App.jsx";`

We are running now on a local dev server - and we have an http site and not an https. 

## Setup https 


