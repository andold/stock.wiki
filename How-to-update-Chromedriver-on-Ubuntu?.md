### in linux
```
sudo apt remove chromium-driver
sudo apt install chromium-driver
```

### in windows
- https://googlechromelabs.github.io/chrome-for-testing/

### https://stackoverflow.com/questions/48649230/how-to-update-chromedriver-on-ubuntu
```
$ wget https://chromedriver.storage.googleapis.com/2.35/chromedriver_linux64.zip
$ unzip chromedriver_linux64.zip
$ sudo mv chromedriver /usr/bin/chromedriver
$ sudo chown root:root /usr/bin/chromedriver
$ sudo chmod +x /usr/bin/chromedriver
```