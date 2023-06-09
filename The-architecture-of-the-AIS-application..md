             
![agromap-mind-map](https://github.com/giprozem/AgroMap-Front/assets/135110135/944b42f2-2a3c-4e26-bf32-40b216946c47)


       ● src - Contains the basic building blocks of an application
***

        ○ assets - The directory is used to store static resources such as images, fonts, or other ﬁles.

        ■ fonts - Contains fonts, in our case in ttf format

        ■ i118n - Contains static translations in json format

        ■ icons - Contains icons only in svg format

        ■ images - Contains jpeg, png images
***
        ○ environments - Contains environment-speciﬁc conﬁguration ﬁles


        ■ environment.develpment.ts - Contains environment variables that can be used during

        the development of your application.

        ■ environment.ts - Contains environment variables that can be used during production of

        your application.
***
        ○ modules - Contains a logical unit that encapsulates related components, directives. This helps

        organize and modularize the codebase, making it easier to maintain and reuse.


        ■ api - Contains ﬁles related to API (Application Programming Interface) interaction and

        integration. It may contain ﬁles responsible for making HTTP requests, handling API responses,

        managing authentication or authorization, and deﬁning API endpoints.
  

        ● classes - Contains ﬁles that deﬁne the structure of classes or data models that

        represent entities and data structures used in API integration. These classes or models

        serve as the basis for data sent to or received from the API.


        ○ form.api.ts - Contains methods associated with the form.

        ○ dictionary.api.ts - Contains HTTP requests related to help.

        ○ map.api.ts - Contains HTTP requests related to the map.

        ○ statistics.api.ts - Contains HTTP requests related to statistics.

        ○ user.api.ts - Contains HTTP requests and any user-related operations

        (registration, login, logout, deletion, etc.).

        ○ contour.api.ts - Contains HTTP requests related to paths.

        ○ etc


        ● models - Contains ﬁles that deﬁne data models that represent objects used in

        interaction with the API. These models deﬁne the data structure and properties that

        come from the server or are sent to the server via API (interfaces, types).


        ○ culture.model.ts - Contains mechanisms for deﬁning the structure and

        form of data associated with cultures (interfaces, types).

        ○ district.model.ts - Contains mechanisms for deﬁning the structure and

        form of data associated with districts (interfaces, types).

        ○ map.model.ts - Contains mechanisms for deﬁning the structure and form

        of data associated with a map (interfaces, types).

        ○ region.model.ts - Contains mechanisms for deﬁning the structure and

        form of data associated with regions (interfaces, types).

        ○ soil.model.ts - Contains mechanisms for determining the structure and

        form of data associated with soil types (interfaces, types).

        ○ etc.


        ● api-interceptor.service.ts - Contains the code responsible for intercepting and

        processing HTTP requests and responses to the API. This interceptor service can

        perform various tasks such as adding authorization headers, error handling, logging, or

        data transformation.

        ● api.module.ts - Contains the deﬁnition and conﬁguration of the module associated

        with interacting with the API. This module may include services, providers, interceptors

        and other components related to working with the API.

        ● api.service.ts - Contains the code responsible for interacting with the API, sending

        HTTP requests, and receiving responses from the server. This service provides methods

        to perform CRUD (Create, Read, Update, Delete) operations and other API related actions.

        Also in our application, it serves as a kind of cluster of other requests, simplifying

        dependency management, provides centralized access to API functionality, and ensures

        modularity and separation of concerns in the project code.

        ■ app - Serves as the main directory where the main functionality of the application is developed

        and organized. It serves as an entry point for development and contains the components,

        modules, and services required for the application to function.


        ■ ui - Contains ﬁles responsible for displaying and interacting with the application's user interface.

        These ﬁles typically include components, templates, styles, and other resources related to the

        user interface. Each component in this directory is an independent piece of code that can be

        used in any component hierarchy.
***
        ○ constants.scss - Contains constant values such as constants, settings, or enums. These ﬁles

        provide a centralized place to deﬁne and manage constant values that can be used in different parts of

        the application. The purpose of the "constants" directory is to provide a uniform and centralized storage

        of constant values so that they can be easily used and updated in different parts of the application. This

        improves the maintainability, manageability, and changeability of the application.

        ○ index.html - Is the main HTML ﬁle that is loaded by the web browser when the application is

        opened. It deﬁnes the structure and content of the application's home page.

        ○ main.ts - Is the main TypeScript ﬁle that is the entry point for executing application code.

        ○ style.scss - Is a ﬁle that contains CSS styles for styling and visual styling of web application user

        interface elements. It uses the Sass syntax, which is an extended version of CSS with additional features

        such as variables, nesting, mixins, and other features.
***
        ● .dockerignore - Contains a list of ﬁles, directories, or templates that Docker should ignore when building a

        context to build a Docker image. The ﬁles listed in ".dockerignore" will not be copied to the container during image

        build, which can reduce the size and improve performance of the Docker image.

***
        ● .editorconfig - Contains a set of code formatting rules and settings for various ﬁles in a project. It deﬁnes

        standards for indentation, character encoding, line breaks, and other aspects of code formatting.

***
        ● .gitignore - Contains a list of ﬁles, directories, or patterns that Git should ignore when tracking changes to a

        repository. Files speciﬁed in ".gitignore" will not be added to the index and will not be included in the commit

        history.

***
        ● angular.json - Contains the project conﬁguration, including build settings, dependencies, resources,

        compilation, and other settings. It is part of the Angular CLI framework and is used to manage the process of

        building and deploying an Angular application.

***
        ● docker-compose.yml - Contains a description and conﬁguration of containers and services that should

        be run together as part of a Docker composition. The ﬁle deﬁnes which containers should be created, which

        Docker images to use, which ports to proxy, which environment variables to set, and other options.

***
        ● Dockerfile - Contains steps to create a Docker image that includes everything you need to run your

        application. The ﬁle contains instructions for installing dependencies, copying ﬁles, setting up the environment,

        and running the application in a container.

***
        ● package-lock.json - This is a ﬁle created by npm during the package installation process and contains

        information about the speciﬁc package versions and their dependencies that have been installed in the project.

        The "package-lock.json" ﬁle is used to lock package versions and ensure reproducible installation of packages on

        different systems and development environments.

***
        ● package.json - Contains metadata about the project, including its name, version, author, description, and

        other information. It also contains a list of dependencies required for the project to work, as well as scripts that

        can be executed for various tasks such as starting the server, building the project, and others.

***
        ● tsconfig.app.json - Contains parameters and options for compiling TypeScript code inside an Angular

        application. It deﬁnes the TypeScript compiler settings such as source ﬁle paths, compilation options, ﬁles to

        include and exclude, and other application-speciﬁc settings.

***
        ● tsconfig.json - Contains parameters and options for compiling TypeScript code in the project. It deﬁnes the

        TypeScript compiler settings, such as source paths, compilation options, ﬁles to include and exclude, and other

        settings common to the entire project.

***
        ● tsconfig.spec - Contains speciﬁc settings for compiling source code for unit tests in a project. Unlike the

        main tsconﬁg.json ﬁle, "tsconﬁg.spec.json" contains test case-optimized settings to ensure eﬃcient compilation

        and running of unit tests.

***
        ● README.md - A Markdown text ﬁle that is used to provide a description, documentation, and other useful

        information about a project. The "README.md" ﬁle is often the ﬁrst ﬁle that a developer or user sees when

        opening a project, and is used to get to know the project and its main features.