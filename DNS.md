# DNS

Vantyr has a DNS server for your home. It blocks ads and other websites, keeps a log of lookups, and gives your own servers easy names.

The DNS server comes with the home setup. The devices-only setup doesn't include it. See [Deployment](Deployment).

Only administrators of the home can change these pages. People who can see activity get the log and nothing else. See [Access](Network#access).

## Point your home at it

Open **DNS**. The first time, choose **Set up my home**. Then send your devices to the DNS server:

- **UniFi router:** Vantyr can change the DNS setting for you. See [Send a network's DNS to Vantyr](Network#send-a-networks-dns-to-vantyr).
- **Any other router:** open the router's DHCP settings. Set the DNS server to the address you gave `DNS_LISTEN_ADDRESS`, for example `192.168.1.10`. Remove any second DNS server, or some lookups will skip Vantyr.

Devices pick up the change when they reconnect to the network.

If you see **Finish DNS setup** or **Reconnect DNS** under **Network**, press it.

If the Vantyr app stops, the DNS server keeps running with its last saved settings.

## Log

**DNS > Log** shows each lookup: time, website, device, result and reason.

- Search for a website, or filter by result, device and **Time range**.
- Click a website for details, such as the block list that matched.
- **Pause** stops the list from moving. **Load older** goes further back.
- Repeats of the same lookup share one line, such as `3×`.

Each line has a button for the next step: **Block**, **Allow**, **Unblock** or **Undo**. It applies to that name and its subdomains, on every device.

A device's own log is on its **DNS** page.

### What the log can't tell you

- It shows the name of the website, not the page, a search or a message.
- It shows the device, not the person using it.
- It doesn't show how long someone stayed. Apps look up names in the background too.
- A device remembers answers for a while, so a visit may not make a new lookup.
- Lookups sent to another DNS server don't appear.
- A device shows only as an address if neither your router connection nor an agent can identify it.

### How long lookups are kept

By default, the server keeps 7 days or 1,000,000 lookups per home, whichever comes first. A million lookups take about 500 MB.

To keep less, go to **DNS > Settings > DNS log** and set **Keep lookups for** and **Keep at most**. A lower limit deletes older lookups right away.

To keep more, raise `VANTYR_DNS_EVENT_DAYS` (up to 30) or `VANTYR_DNS_EVENT_MAX` (up to 2,000,000) on the server. See [Configuration](Configuration).

## Redirects

A redirect sends a name to an address you choose. Use one to reach a server at home by name.

For example, to open a NAS at `192.168.1.20` as `nas.home`:

1. Go to **DNS > Redirects** and choose **Add redirect**.
2. In **Name**, enter `nas.home`.
3. In **Goes to**, enter `192.168.1.20`.
4. Choose **Add redirect**.

**Goes to** takes an IPv4 address, an IPv6 address or another name. Vantyr works out the record type.

- A redirect covers only that exact name. For subdomains too, use a [custom rule](#custom-rules) with `$dnsrewrite`.
- A name can go to several addresses, or to one other name.
- A redirect can't set a port. If the NAS uses port 5000, open `http://nas.home:5000`.
- A blocked name stays blocked, even with a redirect.
- You can add up to 128.

## Blocking

![The blocking page](images/dns-blocking.png)

Changes on **DNS > Blocking** apply to the whole home. The page tells you if the DNS server couldn't apply them.

### Ready-made lists

Under **What to block**, turn on **Ads & tracking**, **Adult content** or **Gambling**. **Turn on all** does all three. The lists come from HaGeZi and update every day.

Ads that come from the same address as the page can't be blocked this way. YouTube is one example.

### Apps and services

**Apps and services** blocks the main websites of popular services, such as YouTube, TikTok, Discord and Roblox. The service's app may still work.

To block something else, choose **Add service** and list its websites.

To block programs on a computer, use [Rules](Rules).

### Blocked websites

Enter a domain under **Blocked websites** and choose **Block**. Its subdomains are blocked too. You can block up to 512.

### Your lists

1. Under **Your lists**, choose **Add list**.
2. Enter a **Name** and the list's `https` **URL**.
3. Choose the **Format**: **Hosts file or domains**, or **Adblock**.

Lists update once a day. To change that, open the list's menu and choose **Edit**. **Update now** fetches it straight away.

You can have 32 lists. Together they can hold 32 MiB and 1,000,000 rules.

#### If a list fails

| Message | What to do |
| --- | --- |
| Couldn't download | Check the URL, and check that the server can reach the internet. |
| Couldn't be read | Check the format. If the list is made for browser ad blockers, use its DNS version. |
| This list is too big | Choose a smaller version. |
| Tried too often | Wait. Vantyr tries again later. |
| The website no longer offers this list | Remove it and add another. |

Vantyr keeps using the last good copy for up to 3 days. The page says so when it does.

### Custom rules

Write one rule per line, then save. You can have 256 lines.

| Rule | What it does |
| --- | --- |
| `\|\|ads.example.com^` | Blocks the name and its subdomains |
| `@@\|\|shop.example.com^` | Allows a name that a list blocks |
| `\|\|example.com^$important` | Blocks it even if another rule allows it |
| `@@\|\|example.com^$important` | Allows it over every other blocking rule here |
| `/^ads[0-9]+\./` | Blocks names that match a pattern |
| `\|\|old.example.com^$dnsrewrite=192.168.1.20` | Answers with this address, for subdomains too |
| `\|\|old.example.com^$dnsrewrite=new.example.com` | Answers with another name |
| `\|\|old.example.com^$dnsrewrite=NXDOMAIN` | Says the name doesn't exist |

An allow rule doesn't override a [policy](Network#policies).

A rule can match only a name. URLs, page paths, `##` rules and other `$` options don't work. If one line is wrong, none of the new rules apply and the old ones stay.

### Website categories

Categories name the kind of website in the log and in [website alerts](Network#website-alerts). They don't block anything. The person who first set up Vantyr can choose **Set up**.

## Devices

**DNS > Devices** gives one device its own settings. Choose **Add device settings** and pick the device.

| Setting | What it does |
| --- | --- |
| **Block lists** | Turn off to stop blocking on this device. [Policies](Network#policies) still apply. |
| **Record in the DNS log** | Turn off to keep its lookups out of the log. |
| **Safe search** | Follow the home, or turn it on or off for this device. |
| **Use household DNS servers** | Turn off to give it its own DNS servers. |
| **IP addresses** | How the DNS server recognises the device. |

The settings follow the IP address. Reserve the device's address on your router so it doesn't change.

**Reset to defaults** in the device's menu removes its settings.

## Settings

Some sections show only a **Customise** button at first. Choose it to change the settings.

### Gateway status

The gateway is the DNS server itself. This page shows whether it is up to date and which block lists it uses.

**Test a lookup** asks it about a name. **Ask the gateway** shows what your devices get. **Ask its DNS servers** shows the answer without your settings.

### DNS servers

These answer the names Vantyr doesn't know. A new home starts with Google's `8.8.8.8` and `8.8.4.4`.

- **Use Quad9** switches to Quad9 with encryption.
- **Customise** lets you add up to 8 servers. Choose **Plain DNS** or **Encrypted DNS**. Encrypted servers need a hostname and an IP address.

Encryption covers the path from Vantyr to those servers. Your devices still use plain DNS to reach Vantyr at home.

Under **Advanced** you can choose which server to ask, add fallback servers, and send some domains to other servers.

### Safe search

**Filter search results** hides adult results on Google and Bing. **YouTube Restricted Mode** can be off, moderate or strict. Other search engines aren't covered.

### Blocked answers and cache

**When a site is blocked** sets what the device is told:

| Choice | Result |
| --- | --- |
| **Say it doesn't exist** | The default. The browser says it can't find the website. |
| **Refuse to answer** | The DNS server refuses. Some devices then try another DNS server. |
| **Send to an address** | The device gets an address you choose. |

**Remember answers** keeps answers for a while, so repeat lookups are fast. If a website moved and you still get the old address, use **Clear cache**.

**Check DNSSEC signatures** rejects forged answers for domains that are signed. It is off by default.

### Who can use DNS

List devices or networks to allow or block, and limit lookups per device. A blocked device wins over an allowed one.

Never open port 53 to the internet.

### Answers

Turn off **Return IPv6 addresses** if IPv6 doesn't work on your network.

## Troubleshooting

### Test the DNS server

Replace `192.168.1.10` with your `DNS_LISTEN_ADDRESS`:

```bash
dig @192.168.1.10 example.com
```

On Windows:

```bash
nslookup example.com 192.168.1.10
```

| Result | Meaning |
| --- | --- |
| An address | The DNS server works. |
| `NXDOMAIN` | The name is blocked or doesn't exist. Check the log. |
| `REFUSED` | Check **Who can use DNS**. |
| A timeout | Check that the DNS server is running and that a firewall allows port 53 on UDP and TCP. |

### Find out why a website is blocked

1. Open **DNS > Log** and search for the name.
2. Read the reason, or click the website to see the list that matched.
3. Choose **Allow** or **Unblock**.

If there is no button, a service or a policy blocked it. Change it under **Apps and services** or [Policies](Network#policies).

A page can use other domains. If it still looks broken, filter the log by that device and **Blocked**.

### A device ignores Vantyr

If a device has no new lookups, or blocked websites still open, check these:

1. Reconnect it to the network, so it gets the new DNS server.
2. Look for a DNS server set by hand in its network settings.
3. Turn off **Private DNS** on Android.
4. Turn off iCloud Private Relay on Apple devices.
5. Turn off secure DNS in the browser.
6. Turn off any VPN.
7. Check that the router doesn't also hand out another DNS server, including one for IPv6.

### A change has no effect

Look for a notice on **DNS > Blocking** and check **Gateway status**. The device may also remember the old answer for a while. Restart the browser or reconnect the device.
