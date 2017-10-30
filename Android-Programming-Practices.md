## Content
* [Architecture Organisation](https://github.com/davidberard2/SOEN341GROUPC/wiki/Android-Programming-Practices#architecture-organisation)
* [Resource Organisation](https://github.com/davidberard2/SOEN341GROUPC/wiki/Android-Programming-Practices#resource-organisation)

## Architecture Organisation

### Use Gradle and its project structure

* Using Gradle and its default Android plugin allows processes to be defined locally, rather than by specific IDE configurations. This allows consistent builds and supports continuous integration.

### Use either Jackson, Gson or Moshi libraries to parse JSON data

* The above mentioned are wide-scoped and versatile API's made to support processing of JSON data, and are recommended to use.

### Carefully decide when and how to Activities and Fragments

* In general, Fragments are used for UI while Activities are used as controllers.

* Avoid using nested fragments whenever possible. While sometimes unavoidable, nested fragments are known to cause [matryoshka bugs](http://delyan.me/android-s-matryoshka-problem/)

* Avoid putting too much code in a single activity to help responsiveness, using them mainly for life cycle activities and Android-interfacing API.

* Avoid having activities without corresponding fragments 

### Avoid a deep hierarchy of views.

* Nesting many layouts such as LinearLayout can cause performance issues or stack overflows by inflating views into other views. 


## Resource Organisation

### XML Files

XML files should have the following layout:

* One attribute per line, indented to the same position.

* `android:id=""` as the first attribute 

* `android:layout` attributes at the top

* style attribute at the bottom

* closer `/>` tags occupy their own line, to facilitate adding new attributes


### Styles and Values XML

* Styles are important for reducing code in each XML file, and keeping a consistent theme throughout the application.

* Large style sheets can be split into multiple files, to facilitate reading the sheet and accessing information.

* Style sheet names may be arbitrary for the build system, but should be relevantly named. Example: styles.xml, styles_home.xml, styles_forms.xml etc.

* colors.xml should be used as a color sheet, rather than an item color sheet. Define each color used rather than the color of a specific item. 

* Similarly, dimens.xml should be for general dimensions rather than specific item dimensions.

* Attributes in Strings.xml should be named according to their function, rather than their text.

Example: `name="call_failed"> "Call Failed"` is much less useful than `name="error_message_call" > "Call Failed"` for other programmers. 

