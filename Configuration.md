This document will assist you in configuring Catch and your BitTorrent client, so that your favorite TV Shows will download automatically. It's really easy!

You do not need to do everything described here, just look for help if you don't know how to do something.

# System requirements
To run Catch you need a Mac running OS X 10.8 (Mountain Lion) or better, and a ShowRSS account. Read the next section to get started.

# Setting up Catch
First, you're going to need a ShowRSS account. Don't have it? No problem, go to http://showrss.info/ and get one, it's quick, easy, and free. Use your account to select the shows you want to watch. When you're done, follow this steps:

* Log in to your ShowRSS account and go to the [Feeds Page](http://showrss.info/?cs=feeds), then select Generate. A page will open with some URLs (web addresses) that start with "http://showrss.info/rss.php". Check "Enable namespaces", and copy the resulting link. Magnet links are highly recommended.
* Open Catch, and it will present you the Preferences window (or click the icon and select "Preferences...").
* Paste the URL you copied earlier in the text box where it says Feed URL.
* Click OK.

You only have to go through this procedure once. Now Catch will begin to automatically download new torrent files. Pat yourself in the back :)

# Configuring your BitTorrent client
## Transmission
* Open Transmission and bring up your Preferences (open the Transmission menu and select "Preferences...", or just type Command+,)
* Select Transfers, then the Adding tab
* Check "Start transfers when added"
* Uncheck "Display a window when opening a torrent file". Or, leave it checked and also check "Only when adding manually" if you normally want to see the window.
* Make sure you have a default download directory set (do not use "Same as torrent file"), otherwise Transmission will always prompt for a download location when a magnet link is opened.

Transmission will now automatically download all your TV Shows as soon as Catch gets them!

## µTorrent
* Open µTorrent and bring up your Preferences (open the µTorrent menu and select "Preferences...", or just type Command+,)
* Select the Downloads tab
* Check "Start transfer after opening each torrent file"

µTorrent will now automatically download all your TV Shows as soon as Catch gets them!