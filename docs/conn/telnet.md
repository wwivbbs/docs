# WWIVd - The WWIV Telnet Server
***



## Configuration

wwivd is configured using wwivconfig, along with most other parts of WWIV
BBS.  There is a menu item ```(W) wwivd Configuration```.

This is where you set your file paths, nodes, and all your Telnet Server Settings. For most part, once you set this up you will be done with this screen.

For initial setups, just correct the port numbers if needed, otherwise it
is expected to work out of the box for a default install once you run
the wwivd binary.

## wwivd Configuration page

```
┌──────────────────────────────────────────────────── wwivd Configuration ┐
│       Telnet Port: 23                                                   │
│          SSH Port: -1                                                   │
│         HTTP Port: 8080                                                 │
│      HTTP Address: 127.0.0.1                                            │
│        BinkP Port: 24554                                                │
│   Net receive cmd: .\networkb --receive --handle=@H                     │
│      Run BeginDay: No                                                   │
│      BeginDay Cmd: bbs -e                                               │
│      Net Callouts: Yes                                                  │
│   Net Callout Cmd: \wwiv\networkb --send --net=@T --node=@N             │
│   Matrix Filename:                                                      │
│   Matrix Settings: [Press Enter to Edit]                                │
│          Blocking: [Press Enter to Edit]                                │
└─────────────────────────────────────────────────────────────────────────┘
```

##### Telnet Port      

This is the port number to listen on for telnet. By default WWIV binds to all addresses.  By default wwivd uses port 23 (standard telnet port) on Windows
and port 2323 on other platforms since non-root users can not bind to port
numbers lower than 1024 by default.

##### SSH Port 

This is the port number to listen on for SSH. By default WWIV binds to all addresses. wwivd uses the standard ssh port (22).

##### HTTP Address

This is the port number to listen on for the HTTP status listener.  This listener is used to handle ```/status``` requests for healthchecking.  This is port 8080
by default.  Also note that this is only for serving status and health check
information and may be used to tie into monitoring or service level alerting.

##### BinkP Port

This is the port number to listen on for BinkP connections. By default WWIV binds to all addresses. wwivd uses the standard binkp port number of 24554.  If you have
another service (like binkd) listening on this port, you should specify a
different port number for wwivd.


##### Net receive cmd

The command to execute to handle a binkp request.

The commandline supports the following parameters of the form "@<Character>":

Param | Description
:----:| ------------------
  H   | Socket handle to the socket that has accepted the connection
<br/>

##### Run BeginDay

Should wwivd execute the BeginDay Cmd each day?

##### BeginDay Cmd

The command to execute once a day for daily housekeeping.

The commandline supports no parameters of the form "@<Character>"


##### Net Callouts

Should WWIV automatically make WWIVnet network callouts as specified in the WWIVnet config files for the network.


##### Net Callout Cmd

The command to callout to use for a Net Callout

The commandline supports the following parameters of the form "@<Character>":

Param | Description
:----:| ------------------
  N   | WWIVnet or Fido Network address of the remote server to connect.
  T   | The network "number" for the network to connect to. (i.e. 0 for the first network)
<br/>

##### Matrix Filename 

Filename to display if more than one BBS is defined in the Matrix Settings.

##### Matrix Settings

Configuration for invoking one or more BBS softwares after a telnet session has 
been entablished.

The commandlines in the matrix setting to spawn the BBS supports the following
parameters of the form "@<Character>":

Param | Description
:----:| ------------------
  N   | BBS Node number to spawn,
  H   | Socket handle to the socket that has accepted the connection

<br/>

##### Blocking

Configuration for automatic blocking, safelisting, blocklisting, and other defense mechanisms such as "Fake Mailer Mode"

The ```Blocking``` screen looks like this:

```
┌───────────────────────────────────────────────── Blocking Configuration ┐
│              Use goodip.txt? Yes                                        │
│               Use badip.txt? Yes                                        │
│              Country Lookup: Database File                              │
│               Database File: data/dbip-country-lite.mmdb                │
│                  DNS Server:                                            │
│           Blocked Countries: [Edit]                                     │
│                                                                         │
│        Enable Auto Blocking? Yes                                        │
│  # connects needed to block: 3             Within seconds: 30           │
│            Blocking Time #1: 15m    #2: 1h     #3: 1d     #4: 30d       │
└─────────────────────────────────────────────────────────────────────────┘
```

