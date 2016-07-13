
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

## Summary
* Displays a list of settings
   * location
   * calender
   *social networks
* provides access to settings

## Prerequisites: 
* Location services permission granted
* calendar access granted

## Postreq:
* User can modify settings

## Sub classes
* GeneralPreferenceFragment
* DataSyncPreferenceFragment
* NotificationPreferenceFragment
* SocialPreferenceFragment
* locationPreferenceFragment

### onCreate
Type | Name | Description 
---- | ---- | -----------





## Future changes:
- [ ] Check for LFST id
- [ ] New user interface
- [ ] integrate settings

