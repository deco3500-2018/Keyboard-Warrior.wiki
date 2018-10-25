# App - Design Process 
<h2>xUtils3 Usage</h2>
<p><b>Main function:</b> Database Manipulation, Request data from Network, Initialization Control</p>
<p>1. Download the .zip file and Extract Files</p>
<p>2. Run xUtils3</p>
<p>3. Associated with xUtils3 library</p>
<p>4. Initialize xUtils3 in Application</p>
<h2>Configuration before use</h2>

### Required permissions

```javascript
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
```
## Use xUtils3 request data

```javascript
 private void getDataFromNet() {
        RequestParams params = new RequestParams(Constants.NEWSCENTER_PAGER_URL);
        x.http().get(params, new Callback.CommonCallback<String>() {
            @Override
            public void onSuccess(String result) {
                LogUtil.e("Successful request from Network using xUtils3=="+result);
                CacheUtils.putString(context,Constants.NEWSCENTER_PAGER_URL,result);
                processData(result);
            }

            @Override
            public void onError(Throwable ex, boolean isOnCallback) {
                LogUtil.e("Failed to request from Network using xUtils3=="+ex.getMessage());
            }

            @Override
            public void onCancelled(CancelledException cex) {
                LogUtil.e("Used xUtils3-onCancelled=="+cex.getMessage());
            }

            @Override
            public void onFinished() {
                LogUtil.e("Used xUtils3-onFinished==");
            }
        });
    }

```

## API & Gson parsed JSON
BBC News API
```javascript
package com.kw.kw.utils;

public class Constants {
    public static final String BASE_URL = "https://newsapi.org/v2/everything?";
    public static final String NEWSCENTER_sources = "sources=bbc-news&";
    public static final String NEWSCENTER_PAGER_URL = BASE_URL + NEWSCENTER_sources + "apiKey=560a5574dadd40539a0df9133e99f551";
}
```

### [Using Android studio tools Gson to parsed JSON ](https://github.com/deco3500-2018/Keyboard-Warrior/blob/master/KW/app/src/main/java/com/kw/kw/domain/NewsCenter.java)
### [Manual Parsed](https://github.com/deco3500-2018/Keyboard-Warrior/blob/master/KW/app/src/main/java/com/kw/kw/domain/NewsCenter2.java)

## Use a third-party framework to parse json data 
```javascript

   private NewsCenter parsedJson(String json) {
        return new Gson().fromJson(json, NewsCenter.class);
    }
```

## Method have not yet implmented
### ListView() - [ListView() Method android](https://developer.android.com/reference/android/widget/ListView) 



Improvement of UI:
As the ListView() method not yet implemented, the UI cannot be done

## Screenshot of the App
![app icon](https://github.com/deco3500-2018/Keyboard-Warrior/blob/master/app%20screenshot_3.jpg)
![app start page](https://github.com/deco3500-2018/Keyboard-Warrior/blob/master/app%20screenshot_2.jpg)
### For the guding page, as the application have not yet implemented ListView() method and some UI so there is no guiding image for the guiding page
![guiding page](https://github.com/deco3500-2018/Keyboard-Warrior/blob/master/screenshot_3.png)
![fake news page](https://github.com/deco3500-2018/Keyboard-Warrior/blob/master/app%20screenshot.png)
![homepage](https://github.com/deco3500-2018/Keyboard-Warrior/blob/master/app%20screenshot.jpg)