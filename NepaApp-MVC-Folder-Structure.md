# SCSS Folder Structure

The MVC (Model-View-Controller) folder structure for SCSS in NepaApp is designed to provide a well-organized and maintainable approach to managing your project's styling. It helps keep your styles modular, separated by purpose, and easy to work with. This wiki page provides an overview of the SCSS folder structure and the purpose of each directory and file.

## SCSS Folder
- The `SCSS` folder is the main directory for SCSS files in NepaApp. It contains the source SCSS files that will be compiled into minified CSS. it is found in the `wwwroot` directory.

### styles.scss
- The `styles.scss` file serves as the main style entry point for the entire project. It contains imports of other SCSS files and acts as the source for compiling the final CSS.

### pages
- The `pages` directory contains page-specific styling files.

#### _pages.scss
- The `_pages.scss` file is responsible for importing other page-specific SCSS files. It serves as the external source that is imported by the `styles.scss` file.

### components
- The `components` directory contains styling files for project components.

#### _components.scss
- The `_components.scss` file is responsible for importing other component-specific SCSS files. Like the `_{component-name}.scss` file, it acts as the external source imported by the `styles.scss` file.

### helpers
- The `helpers` directory is dedicated to utility styles and other helpful resources.

#### _helpers.scss
- The `_helpers.scss` file is responsible for importing other utility-specific SCSS files. It serves as the external source imported by the `styles.scss` file.

#### _variables.scss
- The `_variables.scss` file contains SCSS variables used to maintain consistent styles and customize them easily.

#### _defaults.scss
- The `_defaults.scss` file includes default styling for HTML elements such as `p`, `a`, `.wrapper` and other tags or default classes. It helps ensure a consistent look and feel.

#### _utilities.scss
- The `_utilities.scss` file contains utility classes that can be applied to elements for specific styling or behavior.

This SCSS folder structure is designed to promote maintainability, modularity, and ease of development for the styling aspects of the NepaApp project. It separates styles by purpose and provides a clear and organized approach to working with SCSS in a complex web application.

Certainly, here's a wiki page outlining the MVC folder structure for JavaScript in your project:

# JavaScript Folder Structure 

The MVC (Model-View-Controller) folder structure for JavaScript in `NepaAppMVC` is designed to provide a well-organized and maintainable approach to managing your project's client-side scripts. This wiki page provides an overview of the JavaScript folder structure and the purpose of each directory and file.

## JavaScript Folder (js)

The `js` folder is the main directory for JavaScript files in `NepaAppMVC`. It contains the source JavaScript files that will be transpiled from ES6+ classes to ES5 and outputted in the `build` folder.

### /build

- The `build` directory contains transpiled JavaScript files. These files are the output of the transpilation process from ES6+ to ES5.

### /src

- The `src` directory contains the source JavaScript files organized into specific folders.

#### /src/controllers

- The `controllers` directory contains controllers for each page in the application.

##### /src/controllers/base

- The `base` directory within controllers contains the `BaseController.js` file. This file serves as the base controller class that all other controllers will inherit from.

###### /src/controllers/base/BaseController.js

- The `BaseController.js` file is the base controller class that provides common functionality for all controllers. All other controllers in the `controllers` directory inherit from this base class.

##### /src/controllers/GlobalController.js

- The `GlobalController.js` file is a global controller that contains scripts running on every page, such as header and footer scripts. It inherits from the `BaseController.js` file.

#### /src/utilities

- The `utilities` directory contains utility classes, such as `StringHelper` class, providing reusable functions for various parts of the application.

##### /src/utilities/StringHelperClass.js

- The `StringHelperClass.js` file is a utility class providing string manipulation functions.

#### /src/App.js

- The `App.js` file is the entry point for the JavaScript code, where everything will be initialized. It may include configurations, initialization of global scripts, and other setup tasks.

#### /src/Router.js

- The `Router.js` file is the class responsible for handling the routing of controllers to pages. It manages the navigation and loading of controllers based on the requested page.

This JavaScript folder structure is designed to promote modularity, separation of concerns, and maintainability for the client-side scripting in the `NepaAppMVC` project. It provides clear organization for controllers, utilities, and entry points, making it easier to manage and extend the JavaScript codebase.