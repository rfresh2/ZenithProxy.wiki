# Updated Documentation: https://wiki.2b2t.vc/DigitalOcean-Setup-Guide/

[Create an account here ](https://m.do.co/c/f3afffef9a46)[for free $200 credit](https://m.do.co/c/3a3a226e4936)

## Create a Droplet (VPS)
![Create Droplet](https://github.com/rfresh2/ZenithProxy/assets/89827146/06c9b747-80a4-42e1-b3a5-e5eaa9cbf4c9)

## Select OS and Specs
Select New York (any datacenter) for lowest ping to 2b2t and best connection reliability
![firefox_ilTn3fQltF](https://github.com/user-attachments/assets/d3014e49-9b72-46f6-aebc-c1a11489aa8a)

![OS and Plan Settings](https://github.com/rfresh2/ZenithProxy/assets/89827146/af2a8165-e75d-4a7a-91b3-807f137977da)

## Setup Authentication

Set a password, or an SSH key if you are familiar with them

![Authentication](https://github.com/user-attachments/assets/bbf79b46-97c1-4a03-b538-11608ec5d74a)

## Click Advanced Options
![Click Advanced Options](https://github.com/rfresh2/ZenithProxy/assets/89827146/c15f29d4-73b5-46aa-aea7-b7328a3a0656)

## Click Add Initialization Scripts
![Click Add Initialization Scripts](https://github.com/rfresh2/ZenithProxy/assets/89827146/2edc3af4-59c5-48fa-a6b2-7111e799b4ca)

## Copy Paste the Setup script

Script link: https://github.com/rfresh2/ZenithProxy/blob/1.21.0/scripts/cloud-init.yaml

![Copy Paste the Setup script](https://github.com/rfresh2/ZenithProxy/assets/89827146/9e557921-8061-49e6-9d0b-7ec64d2ecc4d)

The setup script will automatically download the ZenithProxy launcher to `~/ZenithProxy`, and install recommended tools like `tmux`.

## Create Droplet
![Create droplet](https://github.com/rfresh2/ZenithProxy/assets/89827146/3daeb5c4-d3de-4a50-b9d3-c1728c8324d8)

Wait about 5-10 mins for the droplet to fully setup before proceeding.

## SSH to the droplet

Find and copy the droplet's IP address on the DigitalOcean homepage

![Droplet IP](https://github.com/rfresh2/ZenithProxy/assets/89827146/f43c5a9d-f17d-418e-a9bb-d4fa3bb7a1aa)


I recommend using [Windows Terminal](https://apps.microsoft.com/detail/9N0DX20HK701?hl=en-us&gl=US)

Open the terminal and type:

`ssh root@<IP>`

![SSH example](https://github.com/rfresh2/ZenithProxy/assets/89827146/09133dd4-7e9b-4be1-b1ee-8dd4dcce9cc6)

After, it will prompt you for a password if one is set.

If so, type the password and press enter. The password input is hidden while you are typing.

## Setup and Launch ZenithProxy

Start a tmux session:

`tmux`

If you did this successfully you should see a big green bar appear at the bottom

![WindowsTerminal_gLRdnJHZsA](https://github.com/rfresh2/ZenithProxy/assets/89827146/b68a3721-28a9-438b-a1c9-e2002765db71)

Change directories to the ZenithProxy folder:

`cd ZenithProxy`

Run the launcher:

`./launch`

During setup, select the `linux` platform:


![WindowsTerminal_aKE1kzv9Yw](https://github.com/rfresh2/ZenithProxy/assets/89827146/3a8c93ca-567b-406a-9dc0-637b0bb432dd)

Complete the rest of the setup and you're done. 

See the main [README](https://github.com/rfresh2/ZenithProxy) and [commands documentation](https://github.com/rfresh2/ZenithProxy/wiki/Commands) for more info.

for tmux help click [here](https://tmuxcheatsheet.com/)
