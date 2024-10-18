### How to Setup Bayshore Server on your Own Computer for Initial D The Arcade 2021

### Requirements

Download

[All in One Runtimes](https://www.computerbase.de/downloads/systemtools/all-in-one-runtimes/)

[Node.js 16.16.0](https://nodejs.org/en/blog/release/v16.16.0)
Some new versions do not support running server.

[PostgreSQL](https://www.postgresql.org/) 

### Step -1: Back up your Initial D The Arcade 2021 folder

Do this in case things go wrong.

### Step 0: Setting up development tools

Node.js

Download and install Node.js once installed. Open a command prompt and type the command `npm i -g yarn` to install the Yarn package manager.

### Step 1: Download segatools + Packages
[SEGAguide SDGT](https://gitea.tendokyu.moe/Dniel97/SEGAguide/wiki/SDGT)

How to install follow to SEGAguide

### Step 2: Setting Bayshore itself
Download [Bayshore SDGT Legacy](https://github.com/kritbualad/Bayshore_SDGT_Legacy)

_You can also use kritbualad Fork._

Press the green **Code** button, then press **Download ZIP**.

Clone Bayshore repository into a directory of your choice.
Afterwards, copy `config.example.json` to `config.json`, and open it in your favorite text editor.
Change its contents to match your environment.

shopName : **Your server name**

timeReleaseId : **Your server name**

country : **Enter the desired country** Example `IDN` , `THA` , `SGP` , `KHM` , `AUS` , `KOR` , `USA`

placeId : **Optional**

regionId : **Optional**

serverIp : IPv4 Address check `CMD` > `ipconfig` Example **192.168.X.X**

Open `CMD` on folder **Bayshore**
Then, run `yarn install` to install the necessary dependencies.
