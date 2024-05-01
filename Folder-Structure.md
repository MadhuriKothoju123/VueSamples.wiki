![image](https://github.com/MadhuriKothoju123/VueSamples/assets/155967784/65c604ef-4036-4115-9114-6f6cba9a371b)

*  'src' directory is the backbone of a Vue.js application. It's where the main application files reside.
*  it houses the components, views, assets, and the pivotal main.js file
### component
* Contains reusable components. we can use these components.
* Each component divided into 3 parts (templates, script and styles) and every single file component as its own template, script and style

### views
* the 'views' folder is about page-level components. These components often integrate multiple smaller components from the 'components' folder to construct a full page. 
### assets
* we can store the all the static resources(images, style sheets and fonts) which will processed by webpack
(Images might be compressed to reduce their file size.
Stylesheets can be minified, removing unnecessary spaces and comments.
SCSS or SASS files are compiled into standard CSS. 
### Store
* State application management 
* It provides a centralized state management system, ensuring that data remains consistent across the application.
## Public 
* When we build the vue application the content in the public folder will be copied into the build output file which is not proccessed by webpack are vue cli.
* This folder is typically used for assets that need to be publicly accessible, such as images, fonts, or static HTML files.
##node_modules
*  Managing dependencies and all dependencies are installed 