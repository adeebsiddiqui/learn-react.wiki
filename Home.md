## VS Code / npm basics
- [How to reset settings in Visual Studio Code?](https://stackoverflow.com/questions/36108515/how-to-reset-settings-in-visual-studio-code)

- [Where does npm install packages for npm install -g <package> and npm install <package>](https://stackoverflow.com/questions/5926672/where-does-npm-install-packages)

- [Is npm install <package> and npm install --save <package> the same?](https://stackoverflow.com/questions/19578796/what-is-the-save-option-for-npm-install)


## Intro + Setup
- What is React, ReactDOM, JSX?  
Stephen Grider lecture 1.3

- What is Babel?  
Stephen Grider lecture 1.6

- Generate React project
```
npm install -g create-react-app [do it only once]
create-react-app <project-name>
cd <project-name>
npm start
//detailed explanation: Stephen Grider lecture 1.5
```
		
- Free CSS templates  
templates: https://semantic-ui.com/  
usage:  
&nbsp;&nbsp;&nbsp;&nbsp;go to https://cdnjs.com/libraries/semantic-ui  
&nbsp;&nbsp;&nbsp;&nbsp;copy `<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/semantic-ui/2.4.1/semantic.min.css" />` in index.html file
		
- npm install faker <-- installs faker.js library in project's node_modules folder		

## Theory
- What is REACT component?  
A component is a function or a class that produces HTML(using JSX) to user and handles feedback from the user(using Event Handlers).  
> :bulb: **Tip:** Use of functional component is generally recommended.
	
- Naming Convention of Components  
Any custom Component file name follows the same convention as JAVA class name. Inside the body of Component file, name of class Componenets follow JAVA class name convention and functional components JAVA variable name convention.  
When the Component is imported to another .js file, the alias for the Component is the same as the Component file name and also starts with capital letter. Because lowercase elements in JSX are reserved for native HTML elements.
	
- What is PROPS?  
A way to pass data from a parent componenet to a child componenet with a goal to customize/configure the child component.
	
- What is state property?  
State is a special property of only class components. It is not available in function components.  
State is managed from inside a single component.  
Everytime when state of a component changes, the component responds by re-rendering content to user.  
State must be initialized when a component is created.  
State can only be updated using the function `setState`.