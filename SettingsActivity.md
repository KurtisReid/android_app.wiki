
<sub>public class SettingsActivity extends AppCompatPreferenceActivity</sub>

<sub>[app/src/main/java/com/example/kreid/parsejsonblogspot/SettingsActivity.java](https://github.com/KurtisReid/android_app/blob/master/app/src/main/java/com/example/kreid/parsejsonblogspot/SettingsActivity.java)</sub>

Working   | no |
--------- | ------

XML : 
* [pref_headers.xml](https://github.com/KurtisReid/android_app/blob/master/app/src/main/res/xml/pref_headers.xml)
* [pref_general.xml](https://github.com/KurtisReid/android_app/blob/master/app/src/main/res/xml/pref_general.xml)
* [pref_location.xml](https://github.com/KurtisReid/android_app/blob/master/app/src/main/res/xml/pref_location.xml)
* [pref_notification.xml](https://github.com/KurtisReid/android_app/blob/master/app/src/main/res/xml/pref_notification.xml)
* [pref_social_net.xml](https://github.com/KurtisReid/android_app/blob/master/app/src/main/res/xml/pref_social_net.xml)
* [pref_data_sync.xml](https://github.com/KurtisReid/android_app/blob/master/app/src/main/res/xml/pref_data_sync.xml)


## Prerequisites: 
* API and mongoDB server are running.
* System able to access network

## Postreq:
* Recommendations are displayed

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

