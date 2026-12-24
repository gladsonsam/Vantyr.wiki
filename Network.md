# Network

**Network** connects Vantyr to your router, lists the devices in your home, and holds the rules and access for the home. Blocking and the lookup log are on [DNS](DNS).

The network features come with the home setup. See [Deployment](Deployment).

The first time you open **Network**, choose **Set up my home**. The menu then shows **Overview**, **Router**, **Gateways** and **Web protection**. **Advanced** adds the rest.

## With and without UniFi

Vantyr can connect to UniFi routers only.

| | With UniFi | Without UniFi |
| --- | --- | --- |
| DNS, blocking and the log | Yes | Yes, set the router's DNS yourself |
| Policies and website alerts | Yes | Yes |
| Device list | Filled in from the router | Agents, and devices you add by hand |
| Traffic by app | Yes, with a UniFi login | No |
| Web protection for phones | Yes, with a UniFi login | No |

## Connect UniFi

You can connect in two ways. Use a login unless you only need the device list and the DNS change.

| | UniFi login | API key |
| --- | --- | --- |
| Device list and DNS change | Yes | Yes |
| Traffic by app | Yes | No |
| Web protection for phones | Yes | No |

The dashboard can't change the login or remove the router later, so use a login you will keep.

1. On the UniFi console, create a local admin account for Vantyr. For a key, create an Integration API key instead.
2. In Vantyr, go to **Network > Router**.
3. Enter the **Console address**, such as `192.168.1.1`.
4. Choose **UniFi login** or **API key** and fill it in.
5. Choose **Connect**.
6. If Vantyr asks **Trust this console?**, compare the fingerprint with the console's certificate. If they match, choose **Trust and connect**.
7. If you have several locations, pick one and choose **Use**.

Vantyr checks the certificate before it sends your login or key. If it says the certificate can't be used, the certificate has expired or has no usable name. Install a valid one on the console, or add its file under **More options**.

**More options** also lets you enter a hostname and its IP address.

### Send a network's DNS to Vantyr

1. On **Network > Router**, find **Send a network's DNS to Vantyr**.
2. Choose the network, then **Review**.
3. Check the DNS servers before and after.
4. Tick **Use Vantyr DNS for this network** and choose **Apply** within 5 minutes.
5. Reconnect your devices.

Do this once for each network.

Vantyr changes only the DNS servers that this network hands out. It replaces them with its own address. It doesn't change your Wi-Fi, VLANs, firewall or IP addresses.

If you see **Change this on the router yourself.**, Vantyr can't change that network safely. This happens with some IPv6 networks and with networks that have no DHCP server. Set the DNS server in UniFi instead.

### Undo it

Open the change on **Network > Router** and choose **Restore previous DNS**, then **Restore**. Older changes are under **Previous changes**.

**Check settings** compares the router with what Vantyr set. If someone has changed the router since, review its settings before you go on.

Restore the DNS setting before you remove Vantyr, or your home loses DNS.

## Devices on your router

Go to **Network > Router** and open **Devices**. You see each device's name, address and traffic for the last 24 hours. The list updates about every 90 seconds.

Vantyr adds every device from the router to your home. They also appear on the main device list.

### Link a device to an agent or a person

- **Agent:** Vantyr matches the agent and the router device by hardware address, so you get one device.
- **Two connections:** a laptop can appear once for Wi-Fi and once for Ethernet. Open the device, then the three-dot menu and **Merge devices…**. To split them again, open **Device connections…** and choose **Separate**.
- **Person:** open the same menu and choose **Assign people…**. You can pick more than one, or add someone new.

Assigning a person shows who a device belongs to. It doesn't prove who is using it.

Some phones use a private Wi-Fi address that changes. They can appear as a new device each time. Turn that off for your home Wi-Fi in the phone's settings.

**Remove device…** takes a device without an agent off the list and keeps its history. To bring it back, open the **More** menu on the main device list and choose **Removed devices**.

### Traffic by app

The **Applications** tab and each device's page show traffic by app for the last 24 hours.

- UniFi works out the app. Vantyr shows what UniFi reports, so some traffic is unknown or wrong.
- You get totals only, not websites or content.
- Some routers don't report it. Vantyr then says so or shows nothing.

## Web protection

Web protection lets Vantyr see and filter the websites opened on a phone or tablet while it is on your home Wi-Fi. It shows more than DNS, including page addresses.

The phone needs the sing-box app and a certificate from your home. Tell the person who uses the phone what it does. Banking apps and some others may not work with it.

### Before you start

