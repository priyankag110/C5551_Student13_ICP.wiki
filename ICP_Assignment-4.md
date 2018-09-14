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




    By creating two spinners Spinner 1 (Source) and Spinner 2 ( Target), we added view by using **findViewById** and 
    assigning spinner_fr and spinner_to to them.

    By creating adapter, we are assigning array list of Language Names to this adapter.
    The **createFromResource** method allows us to create an **ArrayAdapter** from the string array resource. ( Language 
    Names)

    The **setDropDownViewResource** method is used to specify the layout file used to represent each item in the dropdown. 
    We use the in-built **simple_spinner_dropdown_item** layout file provided by the android platform.


   To get a list of languages to translate go to following link:

   [Yandex API](https://tech.yandex.com/translate/doc/dg/reference/getLangs-docpage/)


   The TranslateActivity code that the Yandex API is being used for translations:
