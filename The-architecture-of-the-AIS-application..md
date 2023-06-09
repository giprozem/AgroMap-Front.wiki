
    src - Contains the basic building blocks of an application.
***
      assets - The directory is used to store static resources such as images, fonts, or other files.

            fonts - Contains fonts, in our case in ttf format.
            i118n - Contains static translations in json format.
            cons - Contains icons only in svg format.
            images - Contains jpeg, png images.

***   
      environments - Contains environment-specific configuration files

            environment.develpment.ts - Contains environment variables that can be used during the development of your application.
            environment.ts - Contains environment variables that can be used during production of your application.
***  

      modules -  Contains a logical unit that encapsulates related components, directives. This helps organize and modularize the codebase, making it 
                 easier to maintain and reuse.

            api - Contains files related to API (Application Programming Interface) interaction and integration. It may contain files responsible for 
                  making HTTP requests, handling API responses, managing authentication or authorization, and defining API endpoints.

                     classes - Contains files that define the structure of classes or data models that represent entities and data structures used in 
                               API integration. These classes or models serve as the basis for data sent to or received from the API.
                                form.api.ts - Contains methods associated with the form.

                                dictionary.api.ts -  Contains HTTP requests related to help.
                                map.api.ts - Contains HTTP requests related to the map.
                                statistics.api.ts - Contains HTTP requests related to statistics.
                                user.api.ts - Contains HTTP requests and any user-related operations (registration, login, logout, deletion, etc.).
                                contour.api.ts - Contains HTTP requests related to paths.
                                etc
                   
                     models - Contains files that define data models that represent objects used in interaction with the API. These models define the 
                              data structure and properties that come from the server or are sent to the server via API (interfaces, types).

                              culture.model.ts - Contains mechanisms for defining the structure and form of data associated with cultures (interfaces, 
                                                  types).
                              district.model.ts - Contains mechanisms for defining the structure and form of data associated with districts (interfaces, 
                                                  types).
                              map.model.ts - Contains mechanisms for defining the structure and form of data associated with a map (interfaces, types).
                              region.model.ts - Contains mechanisms for defining the structure and form of data associated with regions (interfaces, 
                                                types).
                              soil.model.ts - Contains mechanisms for determining the structure and form of data associated with soil types (interfaces, 
                                              types).
                              etc.