- Connect UniFi with a login, not an API key.
- Set `PUBLIC_BASE_URL` to your `https` address, with nothing after the host name.
- Set `TRUSTED_PROXY_CIDRS` to the exact address of your reverse proxy, not the whole network.
- Open Vantyr at that `https` address.
- Let phones reach TCP port 15354 on the server.

See [Configuration](Configuration) for the settings and [Deployment](Deployment) for the reverse proxy.

### Set up a phone

1. Go to **Network > Web protection**.
2. Under **Home Wi-Fi**, choose your Wi-Fi and **Save**. Your router isn't changed.
3. Find the phone under **Phones and tablets** and choose **Set up**.
4. Scan the code with the phone within 10 minutes.
5. On the phone, choose **iPhone or iPad** or **Android**, then **Continue**.
6. Choose **Download certificate** and approve it:
   - **iPhone:** in Settings, open **Profile Downloaded** and install Vantyr. Then go to **General > About > Certificate Trust Settings** and turn on full trust for Vantyr Home.
   - **Android:** in Settings, search for **Install a certificate**, choose **CA certificate** and select Vantyr Home.
7. Choose **Next: connect**. Install sing-box, then choose **Add the connection** and turn it on.
8. Say yes to the VPN question, and let the app see your Wi-Fi so it knows when you're home.
9. Choose **Next: check it works**, then **Open a test website**. The page says **It works**.

If the phone isn't listed, its type is wrong. Devices from the router start as **Other**. Go to **Advanced > Household**, edit the device, and set its type to phone or tablet.

If a website won't open, check the Wi-Fi, the connection in sing-box and the certificate.

### See web requests

The **Web requests** tab lists websites by device. Open a row for the page address and the reason. **Copy link for a viewer** gives a link to someone who can see activity.

The **Sign-in** tab is for homes where people sign in on a device, so that [rules for a person](#policies) can apply. Most homes don't need it.

### Remove it

1. In Vantyr, choose the trash icon next to the phone, then **Remove**.
2. On the phone, delete the connection in sing-box.
3. Delete the certificate:
   - **iPhone:** **General > VPN & Device Management**, then delete the Vantyr profile.
   - **Android:** search Settings for **User credentials** and delete Vantyr Home.

Do all three. If you only remove it in Vantyr, the phone can lose its connection at home.

## Gateways

A gateway is a program that applies your rules. The home setup creates its DNS gateway for you, so you don't need **Add gateway**.

**Network > Gateways** shows whether each one is up to date. If the DNS gateway has lost its connection, choose **Reconnect DNS**.

## Household

**Advanced > Household** holds the home's name, time zone, people and devices.

- **Add device** adds one by hand. Do this if your router isn't UniFi.
- Open a device to assign people and set their role: owner, member, guest or managed.
- Set the device type here.

Adding a connection to a device here changes only the record. It doesn't connect anything.

## Website alerts

An alert tells you when a device looks up a website.

1. Go to **Advanced > Website alerts** and choose **Add alert**.
2. Choose **A website**, which includes its subdomains, or **A blocked category**.
3. Choose one device or all devices.
4. Tick **Notify me in this browser** if you want a notification.

Categories need [website categories](DNS#website-categories) first. After an alert, the same one stays quiet for 5 minutes.

Alerts have the same [limits as the DNS log](DNS#what-the-log-cant-tell-you). Apps look up websites in the background, so a match doesn't prove that someone visited.

For alerts about apps and windows on a computer, see [Rules](Rules).

## Policies

Most homes need only [DNS > Blocking](DNS#blocking). Use a policy when devices or people need different rules.

1. Go to **Advanced > Policies** and choose **New revision**.
2. Add rules under **Blocked for everyone**.
3. Under **Device profiles**, list what a group of devices may use. A profile blocks everything it doesn't allow.
4. Under **Devices**, give each device a profile. Set one for **All other devices** too.
5. Choose **Save revision**.
6. **Assign** it to your gateway. It does nothing until you do.

**Rules for a person** work only on a device where that person has signed in.

**History** shows older versions. You can compare them, or **Roll back** to one. **Temporary approvals** allow something for 15 minutes to 24 hours.

## Access

Dashboard roles don't give access to the home network. Other people, even other administrators, see none of it by default. The administrator who sets up the home gets full access.

**Advanced > Access** has:

- **Who has access:** what each person can do. **Sets up own devices** lets someone add their own devices.
- **Linked accounts:** connects a dashboard account to a person in the home. **Unlink** signs out their devices.
- **Setup links:** a link to the page where people set up their own devices.

You can't make someone an administrator of the home or let them see activity from this page.

## Change history

**Advanced > Change history** shows who changed what in the home, and when. Filter by type of change, username or date. Open a row for details.

`VANTYR_AUDIT_DAYS` sets how long the server keeps it. See [Configuration](Configuration).
