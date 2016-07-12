# ProcessJSON <sub><sub>subclass of MainActivity</sub></sub>
 <sub>private class ProcessJSON extends AsyncTask<String, Void, String></sub>



<sub>[app/src/main/java/com/example/kreid/parsejsonblogspot/MainActivity.java](https://github.com/KurtisReid/android_app/blob/master/app/src/main/java/com/example/kreid/parsejsonblogspot/MainActivity.java)</sub>

Working   | yes |
--------- | ------

## Summary
* Calls HTTPDataHandler, gets stream of data in json.
* Parses JSON file
* Puts Data into Hashmap


## Prerequisites: 
* String passed is a valid url
* Response from api is a string in JSON format



## Postreq:
* Data from json file is parsed and put into a hashmap

## Methods


### doInBackground
<sub>protected String doInBackground(String... strings)</sub>


Type | Name | Description 
---- | ---- | -----------
String | stream | String of json file returned from HTTPDataHandler
String | urlString | URL to pass to HTTPDataHandler
HTTPDataHandler | hh | instance of HTTPDataHandler used to get data from api

* Passes urlString to HTTPDataHandler class. 
* Expects string of json data. 
* Returns string.


### onPostExecute
<sub>protected void onPostExecute(String stream)</sub>


Type | Name | Description 
---- | ---- | -----------
HashMap<String, String> | contact | Hashmap that data taken from parsed file is organized and stored
JSONArray | reader | takes stream and translate it into a json arry
String array | arr[] | array that data from json object is temporary stored in while being parsed
JSONObject | object | spicifc object taken from json stream

* Takes String containing json file
* Parses json 
* stores in Hashmap





## Future changes:
- [ ] get more than one json object






