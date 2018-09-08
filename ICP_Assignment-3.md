#### Student Class Id: 13
#### Student Name: Priyanka Gaikwad

#### Partner Name: Tejaswi Ayyadapu
#### Class id: 3

Github link for Parteners work: https://github.com/Tejaswi789/C5551_Studen-id3_ICP/wiki/ICP-2

# Mashup Application:

* ## Problem Statement:

 1. Create your own necessary keys (Nutritionix and IBM Watson text to speech API’s) to complete assignment.

 2. Make an application using API to display following info:Calories and serving weight in grams.

 3. Use Watson Text to speech API using API to speak out the searched keyword.

* ## Framework:
    Angular JS using Bootstrap Framework

* ## Objective:
    User should be allowed to enter ingredient name and Calories/Serving weight is displayed. User should be able to 
    listen to ingredient name via text to speech API.

* ## User Interface:
   User should be able to view Calories/Serving weight of ingredient:
 ![](https://github.com/priyankag110/C5551_Student13_ICP/blob/master/ICP-3/images/UI-1.PNG)



* ## Approach:

 1. Creation of Keys for Nutritionix and IBM watson:
    By creating account for respective API keys are created respectively.
 
 2. HTML and CSS to create website basic structure/styling.

 3. Use of API to display data from API in your application.
 
 4. Use of IBM Watson to create audio for ingredient name.

* ## Input Modules:

* ### HTML Input Form:

  This form contains the recipe text field and search button to display Calories and Serving weight:
![](https://github.com/priyankag110/C5551_Student13_ICP/blob/master/ICP-3/images/HTML-User%20input%20code.PNG)

* ### Angular - Nutritionix API:

  This function creates the API url for Nutritionix, then uses Angular's JS functionality to retrieve ingredient details 
  from API and stores them in scope variable and displays them in table format in HTML.
![](https://github.com/priyankag110/C5551_Student13_ICP/blob/master/ICP-3/images/Nutritionix.PNG)

* ### Angular - Watson API:

  This JavaScript code builds the API url and creates a new Audio object, passing in the URL to load the audio and then 
  play it.
![](https://github.com/priyankag110/C5551_Student13_ICP/blob/master/ICP-3/images/Angular%20Watson.PNG)

* ## Output:

User can input values for ingredient name and able to view details and audio clip corresponding to it:

![](https://github.com/priyankag110/C5551_Student13_ICP/blob/master/ICP-3/images/UI.PNG)
![](https://github.com/priyankag110/C5551_Student13_ICP/blob/master/ICP-3/images/UI-1.PNG)

* ## Video Link for entire execution:

[Mashup Application](https://youtu.be/JrYxIvLmRgQ)

* ## References:

**Nutritionix API:** https://api.nutritionix.com/v1_1/search/“Your search term”?results=0:1&fields=*&appId=”Your app ID”&appKey=”Your API key”

**IBM Watson API:** https://stream.watsonplatform.net/text-to-speech/api/v1/synthesize?username=f61d1286-72ec-4d67-a0a2-16969a62acac&password=4AmGC8jSSy5G&text=”Your search term”
 
  