**Please Note:** This guide assumes at least a basic knowledge in running Arma 3 dedicated servers. Please refer to the Arma 3 documentation at https://community.bistudio.com/wiki/Arma_3_Dedicated_Server for more information.

# Installation
With your dedicated server already setup (with APEX) and running a vanilla installation, you simply need to copy the following folders from your Arma 3 root folder (or "!Workshop" folder within that root):

* @CBA_A3
* @ace
* @Overthrow

Copy these folders as is to your server's root folder.

# Server keys
Copy the key signatures to your server's "Keys" folder as you would for any other mod. Each of those 3 folders contains a "keys" folder, copy all of the ".bisign" files from them to your server's own "/Keys" folder so it looks something like this:

![](http://i.imgur.com/zIIZINd.png)

(Note that your version numbers may be different.. just ensure that you are always using the latest versions)

# Updating

You need to ensure your server is always up to date with the latest versions or players that have already updated via steam will be kicked off. Make sure to repeat the "server keys" step above, and clear out older .bisign files as you do.