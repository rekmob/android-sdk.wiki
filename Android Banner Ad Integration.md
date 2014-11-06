###1) Put the rekmob sdk library (rekmob-sdk-vx.jar) under “/libs” folder on your project.

> <i class="icon-bullseye"></i> Also rekmob sdk needs Android Support Library. To add on Eclipse: right click on your project > **Android Tools** > **Add Support Library**

![rekmob sdk libs](http://rekmob.s3.amazonaws.com/rekmobWiki/img/libs_sdk.png)

### 2) Please integrate Google Play Services to your project. 

> http://developer.android.com/google/play-services/setup.html

1) Install google play services. 

![play service install](http://rekmob.s3.amazonaws.com/rekmobWiki/img/play_service_install.png)

2) Import  google play services project into the workspace.

![play service import](http://rekmob.s3.amazonaws.com/rekmobWiki/img/new_application_project_existing.png)

![play service select](http://rekmob.s3.amazonaws.com/rekmobWiki/img/play_service.png)

3) Right click project folder and click **properties**

![properties android](http://rekmob.s3.amazonaws.com/rekmobWiki/img/protperties.jpg)

4) Select **Android** from left pane, and click **add** to select google play service.

![properties android lib](http://rekmob.s3.amazonaws.com/rekmobWiki/img/android_play_service_lib.png)

5) Select **Play Service Project** from list.

![android play_service](http://rekmob.s3.amazonaws.com/rekmobWiki/img/play_service_lib_add.jpg)

![android play_service_add](http://rekmob.s3.amazonaws.com/rekmobWiki/img/play_service_final.png)

### 3) Check your **AndroidManifest.xml** file.
```
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

### 4) Also check **AndroidManifest.xml** file again, below activities should be added.

```
<activity android:name="com.rekmob.ads.RekmobActivity" android:configChanges="keyboardHidden|orientation" />
<activity android:name="com.rekmob.ads.RekmobMraidActivity" android:configChanges="keyboardHidden|orientation" />
<activity android:name="com.rekmob.ads.RekmobBrowser" android:configChanges="keyboardHidden|orientation" />

<!-- Google Play Service --> 
<meta-data android:name="com.google.android.gms.version" android:value="@integer/google_play_services_version" /> 
<activity android:name="com.google.android.gms.ads.AdActivity" android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize"/>
```

![rekmob android manifest](http://rekmob.s3.amazonaws.com/rekmobWiki/img/manifestr.png)

### 5) Define an ad view on your layout file(Layout/main.xml).

```
<com.rekmob.ads.RekmobView 
  android:id="@+id/rekmobAdView"
  android:layout_width="wrap_content"
  android:layout_height="wrap_content"
  android:layout_gravity="center" 
/>

```

![rekmob android layout](http://rekmob.s3.amazonaws.com/rekmobWiki/img/rekmobView.png)

### 6)	At the end on your activity.
	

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

![rekmob android activity](http://rekmob.s3.amazonaws.com/rekmobWiki/img/activity.png)