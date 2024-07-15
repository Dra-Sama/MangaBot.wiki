<p align="center">
    <a href="https://github.com/Dra-Sama/mangabot">
        <kbd>
            <img width="250" src="https://te.legra.ph/file/d55e3cdf8a5d3eb8318e7.jpg" alt="Manga Bot">
        </kbd>
    </a>
</p>

<p align="center">
<div align=center>


 ## ***Manga Bot***

<div align=center>

ℹ️ A Powerful Pyrogram Based Telegram Manga Downloader.|
---|

## Get Your Env Variables
<p align="center"><a href="https://github.com/Dra-Sama/mangabot/wiki/Env-Variables"> <img src="https://te.legra.ph/file/b5dbc9914fc86e3bbb94c.jpg"/></a></p>


## Heroku
[![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy)


#### Railway
[![Deploy on Railway](https://railway.app/button.svg)](https://railway.app/new/template/7QKD7y?referralCode=tbaa_c)


#### VPS

### 1. Installing requirements

- Clone this repo:

```
git clone https://github.com/Dra-Sama/mangabot mangabot/ && cd mangabot
```

- For Debian based distros

```
sudo apt install python3 python3-pip
```

Install Docker by following the [Official docker docs](https://docs.docker.com/engine/install/#server).
Or you can use the convenience script: `curl -fsSL https://get.docker.com |  bash`


- For Arch and it's derivatives:

```
sudo pacman -S docker python
```

- Install dependencies for running setup scripts:

```
pip3 install -r requirements.txt
```

------
#### Build And Run The Docker Image Using Official Docker Commands

- Start Docker daemon (SKIP if already running, mostly you don't need to do this):

```
sudo dockerd
```

- Build Docker image:

```
sudo docker build . -t mangabot
```

- Run the image:

```
sudo docker run -p 80:80 -p 8080:8080 mangabot
```

- To stop the running image:

```
sudo docker ps
```

```
sudo docker stop id
```

----

