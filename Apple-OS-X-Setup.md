## Database Setup

First, of course, you'll need a server of some kind. Pokelyzer should run on any operating system that runs PostgreSQL, but these instructions will be for OS X.

#### Requirements

Before you do anything, you need to make sure your system setting are correct or else you'll get errors later accepting the names of Pokemon with symbols in their name (damn you Nidoran♂). Run these three lines in your terminal to avoid this:

    export LANGUAGE="en_US.UTF-8"
    export LANG="en_US.UTF-8"
    export LC_ALL="en_US.UTF-8"

A nice text editor like [atom](https://atom.io) or [Textwrangler](http://www.barebones.com/products/textwrangler/) will make your life easier in the following steps, so install one of those if you haven't already.

You are going to need [Homebrew](http://brew.sh) to install some packages. If you don't have it yet run the follow command on a terminal prompt:

```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)
```

Next, download and install [Postgres.app](http://postgresapp.com/) and [pgAdmin 3](https://www.pgadmin.org/download/macosx.php).

After installing the Postgres app. Run this command in your terminal (if you don't know where to find that, go to Applications > Utilities > Terminal):

```
export PATH=$PATH:/Applications/Postgres.app/Contents/Versions/latest/bin
```

And lastly type this in a terminal window to install PostGIS and git:

```
brew install postgis
brew install git
```

#Getting the database ready

By default, PostgreSQL does not allow remote connections. But if we want to use something like QGIS or Tableau, we'll need to allow them. Open `pg_hba.conf` and scroll to the very bottom of the file (if this is in the future and a newer version has been released, replace the 9.5):

```
open ~/Library/Application\ Support/Postgres/var-9.5/pg_hba.conf
```

Add the following line with [your IP address](https://whatismyipaddress.com/?u=TRUE), and save:

```
host     all       all      [YOUR IP ADDRESS]/32         md5
```

The `/32` after the IP address means only your specific IP address will be allowed to connect to the database. If your IP address changes frequently and you know the approximate range of addresses, you can use [this tool](http://www.ipaddressguide.com/cidr#range) to generate the proper address to use.

Next, change the database configuration so that it listens on all its connections. Edit the `postgresql.conf` file:

```
open ~/Library/Application\ Support/Postgres/var-9.5/postgresql.conf
```

And scroll down, uncommenting the line with `listen_address` on it, changing it to:

```
listen_addresses = '*'
```

Now close and server app and reopen it to make the changes active.

Now we have to create a role we can use to log in and set everything up. In the terminal change to the psql prompt by simply typing `psql`. Your terminal window will be no longer showing "$", it will show "=#" instead.

And then create a role with all the permissions you need, using a secure password:

```
CREATE ROLE pokemon_go_role WITH CREATEDB SUPERUSER LOGIN ENCRYPTED PASSWORD '[YOUR PASSWORD]';
\q
```

Let's now connect to the database and start setting things up. Open [pgAdmin](https://www.pgadmin.org/), and create a new connection as follows:

<div align="center"><img src="http://i.imgur.com/ju1OwzW.png" width="450"></div>

Now try connecting to the database. If your connection times out, read the above instructions closely again as it is likely a security configuration issue.

Once you've successfully connected, right-click Databases and click `New Database...`. Name the database `pokemon_go` and make yourself the owner. Go to the definition tab and for "Encoding" select UTF8.

<div align="center"><img src="http://i.imgur.com/o4vhe5e.png" width="450"></div>

Once it's created, right click the database and click `Restore...`. Here's where we actually import all of the tables and configuration I've pre-created for you.

Download the [pokemon\_go\_db\_backup.tar file](https://github.com/Brideau/pokelyzer/raw/master/pokemon_go_db_backup.tar) from the [Pokelyzer Github repo](https://github.com/Brideau/pokelyzer). From the Restore dialog, look up the file you just downloaded. If you're on a mac, you might have an issue selecting the file - just change this drop-down to `All Files`:

<div align="center"><img src="http://i.imgur.com/53GLa3I.png" width="300"></div>

Now just click restore, and everything should go smoothly! Check that everything went well by going to _pokemon\_go > Schemas > public > Tables_ in the tree menu. You should see 5 tables like below:

<div align="center"><img src="http://i.imgur.com/0HvWBiu.png" width="300"></div>

## ~~The Data Source~~

~~To do any analysis, we'll need data. When I made this, I already had a PokemonGo-Map server running for my city and it was working quite well, so I chose that. If you have some programming chops and would like to use some other way to access their Pokemon Go API to get the data you need, feel free to do that as well - just have a look at the `app.js` file for the data that's expected until I get this better documented.~~

Then clone the PokemonGo-Map repository from Github. We'll be using the _develop_ branch because it includes some of the new features we need.

`git clone -b develop https://github.com/PokemonGoMap/PokemonGo-Map.git`

Change directories to the Pokemon-Go repository you just downloaded and follow their instructions for getting things working before continuing: [https://github.com/PokemonGoMap/PokemonGo-Map/wiki](https://github.com/PokemonGoMap/PokemonGo-Map/wiki)

If you have some trouble with this, don't worry, it didn't go very smoothly for me on one of my machines either. Work through any issues until you successfully get it working and displaying a map for your area, and then shut it down.

Once that's ready, open a new terminal screen and go to the directory where you first pulled the PokemonGo-Map code (for example, if PokemonGo-Map is installed in `/Users/Username/Documents/PokemonGo-Map`, go to `/Users/Username/Documents`).

 - [Install Node.js v4.X](https://nodejs.org/en/) using the installer on the home page or through [the command line](https://nodejs.org/en/download/package-manager/)
 - Make sure npm is up-to-date by running `sudo npm install npm -g`
 - Pull the repo and install the dependencies:
```bash
git clone https://github.com/Brideau/pokelyzer
cd ./pokelyzer
npm install
```
- Run using:

 ```sql
 DB_NAME='pokemon_go' DB_USER='pokemon_go_role' DB_PASS='[YOUR PASS]' DB_PORT=5432 WS_PORT=9876 ERA=2  node app.js
 ```

Now run your PokemonGo-Map with the additional -wh parameter shown below:

```
 python runserver.py -a ptc -u [Your Username] -p [Your Password] -l "[Your Location]" -st 25 -H 0.0.0.0 -k [Your Google API key] -wh http://localhost:9876
```

![Imgur](http://i.imgur.com/eY6UBPi.png)

To help with geovisualization, I've added some columns that store the points with some random "jitter" added to them. This is because the Pokemon all spawn in the exact same spots every time, and if you try to visualize that, all the points overlap. When you're visualizing this data, feel free to use either the original, accurate points, or the jittered ones - whichever works best for your needs.

If you go back into pgAdmin, right click the `spotted_pokemon` table and view the top 100 rows of data, you should see it being populated!

### Language Extensions

Pokelyzer also includes language patches for translating Pokemon names into various languages. Following setup, execute the SQL patch of your choice from the language_patches folder.

**A big thank you to [/u/fernando_azambuja](https://www.reddit.com/user/fernando_azambuja) for putting this tutorial together.**