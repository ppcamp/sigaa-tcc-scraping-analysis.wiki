# Setting up the environment:

#### Info about folders:
**@ppcamp:** Caso não tenha todas essas pastas (geralmente vazias), use o comando abaixo
> ```bash
> mkdir xml_files .temp_files logs
> ```

#### Info about needed _libs_:
* pyqt5       → Interface
* selenium    → Web browser automatization
* bs4         → Html
* html5lib    → Needed parser to bs4
* textract    → PDF (HistoryScraping — in the fact, only used to discover student grid and currently period)
```bash
 sudo apt install swig          # dependencia do textract (instalacao)
 sudo apt install libpulse-dev  # dependencia do textract (pulseaudio)
```

#### Install:
```sh
 sudo apt install swig libpulse-dev
 sudo pip install bs4 html5lib textract pyqt5
```

#### Uninstall:
```sh
sudo apt autoremove swig libpulse-dev
sudo pip uninstall bs4 html5lib textract
```
