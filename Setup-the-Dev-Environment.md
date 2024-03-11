# Introduction 
## What is needed? 
* a free coding editor 
* js libraries 
* modern framework and/or libraries for creating web apps 
* a free modern and scalable database 
* version control 
* hosting platforms 

## What I am using currently 
For my DEV environment, I am using these free tools: 
* **Visual Studio Code** - as the coding editor 
* **Nodejs** - as the backend framework
* **express** - as a framework for database communication  
* **React** - as the js library for generating and programming web apps 
* **Mongo DB** - as the database 
* **Notepad++** - for some quick notes 
* **GitHub** - for version control  

For publishing the web app I am using free / almost free sources - it depends on what setup you choose: 
* **firebase** - for creating projects and user authentication framework 
* **atlas cloud mongo db** - for a cloud-hosted mongo database 
* **google cloud** - for hosting the web app 

## Alternatives 
There are several different tools for all necessary components. It depends on personal preferences, experience, complexity, budget...
I wanted to have something in place which is: 
1. widely used
2. accessible 
3. easy to learn 
4. quick to setup 
5. low or non-cost at the starting level 
 
# Installation 
## Windows 11
### Visual Studio Code 
### NodeJs 
Download and install nodejs from: https://nodejs.org/en/download
I am using the Windows Installer .msi and installed it on `C:\Program Files\nodejs\` without Additional Tools option. 
The npm - node package manager - to install other packages. 

Once it is nstalled you can check the success with: 
* open a terminal 
* type in `node -v` I got: `v20.11.1`
* fro the npm type `npm -v` I got: `10.2.4`


# Additional points to consider 
**Security Practices:**

Ensuring that your development and deployment processes include best practices for security is crucial. This includes securing your application code, and databases, and implementing proper user authentication and authorization practices.

**Environment Management:** 

Use environment variables and configuration files to manage different settings for development, testing, and production environments securely.

**Responsive Design Tools and Libraries:**

Consider using CSS frameworks like Bootstrap or utility-first CSS frameworks like Tailwind CSS for responsive design, making your web app adaptable to various screen sizes and devices.

**Accessibility Tools:**

Ensure your web app is accessible to all users, including those with disabilities. Tools like Axe or Lighthouse can help audit and provide feedback on accessibility compliance.

**State Management for Complex Applications:**

For complex applications with React, you might need more sophisticated state management solutions beyond React's context API, such as Redux or MobX, especially when dealing with a global state that needs to be shared across many components.