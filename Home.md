## Starter Guide

### Other languages

* [Español](https://thescienceofcode.azurewebsites.net/Articles/Show/5bd4c94744064a5fd47ad3cd)

### Pre-requisites

* [Visual Studio 2017](https://visualstudio.microsoft.com/) installed and updated.

* [Web Essentials](https://marketplace.visualstudio.com/items?itemName=MadsKristensen.WebExtensionPack2017) installed.

### Preparing your project

* Create a new Web project on Visual Studio 2017. This *StarterKit* is optimized for **MVC ASP Core 2.1 applications**, you may find some differences on this guide if you are using other ASP Core versions. *This kit is not compatible with ASP Net Framework*.

* Let's clean up your project from some unnecessary files. Remove the following folders:

  ![Remove these folders](https://equilaterus.github.io/assets/img/bootstrap4starterkit/RemoveFiles.PNG)

### Downloading Bootstrap4.VisualStudio.StarterKit

* Navigate to https://github.com/equilaterus/Bootstrap4.VisualStudio.StarterKit/ and download the repository as ZIP.

  ![Download repo](https://equilaterus.github.io/assets/img/bootstrap4starterkit/Download.PNG)

* Open the folder where is located your project. You can do this using Visual Studio (be sure to left click your project NOT your solution).

  ![Open folder](https://equilaterus.github.io/assets/img/bootstrap4starterkit/OpenFolder.PNG)

* Copy the files that are **inside on the kit folder from the ZIP file** that you've previously downloaded form our repo. It will ask you to replace some files, say YES. At the end it should look like this:

  ![Copy files](https://equilaterus.github.io/assets/img/bootstrap4starterkit/CopyFiles.PNG)

### Final steps

* Let's go back to your Visual Studio (it is recommended to close it and reopen your project before continue).

* Restore the NPM packages. They will download jQuery and Bootstrap 4.

  ![Restore NPM](https://equilaterus.github.io/assets/img/bootstrap4starterkit/RestorePackages.PNG)

* Recompile the SCSS file located at *wwwroot/scss/theme.scss* to generate the CSS files (after this step it will be recompiled automatically after you do changes in that file).

  ![Recompile SCSS](https://equilaterus.github.io/assets/img/bootstrap4starterkit/RecompileScss.PNG)

* Activate the Bundle on Build to automatically minify and get Vendor files.

  ![Activate Bundle on build](https://equilaterus.github.io/assets/img/bootstrap4starterkit/BundleOnBuild.PNG)

* Customize your files to create an awesome theme!

  ![User files](https://equilaterus.github.io/assets/img/bootstrap4starterkit/UserFiles.PNG)