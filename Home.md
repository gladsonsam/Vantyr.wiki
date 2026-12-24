# Vantyr

Vantyr runs on your own server. It shows what the computers in your home are doing, lets you control them from a browser, and can block ads and websites for the whole home.

![A device in the dashboard, with its live screen](images/device.png)

> [!WARNING]
> Vantyr is experimental and has had no professional security review. It can watch screens and record typed text. Only use it on devices you own or manage, and tell the people who use them. Read [Security](Security) first.

## Start here

1. [Install the server](Deployment) with Docker.
2. [Put it behind HTTPS](Deployment#https-with-a-reverse-proxy). Devices can't connect without it.
3. [Add your devices](Usage#add-a-device).
4. For blocking and the lookup log, [point your home at Vantyr's DNS](DNS#point-your-home-at-it).

To look around first, [run the demo](Development#run-it). It uses made-up data and needs no server.

## Find a page

| I want to | Page |
| --- | --- |
| See everything Vantyr can do | [Features](Features) |
| Install, update or back up the server | [Deployment](Deployment) |
| Look up a server setting | [Configuration](Configuration) |
| Add devices and people, or control a computer | [Usage](Usage) |
| Block ads and websites, or name my own servers | [DNS](DNS) |
| Connect my router, or protect phones | [Network](Network) |
| Block apps or the internet, or get alerts | [Rules](Rules) |
| Look back at what was on a screen | [Recall](Recall) |
| Get alerts by browser, email or chat | [Notifications](Notifications) |
| Use Vantyr with Home Assistant | [Home Assistant](Home-Assistant) |
| Sign in with Authentik or another provider | [Single sign-on](OIDC) |
| Know how it is protected, and its limits | [Security](Security) |
| Build or change Vantyr | [Development](Development) |

## How it fits together

- **The server** runs in Docker. It has the dashboard and keeps everything in a PostgreSQL database.
- **The agent** is a small program on each Windows or Linux computer. It connects out to the server, so you don't open ports on the computer.
- **The DNS server** is optional. It works for every device at home, including phones and TVs, with nothing to install on them.

Found a mistake or a bug? [Open an issue](https://github.com/gladsonsam/Vantyr/issues). For a security problem, [report it privately](Security#report-a-problem).
