# Getting Started with Create React App

This project was bootstrapped with [Create React App](https://github.com/facebook/create-react-app).

## Available Scripts

In the project directory, you can run:

### `npm start`

Runs the app in the development mode.\
Open [http://localhost:3000](http://localhost:3000) to view it in your browser.

The page will reload when you make changes.\
You may also see any lint errors in the console.

### `npm test`

Launches the test runner in the interactive watch mode.\
See the section about [running tests](https://facebook.github.io/create-react-app/docs/running-tests) for more information.

### `npm run build`

Builds the app for production to the `build` folder.\
It correctly bundles React in production mode and optimizes the build for the best performance.

The build is minified and the filenames include the hashes.\
Your app is ready to be deployed!

See the section about [deployment](https://facebook.github.io/create-react-app/docs/deployment) for more information.

### `npm run eject`

**Note: this is a one-way operation. Once you `eject`, you can't go back!**

If you aren't satisfied with the build tool and configuration choices, you can `eject` at any time. This command will remove the single build dependency from your project.

Instead, it will copy all the configuration files and the transitive dependencies (webpack, Babel, ESLint, etc) right into your project so you have full control over them. All of the commands except `eject` will still work, but they will point to the copied scripts so you can tweak them. At this point you're on your own.

You don't have to ever use `eject`. The curated feature set is suitable for small and middle deployments, and you shouldn't feel obligated to use this feature. However we understand that this tool wouldn't be useful if you couldn't customize it when you are ready for it.

## Learn More

You can learn more in the [Create React App documentation](https://facebook.github.io/create-react-app/docs/getting-started).

To learn React, check out the [React documentation](https://reactjs.org/).

### Code Splitting

This section has moved here: [https://facebook.github.io/create-react-app/docs/code-splitting](https://facebook.github.io/create-react-app/docs/code-splitting)

### Analyzing the Bundle Size

This section has moved here: [https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size](https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size)

### Making a Progressive Web App

This section has moved here: [https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app](https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app)

### Advanced Configuration

This section has moved here: [https://facebook.github.io/create-react-app/docs/advanced-configuration](https://facebook.github.io/create-react-app/docs/advanced-configuration)

### Deployment

This section has moved here: [https://facebook.github.io/create-react-app/docs/deployment](https://facebook.github.io/create-react-app/docs/deployment)

### `npm run build` fails to minify

This section has moved here: [https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify](https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify)

====================================================================================================================================
### Todo App with Enhanced UI and Animations
This is a responsive Todo app built with React, providing essential CRUD (Create, Read, Update, Delete) functionality for managing todos. The app features a modern, elegant UI with animations, making the user experience engaging and intuitive. It uses React context for state management and leverages TailwindCSS for styling.

## Features
Add Todos: Quickly add new tasks to your todo list.
Edit Todos: Edit existing tasks by toggling an editable text field.
Complete Todos: Mark tasks as complete or incomplete with a checkbox.
Delete Todos: Remove tasks that are no longer needed.
Animations: Hover effects, transitions, and fade-in animations for a smooth, interactive experience.
Elegant UI Styling: A calming color palette, smooth shadows, and rounded corners enhance the visual appeal.
Local Storage Persistence: Keeps your todos saved in the browser even after refreshing.
Download and Installation
Download Options
Clone the Repository:

git clone https://github.com/Azhar786786786/TodosContextApi-In-React.git
Download Zip:

##Go to the GitHub Repository.
Click on the green "Code" button and select "Download ZIP" to download the project as a zip file.
Installation Steps
Navigate to the project directory:

##cd todoscontextapi-in-react
Install the dependencies:

##npm install
Start the development server:

##npm run dev
Open http://localhost:3000 in your browser to view the app.

###Usage
Adding a Todo: Type a task in the input field and click the Add button.
Editing a Todo: Click the ✏️ icon to enable editing mode, modify the text, and click 📁 to save.
Completing a Todo: Mark a task as completed by clicking the checkbox. This will strike through the text and change its background color.
Deleting a Todo: Click the ❌ icon to remove a task.
Key Components
App.jsx
Todo Management: Manages the list of todos with functions for adding, updating, deleting, and toggling completion.
Context Provider: Wraps the app in TodoContextProvider to pass down state and functions via React context.
Local Storage: Saves and retrieves todos from localStorage to maintain state between sessions.
TodoForm.jsx
Add Form: Input field and button for adding new todos.
Animation: Smooth transitions and hover effects on form elements for a more interactive feel.
TodoItem.jsx
Todo Item: Each todo item displays the task, completion checkbox, edit and delete buttons.
Edit & Delete: Editable input field and delete button with hover and transition effects.
Animations: Fade-in on add, and scaling effects on hover for a dynamic user experience.
App.css
Custom Animations: Contains keyframe animations for fadeIn and smooth hover transitions.
Screenshots
1730721873334

###Technologies Used
React: Front-end library for building user interfaces.
TailwindCSS: Utility-first CSS framework for fast styling.
LocalStorage: Browser storage for persisting data.
Contributing
Contributions are welcome! Please fork this repository, create a new branch, and submit a pull request for any improvements.

##License
This project is licensed under the MIT License. See the LICENSE file for details.