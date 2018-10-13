# ASE Lab Assignment 2

### Team Info

**Member 1**

**Name:** Adisekhar raju uppalapati

**email:** auc2b@mail.umkc.edu

**class id:** 55


**Name:** Venkata siva sai ram torlikonda

**email:** vtpr9@mail.umkc.edu

**class id:** 54

**video url**:[https://drive.google.com/file/d/1rbDemSyWf6b43X6PGgZQKLGoDUKcoDgu/view?usp=sharing](https://drive.google.com/file/d/1rbDemSyWf6b43X6PGgZQKLGoDUKcoDgu/view?usp=sharing)
***


## Part1:

### Requirements
* To create an android application which has following features
* Login and Registration activities using Realtime cloud storage services like firebase.
* Home activity should have Machine Learning api of our choice
* And should use any android built in features like camera etc.

### Firebase authentication with android
* we have to create a project in console.google.firebase.com.
* we have to give android project package name to our firebase app and download google-services.json file and paste it in app level gradle file
* Add class path to project level gradle “classpath 'com.google.gms:google-services:4.0.1'”
* Add dependency and plugin “apply plugin: 'com.google.gms.google-services'”
* “implementation 'com.google.firebase:firebase-core:16.0.1'”

### Login Activity
* signinwithemailpassword()
![https://github.com/sekhar1926/CS5551_TEAM15_LABASSIGNMENTS/blob/master/LAB2/Documentation/part1/login.PNG?raw=true](https://github.com/sekhar1926/CS5551_TEAM15_LABASSIGNMENTS/blob/master/LAB2/Documentation/part1/login.PNG?raw=true)
* Login activity design
![https://github.com/sekhar1926/CS5551_TEAM15_LABASSIGNMENTS/blob/master/LAB2/Documentation/part1/Screenshot_20181012-133331.png?raw=true](https://github.com/sekhar1926/CS5551_TEAM15_LABASSIGNMENTS/blob/master/LAB2/Documentation/part1/Screenshot_20181012-133331.png?raw=true)

### Registration Activity
* createuserwithemailpassword()
![https://github.com/sekhar1926/CS5551_TEAM15_LABASSIGNMENTS/blob/master/LAB2/Documentation/part1/Registe.PNG?raw=true](https://github.com/sekhar1926/CS5551_TEAM15_LABASSIGNMENTS/blob/master/LAB2/Documentation/part1/Registe.PNG?raw=true)
* Registration activity design
![https://github.com/sekhar1926/CS5551_TEAM15_LABASSIGNMENTS/blob/master/LAB2/Documentation/part1/Screenshot_20181012-133335.png?raw=true](https://github.com/sekhar1926/CS5551_TEAM15_LABASSIGNMENTS/blob/master/LAB2/Documentation/part1/Screenshot_20181012-133335.png?raw=true)

### Main Activity
* We used Firebase ML kit Text recognition api which uses cloud vision api
* Enable cloud api in firebase ml kit
* Add dependencies for ml vision

* Text recognition function
![https://github.com/sekhar1926/CS5551_TEAM15_LABASSIGNMENTS/blob/master/LAB2/Documentation/part1/Vision%20api.PNG?raw=true](https://github.com/sekhar1926/CS5551_TEAM15_LABASSIGNMENTS/blob/master/LAB2/Documentation/part1/Vision%20api.PNG?raw=true)
* Main activity design
![https://github.com/sekhar1926/CS5551_TEAM15_LABASSIGNMENTS/blob/master/LAB2/Documentation/part1/Screenshot_20181012-133810.png?raw=true](https://github.com/sekhar1926/CS5551_TEAM15_LABASSIGNMENTS/blob/master/LAB2/Documentation/part1/Screenshot_20181012-133810.png?raw=true)

## Result screenshots

* If you click on get text button it will extract text from given input image and displays text in toast.

![https://github.com/sekhar1926/CS5551_TEAM15_LABASSIGNMENTS/blob/master/LAB2/Documentation/part1/Screenshot_20181012-133235.png?raw=true](https://github.com/sekhar1926/CS5551_TEAM15_LABASSIGNMENTS/blob/master/LAB2/Documentation/part1/Screenshot_20181012-133235.png?raw=true)

![https://github.com/sekhar1926/CS5551_TEAM15_LABASSIGNMENTS/blob/master/LAB2/Documentation/part1/Screenshot_20181012-133815.png?raw=true](https://github.com/sekhar1926/CS5551_TEAM15_LABASSIGNMENTS/blob/master/LAB2/Documentation/part1/Screenshot_20181012-133815.png?raw=true)

## Part2:

### Requirements
* Create an ionic mashup application of atleast two web services
* Use atleast one cordova plugin

* Login and Register Page
![https://github.com/sekhar1926/CS5551_TEAM15_LABASSIGNMENTS/blob/master/LAB2/Documentation/part2/login_register.PNG?raw=true](https://github.com/sekhar1926/CS5551_TEAM15_LABASSIGNMENTS/blob/master/LAB2/Documentation/part2/login_register.PNG?raw=true)
* design
![https://github.com/sekhar1926/CS5551_TEAM15_LABASSIGNMENTS/blob/master/LAB2/Documentation/part2/Screenshot_20181012-233853.png?raw=true](https://github.com/sekhar1926/CS5551_TEAM15_LABASSIGNMENTS/blob/master/LAB2/Documentation/part2/Screenshot_20181012-233853.png?raw=true)

* Home Page
* We used a duckduckgo search api in our app
* and text recognition app
![https://github.com/sekhar1926/CS5551_TEAM15_LABASSIGNMENTS/blob/master/LAB2/Documentation/part2/Screenshot_20181012-233911.png?raw=true](https://github.com/sekhar1926/CS5551_TEAM15_LABASSIGNMENTS/blob/master/LAB2/Documentation/part2/Screenshot_20181012-233911.png?raw=true)

![https://github.com/sekhar1926/CS5551_TEAM15_LABASSIGNMENTS/blob/master/LAB2/Documentation/part2/home.PNG?raw=true](https://github.com/sekhar1926/CS5551_TEAM15_LABASSIGNMENTS/blob/master/LAB2/Documentation/part2/home.PNG?raw=true)

![https://github.com/sekhar1926/CS5551_TEAM15_LABASSIGNMENTS/blob/master/LAB2/Documentation/part2/Screenshot_20181012-233926.png?raw=true](https://github.com/sekhar1926/CS5551_TEAM15_LABASSIGNMENTS/blob/master/LAB2/Documentation/part2/Screenshot_20181012-233926.png?raw=true)

* Text recognition
![https://github.com/sekhar1926/CS5551_TEAM15_LABASSIGNMENTS/blob/master/LAB2/Documentation/part2/Screenshot_20181012-233932.png?raw=true](https://github.com/sekhar1926/CS5551_TEAM15_LABASSIGNMENTS/blob/master/LAB2/Documentation/part2/Screenshot_20181012-233932.png?raw=true)

![https://github.com/sekhar1926/CS5551_TEAM15_LABASSIGNMENTS/blob/master/LAB2/Documentation/part2/Text.PNG?raw=true](https://github.com/sekhar1926/CS5551_TEAM15_LABASSIGNMENTS/blob/master/LAB2/Documentation/part2/Text.PNG?raw=true)

## Test cases
1. email:non-empty correctly formatted ,password non empty, minimum 6 characters
 
if login it should go to home page

Status:pass

2. email:non-empty incorrectly formatted ,password empty

if login then it should not go to home page

status:pass

## contribution
1.member1:50%

2.member2:50%

## References
* icp6
* icp7

