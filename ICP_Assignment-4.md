#### Student Class Id: 13
#### Student Name: Priyanka Gaikwad

#### Partner Name: Tejaswi Ayyadapu
#### Class id: 3

Github link for Parteners work: https://github.com/Tejaswi789/C5551_Studen-id3_ICP/wiki/ICP-3

# Translate Application:


* ## Problem Statement:

1. Change the login username and password validation to your name and password.

2. Change the Translate activity so that the user will be able to select any two of the available languages one as his source and the other as the target language to be translated to.

3. Create a logout button in translate page to take back the user to login page.


* ## Objective:
    User should be allowed to translate text from source language to target language.


* ## Approach:

  Mentioned approach taken to implement requirements mentioned above.


* ## Requirement 1:
  
  Change the login username and password validation to your name and password.

  Changed the User Name & Password ``` checkCredentials ``` function within the **LoginActivity.java** file. 


```
boolean validationFlag = false;
        //Verify if the username and password are not empty.
        if(!userName.isEmpty() && !password.isEmpty()) {
            if(userName.equals("priyanka") && password.equals("abcd")) {
                validationFlag = true;
```

   ![Login Page](https://github.com/priyankag110/C5551_Student13_ICP/blob/master/ICP-4/TranslateApp/images/Login.PNG)


* ## Requirement 2:

   Change the Translate activity so that the user will be able to select any two of the available languages one as his 
   source and the other as the target language to be translated to.

  Added a linear layout inside **content_translate.xml** layout file and spinners are created as shown below:

 
  Created two spinners( drop down menus) for user to select Source and Target language:

```
 <Spinner
                android:id="@+id/spinner_fr"
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:layout_weight="1"
                android:prompt="@string/Source_Language_title"
                android:visibility="visible" />

            <Spinner
                android:id="@+id/spinner_to"
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:layout_weight="1"
                android:prompt="@string/Target_Language_title"
                android:visibility="visible" />
```

 
Created 2 array for Language Names in **strings.xml** and corresponding language codes to pass to spinners:


```
    public class TranslateActivity extends AppCompatActivity {

    String API_URL = "https://api.fullcontact.com/v2/person.json?";
    String API_KEY = "b29103a702edd6a";
    String sourceText;
    TextView outputTextView;
    Context mContext;
    private Spinner spinner1, spinner2;
    String fromLang,ToLang;
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_translate);
        Toolbar toolbar = (Toolbar) findViewById(R.id.toolbar);
        setSupportActionBar(toolbar);
        outputTextView = (TextView) findViewById(R.id.txt_Result);
        spinner1 = (Spinner) findViewById(R.id.spinner_fr);
        spinner2 = (Spinner) findViewById(R.id.spinner_to);
        ArrayAdapter adapter = ArrayAdapter.createFromResource(this, 
        R.array.Language_Names,android.R.layout.simple_spinner_item);
        adapter.setDropDownViewResource(android.R.layout.simple_spinner_dropdown_item);
        spinner1.setAdapter(adapter);
        spinner2.setAdapter(adapter);
    }

```

  
* ## Explanation:

    By creating two spinners Spinner 1 (Source) and Spinner 2 ( Target), we added view by using **findViewById** and 
    assigning spinner_fr and spinner_to to them.

    By creating adapter, we are assigning array list of Language Names to this adapter.
    The **createFromResource** method allows us to create an **ArrayAdapter** from the string array resource. ( Language 
    Names)

    The **setDropDownViewResource** method is used to specify the layout file used to represent each item in the dropdown. 
    We use the in-built **simple_spinner_dropdown_item** layout file provided by the android platform.


   To get a list of languages to translate go to following link:

   [Yandex API](https://tech.yandex.com/translate/doc/dg/reference/getLangs-docpage/)


   The TranslateActivity code that the Yandex API is being used for translations is updated as shown above:

   Updated API url with source as below:

``` 
public void translateText(View v) {
        TextView sourceTextView = (TextView) findViewById(R.id.txt_Email);

        sourceText = sourceTextView.getText().toString();
        fromLang = getResources().getStringArray(R.array.Language_Codes)[spinner1.getSelectedItemPosition()];
        ToLang = getResources().getStringArray(R.array.Language_Codes)[spinner2.getSelectedItemPosition()];

        String getURL = "https://translate.yandex.net/api/v1.5/tr.json/translate?" +
                "key=trnsl.1.1.20151023T145251Z.bf1ca7097253ff7e." +
                "c0b0a88bea31ba51f72504cc0cc42cf891ed90d2&text=" + sourceText +"&" +
                "lang=" +fromLang+ "-" +ToLang+ "&[format=plain]&[options=1]&[callback=set]";//The API service URL
        final String response1 = "";
```

    User can see main UI as follows:

![](https://github.com/priyankag110/C5551_Student13_ICP/blob/master/ICP-4/TranslateApp/images/mainui.PNG)

* ## Requirement 3:


   Create a logout button in translate page to take back the user to login page.

   We need to create a new function for the Logout button to call. In the **TranslateActivity.java**, create a new 
   function as shown below:

```
   public void logout(View v) {
        Intent redirect = new Intent(TranslateActivity.this, LoginActivity.class);
        startActivity(redirect);
    }

```
   Go to **content_translate.xml** and click on your Logout button. In the properties, change the onClick property to 
  logout(view v) function.

User has given source and Target languages as shown:

![](https://github.com/priyankag110/C5551_Student13_ICP/blob/master/ICP-4/TranslateApp/images/translate.PNG)

![Translated text](https://github.com/priyankag110/C5551_Student13_ICP/blob/master/ICP-4/TranslateApp/images/final.PNG)


* ## Video link:

[Video Link](https://youtu.be/qyRlK-S7TvM)


* ## Questions:

 1.   Differentiate Liner/Framed/Relative and Constrained layout:

      Linear Layout: A layout that organizes its children into a single horizontal or vertical row. It creates a 
      scrollbar if the length of the window exceeds the length of the screen.It means you can align views one by one 

      Framed Layout:  It behaves as a single object and its child views are get overlapped over each other. Frame Layout 
      takes the size of as per the biggest child element.
      
      Relative Layout: This enables you to specify the location of child objects relative to each other (child A to the 
      left of child B) or to the parent (aligned to the top of the parent). It is based on relation of views from its 
      parents and other views.
   
      Constrained Layout:  is similar to a RelativeLayout in that it uses relations to position and size widgets, but has 
      additional flexibility and is easier to use in the Layout Editor.


 2.   Differentiate - implicit and explicit intent

     Explicit Intent: Explicit intent names the component.

     Implicit Intent: Implicit Intents have not specified a component.

     The java class which should be called Implicit intent asked the system to perform a service without telling the 
     system which java class should do this service.

 
3. Do android apps have main():
    
   In core Java programs we need a main() method, because while executing the byte code the JVM will search for the main() 
   method in the class and start executing there.

   In the case of Android, the Dalvik Virtual Machine is designed to find a class which is a subclass of Activity and 
   which is set as a LAUNCHER to start the execution of the application from its onCreate() method, so there is no need of 
   a main() method.

   

  




