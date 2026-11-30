home ~ [stack](docs/stack.md) ~ [workstations](docs/workstations/README.md) ~ [setup](docs/setup/README.md)

# Panopset Source

## Installation

Install Panopset desktop software, by running the [installer](https://panopset.com/downloads.html) for your platform.

## Developers

You may alternatively build the installer, by using the installer created in the target directory, 
after running the build scripts described below.

You may also run Panopset applications directly from an IDE, by calling their launcher classes directly. 
Dash, for example, is:

    com.panopset.desk.utilities.Dash
	
Include this VM argument to avoid warnings about JavaFX using native OS calls:

    --enable-native-access=javafx.graphics

Good place to start is with setting up your [workstation](docs/workstations/README.md).

Once everything is set up, then you can update and build:

## projects folder

| Name    | Description                         |
|---------|-------------------------------------|
| beam    | API.                                |
| shoring | Desktop applications.               |
| slab    | Raw web artifacts for panopset.com. |


## Scripts

| Linux/Mac   | Windows     | Purpose                                           |
|-------------|-------------|---------------------------------------------------|
| ./setup.sh  | setup.cmd   | One time workstation setup.                       |
| ./allgit.sh | allgit.cmd  | Update the git repo and run the all script.       |
| ./all.sh    | all.cmd     | Run the clean, build and jpk scripts.             |
| ./clean.sh  | clean.cmd   | Clean target directories.                         |
| ./update.sh | update.cmd  | Git update.                                       |
| ./build.sh  | build.cmd   | Build desktop and beam.                           |
| ./jpk.sh    | jpk.cmd     | Create an installer for this platform.            |
| ./generateVersion.sh| Debian Linux only. | Prepare next version, based on deploy.properties. | 
| ./runBeam.sh | Debian Linux only. | Run Beam locally on port 8080. |
| ./deployLocal.sh | Debian Linux only. | Deploy panopset.com to your local nginx web server. |

### Deploy and run locally

Local development is only tested on Linux Mint. It should work an all Debian Linux based system. You will need to
make adjustments for other platforms.


    ./all.sh
    ./runBeam.sh

In another terminal:

    ./deployLocal.sh

Finally, you'll need to add this to your local /etc/nginx/sites-available/default nginx config file:


    location /beam/ {
        proxy_pass http://localhost:8080/;
    }


Then navigate to http://localhost.

### CI

Panopset is a 100% open source company. Not just the end user software, the two websites, including APIs as well. 
You might have to rename a bunch of stuff, but you could even branch off the whole company if you like. (Panopset.com 
itself, along with fas21.com, is for sale for ten million dollars plus a reasonable amount of stock in the purchasing 
company.)

Once server deployment is complete, prepare the next version.

* Update deploy.properties PV (Panopset Version) to the next release number.
* Run:


Debian Linux only:


    ./generateVersion.sh

* Make your code changes. Then, when you are ready to deploy:


Linux/Mac:


    ./all.sh .
    cd ../fas21
    ./all.sh
    cd ../panopset
    ./dash.sh


Windows:

    all.cmd .
    cd ..\fas21
    all.cmd .
    cd ..\panopset
    dash.cmd


## Requirements:

* [Java 25](https://adoptium.net/temurin/releases).
* [Maven](https://maven.apache.org/).

## Links

* [Intellij](https://www.jetbrains.com/idea/) IDE.
* [bruno](https://www.usebruno.com/downloads) API Client.
* [brew](https://brew.sh) Homebrew package manager for Linux and Macintosh.
* [start.spring.io](https://start.spring.io) Springboot.

## Panopset Blackjack

If you are looking for the Panopset Blackjack application, 
it has been moved to [fas21.com](https://fas21.com).
