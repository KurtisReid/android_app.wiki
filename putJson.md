<sub>subclass of MainActivity</sub>

 <sub>private class ProcessJSON extends AsyncTask<String, Void, String></sub>



<sub>[app/src/main/java/com/example/kreid/parsejsonblogspot/putJson.java](https://github.com/KurtisReid/android_app/blob/master/app/src/main/java/com/example/kreid/parsejsonblogspot/putJson.java)</sub>

Working   | yes |
--------- | ------

## Summary
* Sends POST request to server

## Prerequisites: 
* String passed is a valid url
* server is running
* Passed string is in JSON format



## Postreq:
* Data from passed string is posted to server
* or Error returned

## Methods


### doInBackground
<sub>protected String doInBackground(String... strings)</sub>


Type | Name | Description 
---- | ---- | -----------
String | PostData | Temproray String of json file to be Posted to server
URL | url | URL to make the request to
HttpURLConnection | httpCon | http connexctor to open, send and recive requests to server
OutputStreamWriter | out | outputs stream to server


* Opens conncetion to server
* sends output
* waits for response
* listens for errors

## Future changes:
- [ ] take url and post data as passed arguments 
