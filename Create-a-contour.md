Create a contour

Creating a polygon involves representing continuous data as a set of lines or curves that connect points of equal value. Contour lines are used to visualize and analyze various types of data such as altitude, temperature, population density,or any other continuous value.

In order to create a new contour,a POST request is sent to - [URL/gip/contour/](https://adminagro.24mycrm.com/gip/polygons-in-screen/) List of fields for contour creation:



|**Name**|**Field**|**Type**|**Status**|
| - | - | - | - |
|Polygon|polygon|LatLngBounds|required![](Aspose.Words.86ab8158-4e46-4b16-837c-4cbdfd730add.067.png)|
|Ayil district|**example**|integer|required![](Aspose.Words.86ab8158-4e46-4b16-837c-4cbdfd730add.068.png)|
|Year|**year**|integer|required![](Aspose.Words.86ab8158-4e46-4b16-837c-4cbdfd730add.069.png)|
|Code soato|**code\_soato**|string|optional![](Aspose.Words.86ab8158-4e46-4b16-837c-4cbdfd730add.070.png)|
|Inc|**ink**|string|optional![](Aspose.Words.86ab8158-4e46-4b16-837c-4cbdfd730add.071.png)|
|Square|**area\_ha**|integer|optional![](Aspose.Words.86ab8158-4e46-4b16-837c-4cbdfd730add.072.png)|
|Productivity|**productivity**|integer|optional![](Aspose.Words.86ab8158-4e46-4b16-837c-4cbdfd730add.073.png)|
|soil type|**soil\_class**|integer|optional![](Aspose.Words.86ab8158-4e46-4b16-837c-4cbdfd730add.074.png)|
|Culture|**culture**|integer|optional![](Aspose.Words.86ab8158-4e46-4b16-837c-4cbdfd730add.075.png)|