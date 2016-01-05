To install Kea you should either download the latest source or binaries for your platform \(if binaries are provided\).  

## Building from source
Go [here](https://github.com/Jonathan50/kea-browser/releases) and download the latest source tarball.  
You should get the `kea-x.y.z.tar.gz` file instead of GitHub's generated archive \(unless you want to run Autotools manually\).  
### \*nix/GTK+
You need to have WebKitGTK and GTK+ 3 installed.  
On Debian or Ubuntu to install these dependencies you will run:
```sh
sudo apt-get install build-essential libgtk-3-dev libwebkit2gtk-4.0-dev
```

Once you have these, then to build and install, run:
```sh
./configure
make && sudo make install
```
### OS X
Run the automated shell script with this command
```sh
curl https://raw.githubusercontent.com/Jonathan50/kea-browser/master/macosxinstaller.sh | sh
```
### Windows
TBA  
Windows currently not supported. Use GTK+ in the mean time.

## Binaries
If binaries are provided for your platform you may prefer to download these.  
Extract the folder wherever and simply open Kea.

## Running
If you use a freedesktop.org complying desktop such as GNOME or Unity, you should see in the application launcher Kea.  
Click on this icon to launch Kea.