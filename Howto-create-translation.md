First, you need some tools for work. Example for Ubuntu 16.04:
```
sudo apt-get install \
  qttools5-dev-tools
```

Then, generate `*.ts` file for your language in osmscout-harbour repository. Example for Czech:

```
/usr/lib/x86_64-linux-gnu/qt5/bin/lupdate osmscout-sailfish.pro -ts translations/cs.ts
```

Open generated file in Qt Linguist  
```
/usr/lib/x86_64-linux-gnu/qt5/bin/linguist translations/cs.ts
```

Translate all phrases to your language, 
add your translation file to `LANG_FILES` list in [`CMakeLists.txt`](https://github.com/Karry/osmscout-sailfish/blob/master/CMakeLists.txt#L205)
and commit & push final file to your GitHub fork. 
As a final step create merge request on GitHub.

## Localise country list in map downloader

Localised country list is provided by download server (application is sending current locale as part of list request). When you want to provide localised list of countries, create merge request with updates for `l10n` table : https://github.com/Karry/osmscout-scripts/blob/master/web/database.sql

