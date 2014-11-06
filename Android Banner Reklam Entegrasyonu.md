###1) Rekmob reklam kütüphanesini (rekmob-sdk-vx.jar) “/libs” klasörü altına atınız.

> <i class="icon-bullseye"></i> Ayrıca android support kütüphanesini de eklemelisiniz:  Eclipse: projede sağ tıklayın > **Android Tools** > **Add Support Library**

![rekmob sdk libs](http://rekmob.s3.amazonaws.com/rekmobWiki/img/libs_sdk.png)

### 2) Google play services projesini bağlayınız ve ayarlarını yapınız. 

> http://developer.android.com/google/play-services/setup.html

2.1) Google play services projesini kurunuz.

![play service install](http://rekmob.s3.amazonaws.com/rekmobWiki/img/play_service_install.png)

2.2) Google play services projesini çalışma alanınıza ekleyiniz.

![play service import](http://rekmob.s3.amazonaws.com/rekmobWiki/img/new_application_project_existing.png)

![play service select](http://rekmob.s3.amazonaws.com/rekmobWiki/img/play_service.png)

2.3) Proje klasörünüze sağ tıplayıp **properties** menüsünü seçiniz.

![properties android](http://rekmob.s3.amazonaws.com/rekmobWiki/img/protperties.jpg)

2.4) Sol taraftaki menüden **Android** seçeneğini seçip, sağ alttan **Add** butonuna tıklayınız.

![properties android lib](http://rekmob.s3.amazonaws.com/rekmobWiki/img/android_play_service_lib.png)

2.5) Listeden **Google Play Services** projesini seçiniz.

![android play_service](http://rekmob.s3.amazonaws.com/rekmobWiki/img/play_service_lib_add.jpg)

![android play_service_add](http://rekmob.s3.amazonaws.com/rekmobWiki/img/play_service_final.png)

### 3) **AndroidManifest.xml** dosyasında aşağıdaki izinler olmalı:
```
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```
### 4) **AndroidManifest.xml** dosyasına aşağıdaki activity’ler eklenmeli:

```
<activity android:name="com.rekmob.ads.RekmobActivity" android:configChanges="keyboardHidden|orientation" />
<activity android:name="com.rekmob.ads.RekmobMraidActivity" android:configChanges="keyboardHidden|orientation" />
<activity android:name="com.rekmob.ads.RekmobBrowser" android:configChanges="keyboardHidden|orientation" />

<!-- Google Play Service --> 
<meta-data android:name="com.google.android.gms.version" android:value="@integer/google_play_services_version" /> 
<activity android:name="com.google.android.gms.ads.AdActivity" android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize"/>
```

> <i class="icon-bullseye"></i> Manifest dosyanıza eklediğiniz activity class’larını lütfen kontrol ediniz.

![rekmob android manifest](http://rekmob.s3.amazonaws.com/rekmobWiki/img/manifestr.png)

### 5) Layout/main.xml dosyanıza aşağıdaki View kodunu koyunuz.

```
<com.rekmob.ads.RekmobView 
  android:id="@+id/rekmobAdView"
  android:layout_width="wrap_content"
  android:layout_height="wrap_content"
  android:layout_gravity="center" 
/>

```

![rekmob android layout](http://rekmob.s3.amazonaws.com/rekmobWiki/img/rekmobView.png)

### 6)	Activity içerisinde:
	

> Genel konfigurasyon aşağıdaki gibidir. onDestroy methodunda reklamı destroy etmeyi unutmayınız!

```
    public class MainActivity extends Activity{
    
    // rekmob.com’dan alacağınız reklam birimi anahtarı
    static final String REKMOB_AD_UNIT_ID = "reklam birimi anahtarı";
    
    RekmobView rekmobView;
    
    @Override
    protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    	setContentView(R.layout.main);
    
    	**** Your codes*****
    	// Rekmob entegrasyonu
    rekmobView = (RekmobView) findViewById(R.id.rekmobAdView);
    	rekmobView.setAdUnitId(REKMOB_AD_UNIT_ID);
    	rekmobView.loadAd();
    
    	**** Your code ******
    }
    
    /* Don’t forget to override destroy method */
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