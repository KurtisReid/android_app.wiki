# MainActivity 
<sub>public class MainActivity extends Activity </sub>

<sub>[app/src/main/java/com/example/kreid/parsejsonblogspot/MainActivity.java](https://github.com/KurtisReid/android_app/blob/master/app/src/main/java/com/example/kreid/parsejsonblogspot/MainActivity.java)</sub>

Working   | yes |
--------- | ------

XML : [activity_main.xml](https://github.com/KurtisReid/android_app/blob/master/app/src/main/res/layout/activity_main.xml)

## Prerequisites: 
* API and mongoDB server are running.
* System able to access network

## Postreq:
* Recommendations are displayed

# Sub-classes
* [ProcessJSON](https://github.com/KurtisReid/android_app/wiki/ProcessJSON)

## Methods


### onCreate
Type | Name | Description 
---- | ---- | -----------


Impliments contactList as a new ArrayList. Impliments the buttons.

Calls ProcessJSON with urlString as a parameter.


Displays information stored in contactList as a list. Listenes for list item(myList) to be clicked.
If myList is clicked, data put into intent and sent to [moreInfoActivity](null).

If settings button is clicked, SettingsActivity is started.

If loc_cal button is clicked, calender_and_location is started.


## Variables

### Global
Type | Name | Description 
---- | ---- | -----------
String | urlString | string specifying url
String | TAG_type | Tag for type in json file
String | TAG_effect_on_distance | Tag for effect_on_distance in json file
String | TAG_title | Tag for title in json file
String | TAG_when | Tag for when in json file
String | TAG_institution | Tag for institution in json file
String | TAG_where | Tag for where in json file
String | TAG_contributes | Tag for contributes in json file
ArrayList | contactList | object that data from json file is stored into




## Future changes:
- [ ] Check for LFST id
- [ ] New user interface
- [ ] integrate settings






