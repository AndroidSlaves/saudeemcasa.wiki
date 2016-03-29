[Naming Files][1]


# **1. Naming Files**

  All the project file's content must be named in English. The name of the files in Java must have the same name of the Class. Java establishes an order that must be used in the file:
* Package
* Imports
* Class and it's methods.

# **2. Classes**

  The name of the classes must begin with capital letter in the singular, and must not be abbreviated. The following rules must be followed:

* Names made by multiple letters must follow the standard UpperCamelCase, where each word will begin with a **capital letter**. 
* The name must not have any characters other than the letter of the alphabet. 

The functional order of the components of the class are:

* Constants
* Attributes of the class
* Attributes of the instance
* Constructors
* Main methods
* Helper methods

Example of Code:

```javascript
public class Stablishment {

}
```

# **3. Methods**

  All methods will have their initial & final parameters without a space between the opening and closing of their parenthesis. Each aditional parameter will have a comma at the end of the following and a ' '(space) for the beginning of the new parameter.

```javascript
public void onStatusChanged(String provider, int status, Bundle extras) {

}
```

# **4. Attributes/Variables**

The attributes must follow this formatting standard:

* Only one declaration in each line.
* The names must follow the standard lowerCamelCase.
* They can't be abbreviated.
* They can't have special characters.
* For constant names with two names, they need to be separated with the underscore and be written all with capital letters.
* Global variables should not be used, but if it must then it shall follow the java pattern: name_name

```javascript
public class Stablishment {

    private String latitude = "";
    private String longitude = "";
    private String type = "";
    private String postalCode = "";
}
```
```javascript
public class Search extends Bean {
	public static int course_search = 0;
	public static int institution_search = 1;
}
```
# **5. Line length**

Avoid lines longer than 80 characters. When a statement won't fill in a single line, it may be necessary to break it.
