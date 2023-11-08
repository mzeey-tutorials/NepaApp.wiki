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