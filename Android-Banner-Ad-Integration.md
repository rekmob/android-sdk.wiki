###1) Put the Rekmob dependency into your gradle build file
``` 
repositories{
    maven{
        url "http://dl.bintray.com/rekmob/android-sdk"
      }
    }
dependencies {
    compile 'com.rekmob:android-sdk:3.3.0@aar'
    compile 'com.google.android.gms:play-services:8.4.0'
    compile 'com.google.android.gms:play-services-ads:8.4.0'
} 
```
### 2) Check your **AndroidManifest.xml** file and add following permissions and activities.
```
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```
```
<activity android:name="com.rekmob.ads.RekmobActivity" android:configChanges="keyboardHidden|orientation" />
<activity android:name="com.rekmob.ads.MraidActivity" android:configChanges="keyboardHidden|orientation" />
<activity android:name="com.rekmob.common.RekmobBrowser" android:configChanges="keyboardHidden|orientation" />

<!-- Google Play Service --> 
<meta-data android:name="com.google.android.gms.version" android:value="@integer/google_play_services_version" /> 
<activity android:name="com.google.android.gms.ads.AdActivity" android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize"/>
```
### 3) Define an ad view on your layout file(Layout/main.xml).

```
<com.rekmob.ads.RekmobView 
  android:id="@+id/rekmobAdView"
  android:layout_width="wrap_content"
  android:layout_height="wrap_content"
  android:layout_gravity="center" 
/>

```
### 4)	Finally, add codes into Activity.
	
> Simple configuration is like below code. Don't forget to destroy view onDestroy method!

```
 public class MainActivity extends Activity{
    
    // get ad unit key from rekmob.com
    static final String REKMOB_AD_UNIT_ID = "ad unit key";
    
    RekmobView rekmobView;
    
    @Override
    protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    	setContentView(R.layout.main);
    
    	**** Your codes*****
    	// Rekmob integration
        rekmobView = (RekmobView) findViewById(R.id.rekmobAdView);
    	rekmobView.setAdUnitId(REKMOB_AD_UNIT_ID);
    	rekmobView.loadAd();
    
    	**** Your code ******
    }
    
    /* **Don’t forget to override destroy method** */
    @Override
    protected void onDestroy() {
    	if (rekmobView!=null) {
    	    rekmobView.destroy();
    	}
          super.onDestroy();
    }
 }
  
```