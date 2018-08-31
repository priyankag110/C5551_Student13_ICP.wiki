#### Student Class Id: 13
#### Student Name: Priyanka Gaikwad

#### Partner Name: Tejaswi Ayyadapu
#### Class id: 3

Github link for Parteners work: https://github.com/Tejaswi789/C5551_Studen-id3_ICP/wiki/ICP-2

# Weather Display Application:

* ## Problem Statement:
    
    Create a single page application using bootstrap framework 

    1. The page should have two text fields that takes state code for example: MO and city name: Kansas City 

    2. Pass those values and display weather details of the city like temperature and weather condition for next 5 hours.

* ## Framework:
    Used Bootstrap framework along with html,CSS and Angular JS 
    to develop the web application.
    * Bootstrap Framework: To make responsive and dynamic webpage

* ## Objective:
    User should be allowed to enter City Code and City Name via text box. It should display weather for next 5 hours to 
    user.

* ## User Interface:
    
User has given City code = GA and City Name = Cumming and it has displayed weather conditions for same.

![](https://github.com/priyankag110/C5551_Student13_ICP/blob/master/ICP-2/images/Final_UI.PNG)

* ## Approach:

  *  HTML: It is used to define basic structure and layout of webpage using basic tags such as header,title and table etc.
     ![](https://github.com/priyankag110/C5551_Student13_ICP/blob/master/ICP-2/images/User_Input.PNG)
  
  *  CSS: CSS stands for Cascading Style Sheets. CSS is used to display data in proper format to look weather conditions 
     in more organized way.
     ![](https://github.com/priyankag110/C5551_Student13_ICP/blob/master/ICP-2/images/CSS.PNG)


  *  Angular JS: AngularJS is a structural framework for dynamic web apps.

  *  Google API: To display weather details, google API is used.
 

* ## Input Module:

A simple form is presented to the user, with city code and City Name( expected from User)

![](https://github.com/priyankag110/C5551_Student13_ICP/blob/master/ICP-2/images/html%20tags.PNG)

The AngularJS application is defined by  ng-app="weather". 
The ng-controller="weatherctrl" attribute is an AngularJS directive. 
AngularJS will invoke the controller with a $scope object.
![](https://github.com/priyankag110/C5551_Student13_ICP/blob/master/ICP-2/images/ng_controller.PNG)

There is a validation on input City Code which doesnt allows user to put more than 2 characters in city code field.

![](https://github.com/priyankag110/C5551_Student13_ICP/blob/master/ICP-2/images/validation.PNG)

Weather conditions are retrieved via API and ng-repeat function is used to iterate the process.

![](https://github.com/priyankag110/C5551_Student13_ICP/blob/master/ICP-2/images/javascript.PNG)

* ## Output:
Weather conditions are displayed as follows:
![](https://github.com/priyankag110/C5551_Student13_ICP/blob/master/ICP-2/images/weather.PNG)

* ## References:
   http://api.wunderground.com/api/4bbbc25f4f5946dd/hourly/q/state%20code/cityname.json
   https://www.csi.cuny.edu/sites/default/files/pdf/administration/ops/2letterstabbrev.pdf



















