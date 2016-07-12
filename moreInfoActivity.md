<sub>public class moreInfoActivity extends AppCompatActivity </sub>

<sub>[/app/src/main/java/com/example/kreid/parsejsonblogspot/moreInfoActivity.java](https://github.com/KurtisReid/android_app/blob/master/app/src/main/java/com/example/kreid/parsejsonblogspot/moreInfoActivity.java)</sub>

Working   | yes |
--------- | ------

XML : [activity_more_info.xml](https://github.com/KurtisReid/android_app/blob/master/app/src/main/res/layout/activity_more_info.xml)

## Summary
* Displays more information about recommendation
* Allows users to accept recommendation
* button posts to server


## Prerequisites: 
* Intent passed to activity is properly lableded
* PUTJSON has proper url 
* API and mongoDB server are running.
* System able to access network

## Postreq:
* Recommendations is posted or not

## Methods


### onCreate
Type | Name | Description 
---- | ---- | -----------
TextView | tv | Displays data that corresponds to the label institution in the intent
TextView | title | Displays data that corresponds to the label title in the intent
TextView | type | Displays data that corresponds to the label type in the intent
TextView | location | Displays data that corresponds to the label location in the intent
TextView | contributes | Displays data that corresponds to the label contributes in the intent
Button | button | button that calls putJson when pressed

## Variables

### Global
Type | Name | Description 
---- | ---- | -----------
String | TAG_type | Tag for type in json file
String | TAG_effect_on_distance | Tag for effect_on_distance in json file
String | TAG_title | Tag for title in json file
String | TAG_when | Tag for when in json file
String | TAG_institution | Tag for institution in json file
String | TAG_where | Tag for where in json file
String | TAG_contributes | Tag for contributes in json file
ArrayList | contactList | object that data from json file is stored into




## Future changes:
- [ ] "Delete reccomendation" button
- [ ] Have id passed to intent
- [ ] Pass decision and url to putJson




