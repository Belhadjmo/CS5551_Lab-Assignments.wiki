Mohammed Belhadj Larbi (03) <br>

Report:

In this lab, I created an android app that has a sign up page, the sign up page ask the user to take a picture on to of the standard information ( Name, username ...etc), after clicking on SignUp, the user will be directed to a home page which is a Map where the picture taking by the user is a marker pointing to the current location of the user. To create the image taking icon, I used a button  and an imageview icon, than I went to AndroidManifest.xml file and added the following line <br>
    "<uses-feature android:name="android.hardware.camera" android;required="true" />"
Then I went to SignUp.java file 
