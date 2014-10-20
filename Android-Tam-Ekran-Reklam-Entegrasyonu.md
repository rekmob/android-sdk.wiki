###1) Rekmob reklam kütüphanesini (rekmob-sdk-vx.jar) “/libs” klasörü altına atınız.

> <i class="icon-bullseye"></i> Ayrıca android support kütüphanesini de eklemelisiniz:  Eclipse: projede sağ tıklayın > **Android Tools** > **Add Support Library**

### 2) Google play service projesini bağlayınız ve ayarlarını yapınız. 

> https://developers.google.com/mobile-ads-sdk/docs/?hl=TR

### 3) AndroidManifest.xml dosyasında aşağıdaki izinler olmalı:
```
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```
### 4) AndroidManifest.xml dosyasına aşağıdaki activity’ler eklenmeli:

```
<activity android:name="com.rekmob.ads.RekmobActivity" android:configChanges="keyboardHidden|orientation" />
<activity android:name="com.rekmob.ads.RekmobMraidActivity" android:configChanges="keyboardHidden|orientation" />
<activity android:name="com.rekmob.ads.RekmobBrowser" android:configChanges="keyboardHidden|orientation" />

<!-- Google Play Service --> 
<meta-data android:name="com.google.android.gms.version" android:value="@integer/google_play_services_version" /> 
<activity android:name="com.google.android.gms.ads.AdActivity" android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize"/>
```

> <i class="icon-bullseye"></i> Manifest dosyanıza eklediğiniz activity class’larını lütfen kontrol ediniz.

### 5) Rekmob Interstistial reklam oluşturulmalı ve gösterilmeli

```

public class ExampleActivity extends Activity implements RekmobInterstitialAdListener {
    RekmobInterstitial rekmobInterstitial;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.main);
        rekmobInterstitial = new RekmobInterstitial(this, AD_UNIT_ID_HERE); 
       rekmobInterstitial.setInterstitialAdListener(this);
       rekmobInterstitial.load();
    }

    @Override
    protected void onDestroy() {
        if(rekmobInterstitial!=null){
        	rekmobInterstitial.destroy();
        }
        super.onDestroy();
    }

    // InterstitialAdListener methods
    @Override
    public void onInterstitialLoaded(RekmobInterstitial interstitial) {
        if (rekmobInterstitial.isReady()) {
            rekmobInterstitial.show();
        } else {
            // Other code
        }
    }

    @Override
    public void onInterstitialFailed(RekmobInterstitial interstitial, String error){}

    @Override
    public void onInterstitialShown(RekmobInterstitial interstitial) {}

    @Override
    public void onInterstitialClicked(RekmobInterstitial interstitial) {}

    @Override
    public void onInterstitialDismissed(RekmobInterstitial interstitial) {}
}

```