## Blocking callers by country

wwivd can refuse calls from countries that you choose. To set it up:

1. Pick how wwivd finds a caller's country with ```Country Lookup```. The
   choices are described below.
2. Add the countries to ```Blocked Countries```, using their
   [ISO 3166 numeric codes](https://en.wikipedia.org/wiki/ISO_3166-1_numeric).
   For example, 840 is the United States and 276 is Germany.
3. Restart wwivd.

Country Lookup | How it finds the country
-------------- | ------------------
Off            | It doesn't, so no countries are blocked.
Database File  | From a file on your computer. This is the best choice for most systems.
DNS Server     | From a DNS server that you name in ```DNS Server```.
Web: ...       | From a web service.

A caller whose country can't be found is let in. That includes when the file is
missing or the web service is down. No lookup is perfect, so expect a few callers
to be placed in the wrong country. Addresses in ```goodip.txt``` are always let
in, so add anyone you don't want blocked by mistake.

### Database files

With a database file, callers' addresses never leave your computer, and calls
don't wait for another server. wwivd reads country databases in the ```.mmdb```
format. These are free:

Database | What you need | Updated | License
-------- | ------------- | ------- | -------
[DB-IP IP to Country Lite](https://db-ip.com/db/download/ip-to-country-lite) | Nothing, just download the MMDB file | Monthly | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
[IPinfo Lite](https://ipinfo.io/lite) | A free account, for a token | Daily | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
[IP2Location LITE IP-Country](https://lite.ip2location.com/database/ip-country) | A free account | Twice a month | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
[MaxMind GeoLite Country](https://dev.maxmind.com/geoip/geolite2-free-geolocation-data) | A free account and license key | Regularly | [GeoLite EULA](https://www.maxmind.com/en/geolite/eula)

If you're not sure which to use, start with DB-IP.

1. Download the MMDB version of the database. If it's compressed (the name ends
   in ```.gz```, ```.zip``` or ```.tar.gz```), extract the ```.mmdb``` file.
2. Copy it into the ```data``` directory of your BBS.
3. Set ```Country Lookup``` to ```Database File```.
4. Set ```Database File``` to the name of the file, such as
   ```data/dbip-country-lite.mmdb```. It's relative to your BBS directory, or
   you can use a full path.

Addresses move between countries, so get a new copy now and then. Copy it over
the old one; you don't have to restart wwivd. If you use the same name each time,
you don't have to change the setting either.

Each of these asks you to credit it where you use its data, and MaxMind also
asks you to delete an old copy within 30 days of a new release. Check the
license of the one you pick.

### Web services

A web service needs no download, but wwivd sends it the address of each new
caller. wwivd remembers each answer for a day (or until it's restarted), so a
caller who comes back isn't looked up again. If the service doesn't answer, wwivd
lets callers in, and tries it again after a minute.

None of these need an account or a key the way wwivd uses them, and wwivd always
uses HTTPS.

Service | Free limit | Notes
------- | ---------- | -----
[country.is](https://country.is) | 10 lookups a second | Free for any use
[InternetData](https://internetdata.io) | Not published for use without a key | Free lookups are for any use. See its [terms](https://internetdata.io/terms).
[IP2Location.io](https://www.ip2location.io/pricing) | 1,000 lookups a day | Asks you to credit it
[ipwhois.io](https://ipwhois.io/docs) | 1,000 lookups a day | Free for any use

These were the limits in December 2026. Check the service's site for the current
ones.

### DNS server

This is for a DNS server that works the way zz.countries.nerd.dk did, before it
shut down: wwivd looks up the caller's address with its parts reversed, and the
answer is ```127.0.x.y```, where ```x``` times 256 plus ```y``` is the country's
numeric code. It only works for IPv4 callers. We don't know of a public server
like this now, so it's mainly for people who run their own.
