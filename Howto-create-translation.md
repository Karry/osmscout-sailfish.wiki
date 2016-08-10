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

Translate all phrases to your language, save it and commit & push final file to your GitHub fork. As a final step, create merge request on GitHub.
