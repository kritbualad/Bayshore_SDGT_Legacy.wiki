### How to Setup Bayshore Server on your Own Computer for Initial D The Arcade 2021

***

### Requirements

Download

[All in One Runtimes](https://www.computerbase.de/downloads/systemtools/all-in-one-runtimes/)

[Node.js 16.16.0](https://nodejs.org/en/blog/release/v16.16.0)
Some new versions do not support running server.

[PostgreSQL](https://www.postgresql.org/) 

***

### Step -1: Back up your Initial D The Arcade 2021 folder

Do this in case things go wrong.

***

### Step 0: Setting up development tools

Node.js

Download and install Node.js once installed. Open a command prompt and type the command `npm i -g yarn` to install the Yarn package manager.

***

### Step 1: Download segatools + Packages
[SEGAguide SDGT](https://gitea.tendokyu.moe/Dniel97/SEGAguide/wiki/SDGT)

How to install follow to SEGAguide

***

### Step 2: Setting Bayshore itself

**Original : [https://github.com/shiroikitsu8/Bayshore_sdgt_legacy](https://github.com/shiroikitsu8/Bayshore_sdgt_legacy)**

or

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

newCardsBanned : `1` to `0`

Open `CMD` on folder **Bayshore**
Then, run `yarn install` to install the necessary dependencies.

***

### Step 3: PostgreSQL

Install **PostgreSQL** Press **Next** Will force you to enter a **password**. and press **Install** until complete.

Open **pgAdmin 4** Enter the password you installed. press **OK**

Open the Bayshore folder.
then copy `.env.example` to `.env` open with Notepad

Open **pgAdmin 4** go to **Servers** > Right Click **PostgreSQL** > **Properties** > **Connection**

Example:

Open **.env** with notepad.

POSTGRES_URL=postgres://**username**:**password**@**ip**:5432/**database_name**

username to `postgres`

password to **Enter the password you installed**

ip to `localhost`

database_name to `Your Database Name`

Then **Save**

***

### Step 4: Open Server Bayshore

Open `CMD` on folder **Bayshore**

Then run

`yarn prisma generate`

and

`yarn prisma migrate deploy`

Finally, then type `yarn dev` where you open `CMD` in the **Bayshore** folder.

***

### Step 5: Connecting to Bayshore SDGT
Open **segatools.ini** under [dns] set the default= to your IPV4, then save and close. (your IP4V will normally be 192.168.X.X)

default=192.168.X.X

Follow the **serverIp Bayshore**

***

### Step 6: Launch Game Bayshore Servers

**Bayshore**

Go to the **Bayshore** folder, then open `CMD` and type the command
`yarn dev`. (If you don't open CMD, you can also press **start.bat** in **Bayshore** folder.)

**Launch Game**

Launch **start.bat** in **App\DAC\AMDaemon** (without admin rights)

**Note:** First time launch will take a while to load, you will be on **Initializing…** screen for a while, but if it seems to be going on for more than 5 min, try closing the game and relaunch it, if it still taking more than 5 min **ALT+TAB** to **inject.exe**, scroll to the top and see if there are any errors.

Have fun 😁 (press **F3** to add coins)

When on the screen to use aime card, just hold **Enter** (on keyboard) for a few seconds.

### Enjoy!!!

