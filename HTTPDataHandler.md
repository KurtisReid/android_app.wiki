<sub>public class HTTPDataHandler </sub>

<sub>[/app/src/main/java/com/example/kreid/parsejsonblogspot/HTTPDataHandler.java](https://github.com/KurtisReid/android_app/blob/master/app/src/main/java/com/example/kreid/parsejsonblogspot/HTTPDataHandler.java)</sub>

Working   | yes |
--------- | ------


## Summary
* Establishes HTTP data connection to server
* returns a string
* original author: http://android--examples.blogspot.com/2015/05/how-to-parse-json-data-in-android.html


## Prerequisites: 
* valid URL is passed
* access to network
* server will send a response back
## Postreq:
* Opens HTTP connection to server
* variable to accept returning stream is a String

## Constructors

* HTTPDataHandler

## Methods

### GetHTTPData
<sub>public String GetHTTPData(String urlString)</sub>
* Takes URL as an argument
* attempts to estblish connection
* if successful, returns servers output as a string


