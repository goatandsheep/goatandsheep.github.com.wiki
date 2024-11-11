The best hosting really depends on what you want.

## Media Server + VPN + Plex

> More instructions for myself on setting it up

1. Hosting: [Chicago VPS](https://www.chicagovps.net/services/cloud-vps) or [Vultr](https://www.vultr.com/?ref=8209786)
2. Use Ubuntu
3. [set up lubuntu-desktop as GUI](https://www.vultr.com/docs/installing-gui-environment-lubuntu-desktop-on-ubuntu-17-04-server)
4. [OpenVPN](https://computingforgeeks.com/easy-way-to-install-and-configure-openvpn-server-on-ubuntu-18-04-ubuntu-16-04/): only one device, not most secure but easy to access
4. [Plex](https://support.plex.tv/articles/200288586-installation/)

## Ngrok

refer to a directory using the browser format URL

`ngrok http file:///C:/Users/user/Documents/Projects/test-folder`

## Nginx

Can be used as a host virtualizer locally:

* add `127.0.0.1        local.domain.name` to `/etc/hosts`
* start: `sudo nginx`
* reload: `sudo nginx -s reload`