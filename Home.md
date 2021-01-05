Welcome to the archival-web-spider wiki!

Setting up chrome and chromedriver in debian & ubuntu:
```sh
sudo apt-get update
sudo apt-get install -y curl unzip xvfb libxi6 libgconf-2-4
sudo curl -sS -o - https://dl-ssl.google.com/linux/linux_signing_key.pub | apt-key add -
sudo echo "deb [arch=amd64]  http://dl.google.com/linux/chrome/deb/ stable main" >> /etc/apt/sources.list.d/google-chrome.list
sudo apt-get -y update
sudo apt-get -y install google-chrome-stable
wget https://chromedriver.storage.googleapis.com/2.41/chromedriver_linux64.zip
unzip chromedriver_linux64.zip
sudo mv chromedriver /usr/bin/chromedriver
sudo chown root:root /usr/bin/chromedriver
sudo chmod +x /usr/bin/chromedriver
sudo sed -i 's/"$@"/--no-sandbox "$@"/g' /opt/google/chrome/google-chrome
```

Docker working environment:
```dockerfile
# set base image (host OS)
FROM python:3.8

# update libs
RUN apt-get update
RUN apt-get install vim

# add shared folder for mount folder entry point
RUN mkdir /mnt/shared

# set the working directory in the container
WORKDIR /mnt/shared
```

Docker running command:
```sh
docker build -t python-dev .
docker run -ti --entrypoint bash -v C:\PATH\TO\CLONED\REPO:/mnt/shared python-dev
```

If you don't want a shared folder, you can ommit the "-v" (volume) option.

After you have your environment, run the commands:
```sh
pip install . # or pip install -r requirements.txt
python3 scripts/example_script.py # for an example
```