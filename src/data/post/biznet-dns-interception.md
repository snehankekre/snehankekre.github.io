---
title: Indonesian ISP Biznet forges DNS replies from Google, Cloudflare and the root servers
publishDate: 2026-12-18
updateDate: 2026-12-26
excerpt: "Biznet answers plain DNS queries on UDP port 53 itself, whichever outside server they are addressed to, and forges the reply to match. Packet captures, a canary domain and RIPE Atlas data show how it works, what it changes, and that it began on 21 January 2025."
category: networking
tags: [dns, dns hijacking, biznet, indonesia, isp, dns-over-tls, ripe atlas, censorship, privacy]
metadata:
  description: "Biznet answers plain DNS queries on UDP port 53 itself, whichever outside server they are addressed to, and forges the reply to match. Packet captures, a canary domain and RIPE Atlas data show how it works, what it changes, and that it began on 21 January 2025."
draft: false
image: '~/assets/images/og-biznet-dns-interception.png'
---

<style>
.fig{margin:2rem 0}
.fig svg{width:100%;height:auto;display:block;color:var(--aw-color-text-default);font-family:ui-monospace,SFMono-Regular,Menlo,Consolas,monospace}
.fig figcaption{font-size:.9rem;opacity:.75;margin-top:.5rem}
.tl-y,.tl-p,.tl-k,.tl-a{font-size:11px;fill:currentColor}
.tl-a{font-weight:700}
.tl-g{fill:#2e9e5b}.tl-x{fill:#d6453d}.tl-m{fill:#d89a2b}
.tl-l{fill:none;stroke:#d6453d;stroke-width:1.5}
.tl-n{fill:currentColor;opacity:.35}
.tl-line{stroke:currentColor;stroke-dasharray:3 3;opacity:.7}
.pd-box{fill:none;stroke:currentColor;stroke-width:1.2}
.pd-bad{fill:none;stroke:#d6453d;stroke-width:2}
.pd-ok{stroke:#2e9e5b;stroke-width:2;fill:none}
.pd-udp{stroke:#d6453d;stroke-width:2;fill:none}
.pd-line{stroke:currentColor;stroke-width:1.2;fill:none}
.pd-t{font-size:12px;fill:currentColor}
.pd-s{font-size:10.5px;fill:currentColor;opacity:.75}
.pd-r{font-size:11px;fill:#d6453d;font-weight:700}
.pd-o{font-size:11px;fill:#2e9e5b;font-weight:700}
.sq-h{font-size:13px;font-weight:700;fill:currentColor}
.sq-life{stroke:currentColor;opacity:.3;stroke-dasharray:2 4}
.sq-life-bad{stroke:#d6453d;opacity:.6;stroke-dasharray:2 4}
.sq-dead{stroke:currentColor;opacity:.35;stroke-dasharray:4 4}
.hc-grid{stroke:currentColor;opacity:.12}
.hc-u{stroke:#d6453d;stroke-width:3}.hc-ud{fill:#d6453d}
.hc-t{stroke:#2e9e5b;stroke-width:3}.hc-td{fill:#2e9e5b}
.kf{border:1px solid rgba(127,127,127,.4);border-left:4px solid #d6453d;padding:.9rem 1.25rem .4rem;margin:1.75rem 0;border-radius:6px}
.kf p.kf-h{font-weight:700;margin:0 0 .4rem}
.kf li{margin:.35rem 0}
</style>

On the evening of 17 December 2026 the internet at my house in Bali stopped working. The
Wi-Fi was up and the fibre was up, but nothing would load. [Mullvad](https://mullvad.net/) worked, and so did a
WireGuard tunnel to a VPS I rent, which told me the line was fine and something about DNS
was broken.

Fixing it took an hour. Working out why took the rest of the night, and the answer is
bigger than my router. [Biznet](https://www.biznetnetworks.com/en/) ([AS17451](https://bgp.he.net/AS17451)), my ISP and a major home broadband provider in Indonesia, answers plain DNS
queries on UDP port 53 itself, whichever outside server they are addressed to. From my line I sent
them to 20 different destinations: Google's 8.8.8.8, Cloudflare's 1.1.1.1, AdGuard, a root
server, a Fastly web server, and an address reserved for documentation that exists nowhere
on the internet. The same Biznet system answered every one, with the source address forged
to look like the server I asked. Public RIPE Atlas data shows the same thing on every
Biznet probe since the morning of 21 January 2025. The practice has a name, transparent
DNS proxying, or in Indonesia "port 53 redirection".

The evidence comes from packet captures, a canary domain that shows which machines resolve
my queries, and twelve years of public RIPE Atlas measurements that date the switch-on to
within an hour. Every test, script and raw log is in
[snehankekre/biznet-dns](https://github.com/snehankekre/biznet-dns), along with `check.sh`,
which tells you in a few seconds whether your ISP does this.

<div class="kf">
<p class="kf-h">Key findings</p>
<ul>
<li>Biznet answers DNS queries sent on UDP port 53 itself and forges the reply's source address to match the server that was asked. On my line it answered for all 20 routed destinations I tried, including Google, Cloudflare, AdGuard, a root server, web servers that run no DNS, and an address that does not exist. RIPE Atlas shows it on every Biznet probe since the morning of 21 January 2025.</li>
<li>One front end, seven hops from my laptop and about five into Biznet's network, forges every reply. It reports <code>unbound 1.19.2</code> and the hostname <code>dns-btv-redirect</code>, and the lookups behind it come from 17 Biznet addresses named <code>dns-cache1b</code> to <code>dns-cache2j</code>. The server you chose never sees the query.</li>
<li>It changes what you get back. Blocked sites point to Biznet's block page, filtering offered by your chosen resolver disappears, TTLs are raised to an hour (beyond what RFC 4035 allows for signed records), the DNSSEC AD flag is never set, the client subnet hint is stripped, and non-recursive queries are refused, which leaves a self-hosted recursive resolver nothing to talk to over UDP.</li>
<li>TCP port 53 and encrypted DNS reach the real servers untouched.</li>
<li>The Atlas probes are in Jakarta, Depok, Surabaya and Bali. Telkom, Link Net, Telkomsel and XL mobile also intercept, without naming their resolvers.</li>
<li>I found no sign of Biznet replaying my queries within an hour, and I could not show that the AdGuard outage that started all this was deliberate.</li>
<li>Biznet confirmed on 24 December 2026 that the interception is intentional and applies to all its customers. It also said that a mechanism to block DNS-over-TLS and DNS-over-HTTPS is under development.</li>
<li>A <a href="#the-2015-ministry-letter">ministry letter from March 2015</a> told network operators to redirect all of their customers' DNS traffic. I could not confirm whether it still applies.</li>
</ul>
</div>

## Background

Before your browser can open `vimeo.com` it asks a resolver for the site's IP address. The
question is a small packet, usually sent over UDP to port 53, and it goes to whichever
resolver your device is configured to use. That choice belongs to you. People pick
resolvers for speed, for privacy, or for filtering. I used [AdGuard DNS](https://adguard-dns.io/) (94.140.14.14),
which answers 0.0.0.0 for advertising and tracking domains so they never load.

Plain DNS is unencrypted and unauthenticated. The reply is trusted because it comes back
from the address you asked, on the port you asked, with the ID you sent. Anything on the
path can read the question, and anything on the path that can forge a source address can
answer it. DNS-over-TLS (DoT, port 853, [RFC 7858](https://www.rfc-editor.org/rfc/rfc7858)), DNS-over-HTTPS (DoH, port 443, [RFC 8484](https://www.rfc-editor.org/rfc/rfc8484)) and DNS-over-QUIC (DoQ, [RFC 9250](https://www.rfc-editor.org/rfc/rfc9250)) wrap the question in TLS so that only the resolver can read or answer it.

Biznet's interceptor works by forging that source address. The diagram shows the
difference for one lookup.

<figure class="fig">
<svg viewBox="0 0 760 285" role="img" aria-labelledby="sq-t sq-d" xmlns="http://www.w3.org/2000/svg">
<title id="sq-t">A normal DNS lookup next to one on Biznet</title>
<desc id="sq-d">Left: the laptop sends a UDP query to 8.8.8.8 and Google answers. Right: on Biznet the query is caught at hop 7, a Biznet resolver called dns-btv-redirect answers it, and the reply arrives with 8.8.8.8 forged as its source. Google never sees the query.</desc>
<defs><marker id="sq-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor"/></marker></defs>
<text x="175" y="22" text-anchor="middle" class="sq-h">what should happen</text>
<rect x="5" y="36" width="70" height="30" rx="5" class="pd-box"/><text x="40" y="56" text-anchor="middle" class="pd-t">laptop</text>
<rect x="265" y="36" width="90" height="30" rx="5" class="pd-box"/><text x="310" y="56" text-anchor="middle" class="pd-t">8.8.8.8</text>
<line x1="40" y1="66" x2="40" y2="270" class="sq-life"/>
<line x1="310" y1="66" x2="310" y2="270" class="sq-life"/>
<line x1="40" y1="105" x2="308" y2="105" class="pd-line" marker-end="url(#sq-a)"/>
<text x="175" y="98" text-anchor="middle" class="pd-s">UDP to 8.8.8.8:53 · A? example.com</text>
<line x1="310" y1="175" x2="42" y2="175" class="pd-ok" marker-end="url(#sq-a)"/>
<text x="175" y="168" text-anchor="middle" class="pd-o">from 8.8.8.8 (really Google)</text>
<text x="175" y="192" text-anchor="middle" class="pd-s">its answer, its TTLs, its filtering</text>
<text x="570" y="22" text-anchor="middle" class="sq-h">what happens on Biznet</text>
<rect x="400" y="36" width="70" height="30" rx="5" class="pd-box"/><text x="435" y="56" text-anchor="middle" class="pd-t">laptop</text>
<rect x="660" y="36" width="90" height="30" rx="5" class="pd-box"/><text x="705" y="56" text-anchor="middle" class="pd-t">8.8.8.8</text>
<line x1="435" y1="66" x2="435" y2="270" class="sq-life"/>
<line x1="705" y1="66" x2="705" y2="270" class="sq-life"/>
<rect x="515" y="36" width="110" height="30" rx="5" class="pd-bad"/><text x="570" y="56" text-anchor="middle" class="pd-t">hop 7</text>
<line x1="570" y1="66" x2="570" y2="270" class="sq-life-bad"/>
<line x1="435" y1="105" x2="568" y2="105" class="pd-line" marker-end="url(#sq-a)"/>
<line x1="570" y1="105" x2="695" y2="105" class="sq-dead"/>
<text x="635" y="98" text-anchor="middle" class="pd-r">never arrives</text>
<text x="500" y="98" text-anchor="middle" class="pd-s">UDP to 8.8.8.8:53</text>
<text x="577" y="138" class="pd-s">dns-btv-redirect</text><text x="577" y="152" class="pd-s">resolves it via</text><text x="577" y="166" class="pd-s">dns-cache1b … 2j</text>
<line x1="570" y1="205" x2="437" y2="205" class="pd-udp" marker-end="url(#sq-a)"/>
<text x="503" y="198" text-anchor="middle" class="pd-r">"from 8.8.8.8"</text>
<text x="503" y="222" text-anchor="middle" class="pd-s">forged source, IP TTL 57</text>
<text x="503" y="236" text-anchor="middle" class="pd-s">Biznet's answer and TTLs</text>
<line x1="385" y1="10" x2="385" y2="275" class="sq-life"/>
</svg>
<figcaption>Left, a normal lookup. Right, the same lookup on Biznet. The laptop has no way to tell them apart from the packets alone.</figcaption>
</figure>

### DNS filtering in Indonesia

Indonesian ISPs block sites on lists maintained by the communications ministry (Kominfo, now [Komdigi](https://www.komdigi.go.id/)). Community trackers of Indonesian ISPs, such as the
[bebasid KominFudge table](https://github.com/bebasid/KominFudge/blob/main/README.en.md),
report that the ministry has pushed home ISPs to redirect port 53 since 2015, and a
[net4people thread](https://github.com/net4people/bbs/issues/319) from December 2023
documents other Indonesian ISPs blocking DoT and DoH. The 2015 push was a letter from the
communications minister, which told network operators to redirect all of their customers' DNS
traffic by 31 May 2015. I quote it under [The 2015 ministry letter](#the-2015-ministry-letter).
Biznet has since named the laws and regulations it relies on, which are listed under
[Right of reply](#right-of-reply).

Answering every DNS question yourself is the cheapest way to make sure customers get the
blocklist whichever resolver they chose, so that is the likely purpose of what follows.
Its side effects are set out in Finding 7.

## Method

Everything ran on 17 December 2026 from one Biznet Home fibre line in Denpasar: an Asus
RT-AX52 router (firmware 3.0.0.4.388_34314) behind Biznet's ONT, with no IPv6. The tools
were a MacBook with `dig` 9.10.6, `curl` and `tcpdump`, plus small Python scripts using
[dnspython](https://github.com/rthalley/dnspython) 2.7.0 and [aioquic](https://github.com/aiortc/aioquic) 1.9.3. Biznet puts the line behind carrier-grade NAT, so the ONT's WAN address is a private 10.109.x.x one. The public address that outside servers see is Biznet's NAT address for my line, masked as 112.78.x.x throughout.

The core method is a comparison. The same query goes out over UDP port 53, which is what
gets intercepted, and over TCP port 53 or DNS-over-TLS, which reach the real server. Where
the two disagree, the UDP answer is Biznet's. For an outside view I used Mullvad's
WireGuard relay in Kuala Lumpur. To see the far end of my queries I used a canary domain
whose authoritative server logs every lookup. To see beyond my own line I used public
RIPE Atlas data from 518 Indonesian probes going back to 2014. In the repo every test is
numbered, T01 to T37, with its exact command, timestamp and raw output.

## How I found it

The Asus runs [`dnsmasq`](https://thekelleys.org.uk/dnsmasq/doc.html) for the house and forwarded every lookup to [`stubby`](https://github.com/getdnsapi/stubby), which sent it
to AdGuard over DoT in Strict mode. Strict mode means stubby never falls back to plain DNS,
so if TLS to AdGuard fails, every lookup in the house fails with it.

Over SSH I asked each layer on the router directly:

```
$ nslookup google.com 127.0.0.1        # dnsmasq, used by the whole house
;; connection timed out; no servers could be reached
$ nslookup google.com 127.0.1.1        # stubby, the DoT forwarder
;; connection timed out; no servers could be reached
$ nslookup google.com 94.140.14.14     # plain DNS from the router to AdGuard
Address 1: 142.250.4.113 ...
```

Stubby had stopped answering. I switched DoT off, pointed `dnsmasq` at AdGuard over plain
DNS, and the house came back. Then I noticed the answer AdGuard had just given:

```
$ dig +short doubleclick.net @94.140.14.14
142.250.4.113
142.250.4.102
...
```

AdGuard answers 0.0.0.0 for `doubleclick.net`. Those are Google's real addresses, so
whatever answered me was not AdGuard.

## Finding 1: plain DNS to any routed address gets a Biznet answer

So I sent DNS queries to addresses that should not answer them. [a.root-servers.net](https://root-servers.org/) is an authoritative server for the root zone. It never offers recursion, so it never sets the `ra`
(recursion available) flag, and it answers a question about `example.com` with a referral
to the `.com` servers. Over UDP from my house it did something else:

```
$ dig example.com A @198.41.0.4            # UDP
;; flags: qr rd ra; QUERY: 1, ANSWER: 2, AUTHORITY: 0, ADDITIONAL: 1
example.com.   3582  IN  A  104.20.23.154
example.com.   3582  IN  A  172.66.147.243

$ dig +tcp example.com A @198.41.0.4       # TCP
;; flags: qr rd; QUERY: 1, ANSWER: 0, AUTHORITY: 13, ADDITIONAL: 27
```

Over UDP "the root server" returned a finished, recursive answer. Over TCP the real root
server returned what it always returns, a referral to the 13 `.com` servers.

The same happened for 20 public destinations, including web servers that run no DNS
service at all (Fastly 151.101.1.140, Apple 17.253.144.10, GitHub 140.82.112.3, Akamai,
Microsoft), the `.com` registry's a.gtld-servers.net, Google's authoritative
ns1.google.com, and 192.0.2.1, which [RFC 5737](https://www.rfc-editor.org/rfc/rfc5737) reserves for documentation. Every UDP answer
carried `ra`, and every answer carried the same TTL, which fell by about a second per
second as I moved from one address to the next (3600, 3599, 3595 ... 3570 across 25
seconds). Twenty unrelated servers do not share a cache countdown. One cache was answering
for all of them. Over TCP every one of those addresses behaved like itself: the root sent
its referral, ns1.google.com sent its real REFUSED, and the web servers refused or timed
out.

## Finding 2: the resolver names itself

DNS servers will often say what they are if you ask a CHAOS-class question ([RFC 4892](https://www.rfc-editor.org/rfc/rfc4892)). Sent over UDP
to 1.1.1.1:

```
$ dig +short CH TXT version.bind @1.1.1.1
"unbound 1.19.2"
$ dig +short CH TXT hostname.bind @1.1.1.1
"dns-btv-redirect"
```

Cloudflare does not run [unbound](https://nlnetlabs.nl/projects/unbound/about/), and over TCP the same address answers as Cloudflare:

```
$ dig +tcp +short CH TXT id.server @1.1.1.1
"cgk02"
$ dig +short CH TXT id.server @1.1.1.1
"dns-btv-redirect"
```

CGK is the IATA code for Jakarta's airport, and Cloudflare names its data centres that way.
Over TCP the answer moves between `cgk01` and `cgk02` from one query to the next, which is
Cloudflare's anycast at work. Over UDP it is always `dns-btv-redirect`.

| Asked over UDP | hostname.bind | version.bind | Over TCP the server says |
|---|---|---|---|
| 1.1.1.1 (Cloudflare) | dns-btv-redirect | unbound 1.19.2 | `cgk01` or `cgk02`, Jakarta |
| 8.8.8.8 (Google) | dns-btv-redirect | unbound 1.19.2 | NSID `gpdns-sin`, Singapore |
| 94.140.14.14 (AdGuard) | dns-btv-redirect | unbound 1.19.2 | AdGuard's filtering, 0.0.0.0 for ad domains |
| 192.0.2.1 (does not exist) | dns-btv-redirect | unbound 1.19.2 | no answer |

To see where this resolver does its lookups from, I asked Google and Akamai to echo
the address that reached them:

```
$ dig +short TXT o-o.myaddr.l.google.com @8.8.8.8    # UDP
"2404:8000:11:2:250:56ff:fe88:859e"
$ dig +short whoami.akamai.net @8.8.8.8              # UDP
203.142.84.212
```

2404:8000::/32 is registered to Biznet (`BIZNET-AP-IDNIC-ID-20081114`), and
203.142.84.212 has the reverse name `dns-cache2i.biz.net.id`. The IPv6 address contains
`250:56ff:fe`, an interface ID built from a MAC address that starts 00:50:56, which is
VMware's prefix. The resolver very likely runs in a VMware virtual machine. That part is an
inference from the address alone.

## Finding 3: one front end, about five hops into Biznet

A packet capture on the laptop shows replies that claim to come from three unrelated
addresses:

```
$ tcpdump -i en0 -n -v 'udp and src port 53'
23:59:25.625 IP (tos 0x0, ttl 57, id 42997) 8.8.8.8.53 > 192.168.50.205.63206
23:59:25.678 IP (tos 0x0, ttl 57, id 43025) 192.0.2.1.53 > 192.168.50.205.55185
23:59:25.729 IP (tos 0x0, ttl 57, id 43074) 151.101.1.140.53 > 192.168.50.205.64553
```

All three arrive with the same IP TTL, 57, and their IP ID fields come from one
incrementing counter. Earlier runs at 22:16 and 22:52, across up to ten forged sources,
showed the same thing: one counter and one TTL, so one front end forges every reply. How
many resolvers sit behind it is unknown. The real Google, reached over TCP, replies with
TTL 108. A TTL of 57 is consistent with a sender that starts at 64, the default on Linux,
the BSDs and most network appliances, about seven routers away.

I measured the distance directly by sending real DNS queries with the IP TTL set to 1, 2,
3 and so on, and recording the first value that got an answer. Queries to 1.1.1.1, 9.9.9.9,
192.0.2.1 and the Fastly address were answered from hop 7. Queries to 8.8.8.8 and 8.8.4.4
were answered from hop 8, with 12 ms more latency, and AdGuard and OpenDNS showed the same
higher latency, though I did not probe their hop. The next evening 8.8.8.8 was answered
from hop 7 while its latency stayed in the slower group. Each probe is a new flow, so load
balancing across paths of different length can produce either hop, and I no longer read
7 and 8 as two fixed routes. Both groups' replies arrive with TTL 57, so one machine
answers for all of them. The real resolvers, reached over TCP, sit 10 to 15 hops away.

<figure class="fig">
<svg viewBox="0 0 720 246" role="img" aria-labelledby="hc-t hc-d" xmlns="http://www.w3.org/2000/svg">
<title id="hc-t">How far a DNS query travels before something answers</title>
<desc id="hc-d">Queries sent with an increasing IP TTL. Over UDP every destination answers at hop 7 or 8, including a web server and a nonexistent address. Over TCP the real Cloudflare and Google are 10 and 11 hops away.</desc>
<text x="207.0" y="26" text-anchor="middle" class="pd-s">1</text>
<line x1="207.0" y1="34" x2="207.0" y2="176" class="hc-grid"/>
<text x="241.0" y="26" text-anchor="middle" class="pd-s">2</text>
<line x1="241.0" y1="34" x2="241.0" y2="176" class="hc-grid"/>
<text x="275.0" y="26" text-anchor="middle" class="pd-s">3</text>
<line x1="275.0" y1="34" x2="275.0" y2="176" class="hc-grid"/>
<text x="309.0" y="26" text-anchor="middle" class="pd-s">4</text>
<line x1="309.0" y1="34" x2="309.0" y2="176" class="hc-grid"/>
<text x="343.0" y="26" text-anchor="middle" class="pd-s">5</text>
<line x1="343.0" y1="34" x2="343.0" y2="176" class="hc-grid"/>
<text x="377.0" y="26" text-anchor="middle" class="pd-s">6</text>
<line x1="377.0" y1="34" x2="377.0" y2="176" class="hc-grid"/>
<text x="411.0" y="26" text-anchor="middle" class="pd-s">7</text>
<line x1="411.0" y1="34" x2="411.0" y2="176" class="hc-grid"/>
<text x="445.0" y="26" text-anchor="middle" class="pd-s">8</text>
<line x1="445.0" y1="34" x2="445.0" y2="176" class="hc-grid"/>
<text x="479.0" y="26" text-anchor="middle" class="pd-s">9</text>
<line x1="479.0" y1="34" x2="479.0" y2="176" class="hc-grid"/>
<text x="513.0" y="26" text-anchor="middle" class="pd-s">10</text>
<line x1="513.0" y1="34" x2="513.0" y2="176" class="hc-grid"/>
<text x="547.0" y="26" text-anchor="middle" class="pd-s">11</text>
<line x1="547.0" y1="34" x2="547.0" y2="176" class="hc-grid"/>
<text x="581.0" y="26" text-anchor="middle" class="pd-s">12</text>
<line x1="581.0" y1="34" x2="581.0" y2="176" class="hc-grid"/>
<text x="615.0" y="26" text-anchor="middle" class="pd-s">13</text>
<line x1="615.0" y1="34" x2="615.0" y2="176" class="hc-grid"/>
<text x="649.0" y="26" text-anchor="middle" class="pd-s">14</text>
<line x1="649.0" y1="34" x2="649.0" y2="176" class="hc-grid"/>
<text x="683.0" y="26" text-anchor="middle" class="pd-s">15</text>
<line x1="683.0" y1="34" x2="683.0" y2="176" class="hc-grid"/>
<text x="180" y="26" text-anchor="end" class="pd-s">hop</text>
<text x="207.0" y="192" text-anchor="middle" class="pd-s">Asus</text>
<text x="241.0" y="192" text-anchor="middle" class="pd-s">ONT</text>
<text x="180" y="61.0" text-anchor="end" class="pd-t">1.1.1.1 (Cloudflare)</text>
<line x1="207.0" y1="52.0" x2="411.0" y2="52.0" class="hc-u"/><circle cx="411.0" cy="52.0" r="6" class="hc-ud"/>
<line x1="207.0" y1="63.0" x2="513.0" y2="63.0" class="hc-t"/><circle cx="513.0" cy="63.0" r="6" class="hc-td"/>
<text x="180" y="95.0" text-anchor="end" class="pd-t">8.8.8.8 (Google)</text>
<line x1="207.0" y1="86.0" x2="445.0" y2="86.0" class="hc-u"/><circle cx="445.0" cy="86.0" r="6" class="hc-ud"/>
<line x1="207.0" y1="97.0" x2="547.0" y2="97.0" class="hc-t"/><circle cx="547.0" cy="97.0" r="6" class="hc-td"/>
<text x="180" y="129.0" text-anchor="end" class="pd-t">151.101.1.140 (Fastly web)</text>
<line x1="207.0" y1="120.0" x2="411.0" y2="120.0" class="hc-u"/><circle cx="411.0" cy="120.0" r="6" class="hc-ud"/>
<text x="496" y="135.0" class="pd-s">no DNS server, no TCP answer</text>
<text x="180" y="163.0" text-anchor="end" class="pd-t">192.0.2.1 (does not exist)</text>
<line x1="207.0" y1="154.0" x2="411.0" y2="154.0" class="hc-u"/><circle cx="411.0" cy="154.0" r="6" class="hc-ud"/>
<text x="496" y="169.0" class="pd-s">no DNS server, no TCP answer</text>
<circle cx="196" cy="212" r="6" class="hc-ud"/><text x="208" y="216" class="pd-t">UDP :53, first hop that answers</text>
<circle cx="456" cy="212" r="6" class="hc-td"/><text x="468" y="216" class="pd-t">TCP :53, the real server</text>
</svg>
<figcaption>Each query was sent with IP TTL 1, 2, 3 and so on. Over UDP, Cloudflare, Google, a Fastly web server and a nonexistent address all "answer" by hop 7 or 8. Over TCP, the real Cloudflare and Google are three hops further on.</figcaption>
</figure>

Hop 1 is my Asus and hop 2 is Biznet's ONT, which runs a separate DNS forwarder with a
different identity, so the ONT is not the interceptor.

<figure class="fig">
<svg viewBox="0 0 760 300" role="img" aria-labelledby="pd-t pd-d" xmlns="http://www.w3.org/2000/svg">
<title id="pd-t">Where Biznet intercepts DNS</title>
<desc id="pd-d">A UDP port 53 query from the laptop passes the home router (hop 1), the Biznet ONT (hop 2) and Biznet's core. At hop 7 or 8 an unbound resolver named dns-btv-redirect captures it, whatever its destination, and resolves it from 17 Biznet dns-cache addresses. TCP, DoT and DoH queries pass through to the real resolvers 10 to 15 hops away.</desc>
<defs><marker id="pd-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor"/></marker></defs>
<rect x="10" y="40" width="110" height="52" rx="6" class="pd-box"/><text x="65" y="62" text-anchor="middle" class="pd-t">laptop</text><text x="65" y="79" text-anchor="middle" class="pd-s">asks 8.8.8.8</text>
<rect x="150" y="40" width="110" height="52" rx="6" class="pd-box"/><text x="205" y="62" text-anchor="middle" class="pd-t">Asus router</text><text x="205" y="79" text-anchor="middle" class="pd-s">hop 1</text>
<rect x="290" y="40" width="110" height="52" rx="6" class="pd-box"/><text x="345" y="62" text-anchor="middle" class="pd-t">Biznet ONT</text><text x="345" y="79" text-anchor="middle" class="pd-s">hop 2</text>
<rect x="430" y="40" width="110" height="52" rx="6" class="pd-box"/><text x="485" y="62" text-anchor="middle" class="pd-t">Biznet core</text><text x="485" y="79" text-anchor="middle" class="pd-s">hops 3 to 6</text>
<rect x="575" y="30" width="175" height="72" rx="6" class="pd-bad"/><text x="662" y="52" text-anchor="middle" class="pd-t">dns-btv-redirect</text><text x="662" y="69" text-anchor="middle" class="pd-s">unbound 1.19.2</text><text x="662" y="86" text-anchor="middle" class="pd-s">hop 7 or 8, IP TTL 57</text>
<line x1="120" y1="66" x2="148" y2="66" class="pd-line" marker-end="url(#pd-a)"/>
<line x1="260" y1="66" x2="288" y2="66" class="pd-line" marker-end="url(#pd-a)"/>
<line x1="400" y1="66" x2="428" y2="66" class="pd-line" marker-end="url(#pd-a)"/>
<line x1="540" y1="66" x2="573" y2="66" class="pd-udp" marker-end="url(#pd-a)"/>
<text x="556" y="24" text-anchor="middle" class="pd-r">UDP :53, any address</text>
<rect x="575" y="160" width="175" height="56" rx="6" class="pd-box"/><text x="662" y="182" text-anchor="middle" class="pd-t">dns-cache1b … 2j</text><text x="662" y="199" text-anchor="middle" class="pd-s">17 Biznet addresses</text>
<line x1="662" y1="102" x2="662" y2="158" class="pd-udp" marker-end="url(#pd-a)"/>
<text x="654" y="135" text-anchor="end" class="pd-s">recurses, strips EDNS</text>
<rect x="575" y="245" width="175" height="44" rx="6" class="pd-box"/><text x="662" y="272" text-anchor="middle" class="pd-t">authoritative servers</text>
<line x1="662" y1="216" x2="662" y2="243" class="pd-line" marker-end="url(#pd-a)"/>
<rect x="250" y="200" width="250" height="56" rx="6" class="pd-box"/><text x="375" y="222" text-anchor="middle" class="pd-t">8.8.8.8, 1.1.1.1, AdGuard ...</text><text x="375" y="239" text-anchor="middle" class="pd-s">the real resolvers, hops 10 to 15</text>
<path d="M485,92 L485,150 L375,150 L375,198" class="pd-ok" marker-end="url(#pd-a)"/>
<text x="383" y="188" class="pd-o">TCP :53, DoT :853, DoH :443</text>
</svg>
<figcaption>Every UDP query to port 53 for a routed outside address is diverted at hop 7 or 8. TCP and encrypted DNS pass through.</figcaption>
</figure>

## Finding 4: the server you chose never sees the query

The packet capture shows who answers me. To see who asks the rest of the internet on my
behalf, I needed a domain whose authoritative server logs every query it receives.
[interactsh](https://github.com/projectdiscovery/interactsh) provides that for free on
`oast.live`. Each name I looked up was unique and random, so no cache anywhere could have
held it, and the server's log shows the source address of every query for it.

| How I sent the query | Who reached the authoritative server |
|---|---|
| UDP to 8.8.8.8 | Biznet 203.142.82.205, 203.142.84.216 |
| UDP to 1.1.1.1 | Biznet 203.142.82.202, .204, .205, .211 |
| TCP to 8.8.8.8 | Google 74.114.31.151, 172.217.32.147, 172.253.84.213 |
| DoT to 1.1.1.1 | Cloudflare 172.68.208.14, 172.68.208.80, 172.68.153.125 |

Over UDP my queries never reach Google or Cloudflare. Across the night they were resolved
from 17 Biznet addresses in two banks, 203.142.82.202 to .211 and 203.142.84.211 to .221,
whose reverse names run from `dns-cache1b` to `dns-cache1j` and from `dns-cache2a` to
`dns-cache2j`. One query is often resolved by several of them in parallel. A single deep
name was resolved in full four times, from four addresses, in the same second, and one
AAAA query produced hits from five.

The query that leaves Biznet is not the query I sent. I attached an [EDNS Client Subnet](https://www.rfc-editor.org/rfc/rfc7871) of
1.2.3.0/24, an NSID request, a cookie and an unknown option 65001. The authoritative server
received none of them. Every query from the interceptor arrives with the CD and DO flags
and a 1232-byte buffer, walks the name one label at a time ([QNAME minimisation](https://www.rfc-editor.org/rfc/rfc9156)), and keeps
whatever letter case I typed. That is stock unbound behaviour.

The clearest result came from addressing the authoritative server itself:

```
$ dig NAME @178.128.210.172                 # UDP, straight to the zone's authoritative server
;; flags: qr rd ra                          # no aa: this is not the authoritative server
   server log: query from 203.142.84.211 (dns-cache2j), flags cd, EDNS do, udp 1232

$ dig +tcp +norecurse NAME @178.128.210.172 # TCP
;; flags: qr aa                             # the real authoritative answer
   server log: query from 112.78.x.x, exactly as dig sent it
```

A UDP packet addressed to a specific server, about a name only that server knows, never
reaches it. Biznet's resolver asks on my behalf and hands me the answer with the
authoritative server's address forged on it. The same question over TCP arrives from my line's public NAT address, unchanged.

I kept the canary registered for 49 to 61 minutes after sending each of 73 names. Every one was queried
only in its initial burst, within a few seconds of sending, and only from the networks
expected for its path. I found no sign of Biznet replaying my queries, at least none that
reaches an authoritative server within an hour. That does not rule out logging. Every name
I looked up over plain DNS passed through Biznet's resolver, which is in a position to
record all of it. Biznet says it does not retain or store them.

## Finding 5: it began on 21 January 2025, across Biznet

Biznet's resolver gives its name to anyone who asks, which means it shows up in public
data. [RIPE Atlas](https://atlas.ripe.net/) is a network of thousands of small measurement
probes hosted by volunteers, many on home connections. Every probe runs [built-in measurements](https://atlas.ripe.net/docs/built-in-measurements/), and one of them,
[measurement 10301](https://atlas.ripe.net/api/v2/measurements/10301/), sends a UDP
`hostname.bind` query to K-root every four minutes. A genuine answer names a K-root
instance, such as `ns1.id-jog.k.ripe.net` in Yogyakarta, and never has `ra` set. The
results go back years and are free to download.

I pulled one hour a month from January 2014 to December 2026 for all 518 Indonesian probes,
used RIPE's monthly probe archive to work out which ISP each probe was on at each date, and
decoded every answer.

<figure class="fig">
<svg class="tl" viewBox="0 0 740 242" role="img" aria-labelledby="tl-t tl-d" xmlns="http://www.w3.org/2000/svg">
<title id="tl-t">RIPE Atlas: Biznet probes asking K-root for its name, one sample a month</title>
<desc id="tl-d">Each square is one probe in one month. Green: the real K-root answered. Solid red: a recursive resolver answered with one of Biznet's names. Hollow red: a recursive answer without Biznet's names, seen on one probe in 2024 at about 1 ms, from inside the owner's network. After 21 January 2025 every Biznet probe that answered gets Biznet's resolver.</desc>
<text x="118" y="30" class="tl-y">2024</text>
<text x="322" y="30" class="tl-y">2025</text>
<text x="526" y="30" class="tl-y">2026</text>
<text x="110" y="52" class="tl-p" text-anchor="end">23473 · Jakarta</text>
<circle cx="126.0" cy="48.0" r="2" class="tl-n"/>
<rect x="136" y="41" width="14" height="14" rx="2" class="tl-g"/>
<rect x="153" y="41" width="14" height="14" rx="2" class="tl-g"/>
<rect x="170" y="41" width="14" height="14" rx="2" class="tl-g"/>
<circle cx="194.0" cy="48.0" r="2" class="tl-n"/>
<rect x="204" y="41" width="14" height="14" rx="2" class="tl-g"/>
<rect x="221" y="41" width="14" height="14" rx="2" class="tl-g"/>
<rect x="238" y="41" width="14" height="14" rx="2" class="tl-g"/>
<rect x="255" y="41" width="14" height="14" rx="2" class="tl-g"/>
<rect x="272" y="41" width="14" height="14" rx="2" class="tl-g"/>
<circle cx="313.0" cy="48.0" r="2" class="tl-n"/>
<rect x="323" y="41" width="14" height="14" rx="2" class="tl-g"/>
<rect x="340" y="41" width="14" height="14" rx="2" class="tl-x"/>
<rect x="391" y="41" width="14" height="14" rx="2" class="tl-x"/>
<rect x="408" y="41" width="14" height="14" rx="2" class="tl-x"/>
<text x="110" y="69" class="tl-p" text-anchor="end">33512 · Jakarta</text>
<circle cx="126.0" cy="65.0" r="2" class="tl-n"/>
<rect x="136" y="58" width="14" height="14" rx="2" class="tl-g"/>
<rect x="153" y="58" width="14" height="14" rx="2" class="tl-g"/>
<rect x="170" y="58" width="14" height="14" rx="2" class="tl-g"/>
<rect x="187" y="58" width="14" height="14" rx="2" class="tl-g"/>
<rect x="204" y="58" width="14" height="14" rx="2" class="tl-g"/>
<rect x="238" y="58" width="14" height="14" rx="2" class="tl-g"/>
<rect x="255" y="58" width="14" height="14" rx="2" class="tl-g"/>
<rect x="272" y="58" width="14" height="14" rx="2" class="tl-g"/>
<rect x="289" y="58" width="14" height="14" rx="2" class="tl-g"/>
<rect x="306" y="58" width="14" height="14" rx="2" class="tl-g"/>
<rect x="323" y="58" width="14" height="14" rx="2" class="tl-g"/>
<rect x="340" y="58" width="14" height="14" rx="2" class="tl-x"/>
<rect x="357" y="58" width="14" height="14" rx="2" class="tl-x"/>
<rect x="459" y="58" width="14" height="14" rx="2" class="tl-x"/>
<rect x="476" y="58" width="14" height="14" rx="2" class="tl-x"/>
<circle cx="500.0" cy="65.0" r="2" class="tl-n"/>
<rect x="510" y="58" width="14" height="14" rx="2" class="tl-x"/>
<rect x="527" y="58" width="14" height="14" rx="2" class="tl-x"/>
<rect x="544" y="58" width="14" height="14" rx="2" class="tl-x"/>
<rect x="561" y="58" width="14" height="14" rx="2" class="tl-x"/>
<circle cx="585.0" cy="65.0" r="2" class="tl-n"/>
<rect x="595" y="58" width="14" height="14" rx="2" class="tl-x"/>
<rect x="612" y="58" width="14" height="14" rx="2" class="tl-x"/>
<rect x="629" y="58" width="14" height="14" rx="2" class="tl-x"/>
<rect x="646" y="58" width="14" height="14" rx="2" class="tl-x"/>
<rect x="663" y="58" width="14" height="14" rx="2" class="tl-x"/>
<text x="110" y="86" class="tl-p" text-anchor="end">1002497 · Depok</text>
<circle cx="126.0" cy="82.0" r="2" class="tl-n"/>
<rect x="136" y="75" width="14" height="14" rx="2" class="tl-g"/>
<rect x="153" y="75" width="14" height="14" rx="2" class="tl-g"/>
<rect x="170" y="75" width="14" height="14" rx="2" class="tl-g"/>
<rect x="187" y="75" width="14" height="14" rx="2" class="tl-g"/>
<rect x="204" y="75" width="14" height="14" rx="2" class="tl-g"/>
<rect x="221" y="75" width="14" height="14" rx="2" class="tl-g"/>
<rect x="238" y="75" width="14" height="14" rx="2" class="tl-g"/>
<circle cx="262.0" cy="82.0" r="2" class="tl-n"/>
<rect x="272" y="75" width="14" height="14" rx="2" class="tl-g"/>
<circle cx="296.0" cy="82.0" r="2" class="tl-n"/>
<circle cx="313.0" cy="82.0" r="2" class="tl-n"/>
<circle cx="330.0" cy="82.0" r="2" class="tl-n"/>
<rect x="340" y="75" width="14" height="14" rx="2" class="tl-x"/>
<rect x="357" y="75" width="14" height="14" rx="2" class="tl-x"/>
<rect x="374" y="75" width="14" height="14" rx="2" class="tl-x"/>
<rect x="391" y="75" width="14" height="14" rx="2" class="tl-x"/>
<rect x="408" y="75" width="14" height="14" rx="2" class="tl-x"/>
<rect x="425" y="75" width="14" height="14" rx="2" class="tl-x"/>
<rect x="442" y="75" width="14" height="14" rx="2" class="tl-x"/>
<rect x="459" y="75" width="14" height="14" rx="2" class="tl-x"/>
<rect x="476" y="75" width="14" height="14" rx="2" class="tl-x"/>
<rect x="493" y="75" width="14" height="14" rx="2" class="tl-x"/>
<rect x="510" y="75" width="14" height="14" rx="2" class="tl-x"/>
<rect x="527" y="75" width="14" height="14" rx="2" class="tl-x"/>
<rect x="544" y="75" width="14" height="14" rx="2" class="tl-x"/>
<rect x="561" y="75" width="14" height="14" rx="2" class="tl-g"/>
<rect x="578" y="75" width="14" height="14" rx="2" class="tl-g"/>
<rect x="595" y="75" width="14" height="14" rx="2" class="tl-x"/>
<rect x="612" y="75" width="14" height="14" rx="2" class="tl-x"/>
<rect x="629" y="75" width="14" height="14" rx="2" class="tl-x"/>
<rect x="646" y="75" width="14" height="14" rx="2" class="tl-x"/>
<rect x="663" y="75" width="14" height="14" rx="2" class="tl-x"/>
<text x="110" y="103" class="tl-p" text-anchor="end">22272 · Surabaya</text>
<circle cx="126.0" cy="99.0" r="2" class="tl-n"/>
<circle cx="143.0" cy="99.0" r="2" class="tl-n"/>
<circle cx="160.0" cy="99.0" r="2" class="tl-n"/>
<circle cx="177.0" cy="99.0" r="2" class="tl-n"/>
<circle cx="194.0" cy="99.0" r="2" class="tl-n"/>
<circle cx="211.0" cy="99.0" r="2" class="tl-n"/>
<circle cx="228.0" cy="99.0" r="2" class="tl-n"/>
<rect x="442" y="92" width="14" height="14" rx="2" class="tl-x"/>
<rect x="459" y="92" width="14" height="14" rx="2" class="tl-x"/>
<rect x="476" y="92" width="14" height="14" rx="2" class="tl-x"/>
<rect x="493" y="92" width="14" height="14" rx="2" class="tl-x"/>
<rect x="510" y="92" width="14" height="14" rx="2" class="tl-x"/>
<rect x="527" y="92" width="14" height="14" rx="2" class="tl-x"/>
<rect x="561" y="92" width="14" height="14" rx="2" class="tl-x"/>
<rect x="578" y="92" width="14" height="14" rx="2" class="tl-x"/>
<rect x="595" y="92" width="14" height="14" rx="2" class="tl-x"/>
<rect x="612" y="92" width="14" height="14" rx="2" class="tl-x"/>
<rect x="629" y="92" width="14" height="14" rx="2" class="tl-x"/>
<rect x="646" y="92" width="14" height="14" rx="2" class="tl-x"/>
<rect x="663" y="92" width="14" height="14" rx="2" class="tl-x"/>
<rect x="680" y="92" width="14" height="14" rx="2" class="tl-x"/>
<rect x="697" y="92" width="14" height="14" rx="2" class="tl-g"/>
<rect x="714" y="92" width="14" height="14" rx="2" class="tl-x"/>
<text x="110" y="120" class="tl-p" text-anchor="end">1010039 · Bali</text>
<rect x="340" y="109" width="14" height="14" rx="2" class="tl-x"/>
<rect x="357" y="109" width="14" height="14" rx="2" class="tl-x"/>
<rect x="374" y="109" width="14" height="14" rx="2" class="tl-x"/>
<rect x="391" y="109" width="14" height="14" rx="2" class="tl-x"/>
<rect x="408" y="109" width="14" height="14" rx="2" class="tl-x"/>
<rect x="425" y="109" width="14" height="14" rx="2" class="tl-x"/>
<rect x="442" y="109" width="14" height="14" rx="2" class="tl-x"/>
<circle cx="466.0" cy="116.0" r="2" class="tl-n"/>
<rect x="476" y="109" width="14" height="14" rx="2" class="tl-x"/>
<rect x="493" y="109" width="14" height="14" rx="2" class="tl-x"/>
<rect x="510" y="109" width="14" height="14" rx="2" class="tl-x"/>
<rect x="527" y="109" width="14" height="14" rx="2" class="tl-x"/>
<rect x="544" y="109" width="14" height="14" rx="2" class="tl-x"/>
<rect x="561" y="109" width="14" height="14" rx="2" class="tl-x"/>
<rect x="578" y="109" width="14" height="14" rx="2" class="tl-x"/>
<rect x="595" y="109" width="14" height="14" rx="2" class="tl-x"/>
<rect x="612" y="109" width="14" height="14" rx="2" class="tl-x"/>
<rect x="629" y="109" width="14" height="14" rx="2" class="tl-x"/>
<rect x="646" y="109" width="14" height="14" rx="2" class="tl-x"/>
<rect x="663" y="109" width="14" height="14" rx="2" class="tl-x"/>
<rect x="680" y="109" width="14" height="14" rx="2" class="tl-x"/>
<rect x="697" y="109" width="14" height="14" rx="2" class="tl-x"/>
<rect x="714" y="109" width="14" height="14" rx="2" class="tl-x"/>
<text x="110" y="137" class="tl-p" text-anchor="end">64388 · Jakarta</text>
<rect x="646" y="126" width="14" height="14" rx="2" class="tl-x"/>
<rect x="663" y="126" width="14" height="14" rx="2" class="tl-x"/>
<rect x="697" y="126" width="14" height="14" rx="2" class="tl-x"/>
<rect x="714" y="126" width="14" height="14" rx="2" class="tl-x"/>
<text x="110" y="154" class="tl-p" text-anchor="end">1006348</text>
<circle cx="126.0" cy="150.0" r="2" class="tl-n"/>
<rect x="136" y="143" width="14" height="14" rx="2" class="tl-g"/>
<rect x="153" y="143" width="14" height="14" rx="2" class="tl-g"/>
<rect x="170" y="143" width="14" height="14" rx="2" class="tl-g"/>
<circle cx="194.0" cy="150.0" r="2" class="tl-n"/>
<rect x="205" y="144" width="12" height="12" rx="2" class="tl-l"/>
<circle cx="228.0" cy="150.0" r="2" class="tl-n"/>
<rect x="239" y="144" width="12" height="12" rx="2" class="tl-l"/>
<rect x="256" y="144" width="12" height="12" rx="2" class="tl-l"/>
<rect x="273" y="144" width="12" height="12" rx="2" class="tl-l"/>
<circle cx="296.0" cy="150.0" r="2" class="tl-n"/>
<text x="110" y="171" class="tl-p" text-anchor="end">1011447 · Jakarta</text>
<circle cx="432.0" cy="167.0" r="2" class="tl-n"/>
<circle cx="449.0" cy="167.0" r="2" class="tl-n"/>
<circle cx="466.0" cy="167.0" r="2" class="tl-n"/>
<circle cx="483.0" cy="167.0" r="2" class="tl-n"/>
<circle cx="500.0" cy="167.0" r="2" class="tl-n"/>
<circle cx="517.0" cy="167.0" r="2" class="tl-n"/>
<line x1="338" y1="18" x2="338" y2="178" class="tl-line"/>
<text x="342" y="18" class="tl-a">21 Jan 2025</text>
<rect x="118" y="190" width="12" height="12" rx="2" class="tl-g"/><text x="136" y="200" class="tl-k">real K-root answered</text>
<rect x="318" y="190" width="12" height="12" rx="2" class="tl-x"/><text x="336" y="200" class="tl-k">Biznet's resolver answered</text>
<rect x="119" y="211" width="10" height="10" rx="2" class="tl-l"/><text x="136" y="220" class="tl-k">other recursive answer, no Biznet name</text>
<circle cx="394" cy="216" r="2" class="tl-n"/><text x="406" y="220" class="tl-k">no UDP answer</text>
</svg>
<figcaption>Biznet probes on RIPE Atlas, K-root <code>hostname.bind</code> over UDP, the 1st of each month. The hollow squares on probe 1006348 in 2024 carry none of Biznet's names and mostly answered in about 1 ms, from inside the owner's network.</figcaption>
</figure>

Before January 2025, Biznet probes that got an answer got the real K-root: 105 of 114
answered samples between July 2017 and January 2025. None of them carries Biznet's names.
Since then, 78 of 81 answered samples were intercepted, on all six Biznet probes that
answered, in Jakarta, Depok, Surabaya and Bali. The resolver has answered to three names,
`noc-dev`, `dns-redirect-2` and `dns-btv-redirect`. Which one a probe sees varies by date
and even by destination. One Surabaya probe got `noc-dev` from K-root and `dns-btv-redirect`
from A-root in the same hour.

Narrowing January 2025 down to every four-minute result gives the switch-on:

| Probe | Area | First intercepted answer, 21 Jan 2025 (WIB) |
|---|---|---|
| [1002497](https://atlas.ripe.net/probes/1002497/) | Depok | 09:17:24 |
| [23473](https://atlas.ripe.net/probes/23473/) | Jakarta | 10:07:22 |
| [33512](https://atlas.ripe.net/probes/33512/) | Jakarta | 10:11:36 |

Two of those probes went back to the real K-root together at 10:43 and were intercepted
again by 10:55. All three went back at 01:23 to 01:25 the next morning and were
intercepted again from 01:45 to 01:47. After that, every answer was intercepted. Separate home lines reverting in the same minute points to a change on Biznet's side,
rolled out in stages from the morning of Tuesday 21 January.

The software changed too. Atlas also asks K-root `version.bind` twice a day. On Biznet
probes it answers `BIND` with the authoritative flag until 20 January 2025, then
`unbound 1.9.4` with `ra` from 23 January 2025, then `unbound 1.19.2` from June 2026. Those
are the [versions Ubuntu ships](https://launchpad.net/ubuntu/+source/unbound) in 20.04 and 24.04, so the change looks like an operating
system upgrade. Both
can be checked in a browser:

- [21 January 2025, three Jakarta-area probes](https://atlas.ripe.net/api/v2/measurements/10301/results/?probe_ids=23473,33512,1002497&start=1737417600&stop=1737507600&format=json)
  (`noc-dev` with `ra` set, alongside genuine `ns1.id-jog.k.ripe.net` before the switch)
- [20 to 24 January 2025, version.bind](https://atlas.ripe.net/api/v2/measurements/10201/results/?probe_ids=23473,33512,1002497,1010039&start=1737331200&stop=1737676800&format=json)
  (`BIND`, then `unbound 1.9.4`)
- [16 December 2026](https://atlas.ripe.net/api/v2/measurements/10301/results/?probe_ids=22272,64388,1010039&start=1797379200&stop=1797382800&format=json)
  (`noc-dev` and `dns-btv-redirect`, all with `ra` set)
- [the same hour over TCP](https://atlas.ripe.net/api/v2/measurements/10101/results/?probe_ids=22272,64388,1010039&start=1797379200&stop=1797382800&format=json)
  (the real root, authoritative, current serial)

The answers are base64 DNS wire format in the `abuf` field. The repo has a decoder.

## Finding 6: other Indonesian ISPs do the same

The same data covers every Indonesian ISP with probes. A recursive answer from K-root's
address is the tell, whatever the resolver calls itself.

| ISP | Probes answering in 2026 | Intercepted | Earliest interception in the data |
|---|---|---|---|
| Biznet (AS17451) | 5 | 5 | 21 Jan 2025 |
| Link Net / First Media (AS23700) | 5 | 4 | Oct 2019 |
| Telkom (AS7713, AS17974) | 6 | 4 | Sept 2014 |
| Telkomsel (AS23693) | 2 | 2 | Aug 2025 |
| XL Axiata mobile (AS24203) | 1 | 1 | Feb 2022 |
| Indosat (AS4761) | 4 | 0 | none |
| MyRepublic (AS63859) | 4 | 0 | 2017 to May 2025, then none |
| CBN, CBN Broadband, GMedia, TMD, Bali Fiber, Biznet Gio | 18 | 0 | none in 2026 |

Telkom, Link Net, Telkomsel and XL answer the probes' CHAOS queries with REFUSED, which
hides their software. Biznet's resolver is the only one in the set that names itself today.
Probe counts are small, and a probe owner's router can interfere, so I count a probe
as intercepted by its ISP only when the answer takes 2 ms or more.

## Finding 7: it changes the answers

Interception would matter less if the interceptor were a faithful copy of the resolver
you chose. It is not. Comparing the same queries over UDP (intercepted) and TCP or DoT
(real):

| | Your resolver (TCP, DoT) | Biznet's interceptor (UDP) |
|---|---|---|
| vimeo.com, pornhub.com, bet365.com, 1xbet.com, stake.com, thepiratebay.org, nyaa.si, 1337x.to | real addresses | 202.169.44.80, Biznet's block page |
| doubleclick.net via AdGuard | 0.0.0.0 | Google's real addresses |
| github.com TTL | 60 | 3588 |
| cloudflare.com TTL (original TTL in its signature: 300) | 300 or less | 3600 |
| DNSSEC `ad` flag on a signed zone | set | never set, even with `+adflag` |
| Non-recursive query (RD=0) | answered | REFUSED |
| EDNS Client Subnet, NSID, unknown EDNS options | passed on or answered | stripped |
| ANY | [RFC 8482](https://www.rfc-editor.org/rfc/rfc8482) HINFO | whatever it has cached |
| HTTPS/SVCB records with `ech=` | TTL 300 | identical bytes, TTL 3600 |

**Blocking.** The block address, 202.169.44.80, runs nginx on port 80 and redirects every request to [`biznetnetworks.com/safesurf`](https://www.biznetnetworks.com/safesurf), which reads "Situs Terlarang / Forbidden Site"
and cites Law 36 of 1999 on Telecommunications, Article 21. It does not listen on 443, so
for an HTTPS site the browser shows "connection refused" and never shows the page.
Biznet's published resolvers, 203.142.72.98 and 182.253.196.238, return the same block
address. pornhub.com's and bet365.com's real addresses are unreachable from my
line, ICMP included, while both answer from Kuala Lumpur. Where on the path they are
dropped I cannot tell, and bet365 restricts some countries itself. I tested seven to nine blocked names, depending on the test, for HTTP Host-header
filtering, TLS SNI filtering and QUIC SNI filtering, with packet captures, and found none. On this line
the blocking I could see is DNS, plus unreachable addresses for two sites.

**Your filtering is gone.** Ad blocking, malware blocking and parental controls offered
by a third-party resolver do nothing for plain DNS on Biznet. The resolver you configured
never sees the query, and nothing tells you.

**TTLs are raised to an hour.** Records with a TTL of 60 come back with 3600. A site that
moves to a new address, or fails over, can stay unreachable for Biznet customers for up to
an hour. That fits unbound's [`cache-min-ttl: 3600`](https://unbound.docs.nlnetlabs.nl/), though I have not seen the config. For signed
records it also breaks the DNSSEC rules. [RFC 4035 section 5.3.3](https://www.rfc-editor.org/rfc/rfc4035#section-5.3.3) says a validating resolver
must not set a record's TTL above the Original TTL in its signature, and `cloudflare.com`
comes back at 3600 with a signature that says 300.
ECH configs in HTTPS records pass through byte for byte, with the same one-hour floor.

**DNSSEC is validated and hidden.** The interceptor validates signatures, so a broken zone
such as `dnssec-failed.org` returns SERVFAIL. It never sets the AD bit, even when asked
with `+adflag`, while Google, Cloudflare and Quad9 set it over TCP for the same query. A
stub resolver that checks AD treats every answer as unvalidated. How it handles the CD bit
depends on the query before it. A query on its own is handled as CD asks. With CD it gets
the unvalidated records, and without CD it gets SERVFAIL. A second query for the same name
within about one to two seconds gets the first query's result, whatever its own CD bit
says. Within that window a query without CD received the bogus records 17 times, and a
query with CD received SERVFAIL 35 times. That also explains the SERVFAIL I got with CD
set at 22:14 on the first night, which came two seconds after a query without it. I tested from
one line only, so whether one customer's CD query can hand bogus data to another is open.

**Self-hosted recursive resolvers get nothing over UDP.** A recursive resolver running at
home, such as unbound or a Pi-hole in recursive mode, sends non-recursive queries to
authoritative servers. The interceptor refuses all of them, and RIPE Atlas shows the same
REFUSED for the root zone's SOA from Biznet probes. Resolvers retry over TCP when an answer is truncated ([RFC 7766](https://www.rfc-editor.org/rfc/rfc7766)), not when it is refused, so I would expect one to mark every server
as broken and fail unless it is set to use TCP upstream. I did not run one to confirm it.

**The location hint is stripped.** Resolvers that send EDNS Client Subnet, such as
Google and OpenDNS, pass on the /24 of my line's public NAT address so CDNs can pick nearby servers. The interceptor removes
ECS, so for people who chose those resolvers, CDNs see a Biznet data centre instead.
Cloudflare and Quad9 do not send ECS, so their users lose nothing here.

Some things it leaves alone. Nonexistent names come back as NXDOMAIN, with no search or
ad page. No DNS or VPN provider's website is blocked by name. When an answer is larger than
1232 bytes, the interceptor returns an empty answer with the TC flag, and the client's TCP
retry reaches the real resolver, so large answers escape. Traffic to Biznet's
published resolvers is not intercepted.

## Recommendations

**If you are on Biznet or another Indonesian ISP**, check your line:

```
curl -sO https://raw.githubusercontent.com/snehankekre/biznet-dns/main/check.sh
sh check.sh
```

Or by hand, with nothing but `dig`:

```
dig +short CH TXT id.server @1.1.1.1        # anything but a Cloudflare colo code means interception
dig +short example.com @192.0.2.1           # any answer at all means interception
dig example.com @198.41.0.4 | grep flags    # "ra" from a root server means interception
```

Then move to encrypted DNS. DoT and DoH to Cloudflare, Google, Quad9 and NextDNS work from
Biznet, DoQ worked to AdGuard and NextDNS, and AdGuard DoT worked for the hour I watched
it. Browsers can use DoH by themselves, and Android's Private DNS setting uses DoT. On a
router, configure more than one encrypted provider. My Asus now runs Strict DoT to both
Cloudflare (1.1.1.1, 1.0.0.1) and Quad9 (9.9.9.9, 149.112.112.112). Its stubby config,
logged in the repo, lists TLS as the only transport, with certificate checks required. If
one provider's port 853 fails it uses the other, and it never falls back to plain DNS that
Biznet would answer. Biznet says it is developing a way to block DoT and DoH, so this may
stop working. If you run your own recursive resolver, send its upstream queries
over TCP or forward them over DoT.

**If you run a public resolver**, your plain-DNS users on these networks are not reaching
you. Only your encrypted endpoints work for them, and nothing tells them otherwise.

**If you run Biznet's network**, three changes would reduce the harm without touching the
blocklist. Say publicly that UDP port 53 is intercepted, what is filtered, and on what
legal basis. Keep TTLs within what record owners and RFC 4035 allow, and set the AD flag on
answers the resolver has validated. Stop refusing non-recursive queries, so that customers'
own resolvers keep working.

## Right of reply

I asked Biznet for comment on 18 December 2026, by email to its corporate communications
and network operations teams, and requested a reply by 24 December. Its Corporate
Communication team replied on the afternoon of 24 December and answered all six questions. The questions, as
Biznet restated them, and its answers are quoted in full.

> **1. Does Biznet intercept DNS traffic on UDP port 53 for all customers, and is this an intentional policy?**
>
> Yes, this policy is intentionally implemented and applies to all Biznet customers.
>
> **2. Which government regulations or instructions require this policy?**
>
> In Indonesia, several government regulations require Internet Service Providers (ISPs), including Biznet, to implement such policies. One of the legal references is Article 21 of Law No. 36 of 1999 on Telecommunications, which stipulates that telecommunications operators are prohibited from conducting business activities that are contrary to the public interest, morality, security, or public order. In addition, the following regulations also serve as relevant regulatory references:
>
> - Law No. 11 of 2008 on Electronic Information and Transactions (ITE Law), as amended by Law No. 19 of 2016 and Law No. 1 of 2024
> - Government Regulation No. 71 of 2019 on the Implementation of Electronic Systems and Transactions (PSTE), and Minister of Communication and Informatics Regulation No. 5 of 2020 on Private Electronic System Operators
> - Minister of Communication and Informatics Regulation No. 10 of 2021
> - Minister of Communication and Digital Affairs Regulation No. 5 of 2025 on Public Electronic System Operators
>
> **3. Are customers' DNS queries logged or stored? If so, how long is the data retained, and is it shared with any third parties?**
>
> No, we do not retain or store customers' DNS query data. Accordingly, this data is not shared with any third parties.
>
> **4. Why was the TTL value increased to 3,600 seconds, and why are non-recursive queries rejected? Both measures affect customers operating their own DNS resolvers.**
>
> These measures are implemented to help reduce the workload on DNS resolvers. Customers subscribed to Biznet Dedicated Internet who operate their own DNS resolvers may register their resolvers with Biznet by submitting an official request letter from their respective companies to the Biznet team.
>
> **5. Does Biznet block or restrict encrypted DNS (DNS-over-TLS or DNS-over-HTTPS) for specific service providers?**
>
> The blocking mechanism for DNS-over-TLS (DoT) and DNS-over-HTTPS (DoH) is currently under development.
>
> **6. Does Biznet plan to communicate this policy to customers, for example, through its official website?**
>
> Biznet has made information regarding this policy available through its official website at [www.biznetnetworks.com/safesurf](https://www.biznetnetworks.com/safesurf). Customers attempting to access websites that are blocked by Biznet will be automatically redirected to the Biznet Safe Surf page for further information.

Compared with what I measured and could check:

**Scope.** My evidence was one home line and the RIPE Atlas probes in four cities. Biznet
says the policy covers every customer.

**Legal basis.** I searched the laws and regulations Biznet cites for "DNS" and "port 53" and
found neither term. Article 18 of [Regulation 5 of 2020](https://jdih.komdigi.go.id/produk_hukum/view/id/759/t/peraturan+menteri+komunikasi+dan+informatika+nomor+5+tahun+2020)
requires ISPs to block what the minister orders, by the method the minister sets. Biznet's
reply does not cite an order that sets port 53 redirection as the method. I later found
[a letter from 2015](#the-2015-ministry-letter) that orders DNS redirection.

**Logging.** I cannot check this answer from outside Biznet's network.

**TTLs and refused queries.** The exemption Biznet describes is for Dedicated Internet
customers with a company letter. It mentions none for home customers.

**Encrypted DNS.** DoT and DoH to Cloudflare, Google, Quad9 and NextDNS worked from my line
on 17 December. Biznet gives no date for the blocking and does not say which providers it
will cover.

**Telling customers.** I read the Safe Surf page on 25 December. It says a site is blocked
and cites Article 21. It does not mention DNS. Customers who open a blocked HTTPS site see a
connection error and never reach the page (Finding 7).

### The 2015 ministry letter

On 26 December 2026 I found a ministry order to redirect DNS. It is letter
283/KOMINFO/AI.02.02/03/2015, dated 31 March 2015 and issued by the communications minister at
the time, Rudiantara. It is addressed to the chief executives of network operators, and its
subject is "Penyiapan Penerapan DNS Nasional" (preparing to implement the National DNS). A photo
of it ran in a [Hybrid article](https://hybrid.co.id/post/dns-nasional/) on 8 May 2015.
[Detik](https://inet.detik.com/law-and-policy/d-2909489/ini-aturan-main-dns-nasional-ala-kominfo)
printed the same six points that day, and the ministry
[reposted an article with them](https://web.archive.org/web/20171123170219/https://www.kominfo.go.id/content/detail/4991/kominfo-finalisasi-dns-nasional/0/sorotan_media)
on its website.

![Photo of a letter on a computer screen, with the letterhead of Indonesia's Minister of Communication and Informatics. It is dated Jakarta, 31 March 2015, numbered 283/KOMINFO/AI.02.02/03/2015, and lists six numbered points about the National DNS above the minister's name and a round stamp.](/posts/biznet-dns-interception/kominfo-letter-283-2015.jpg)

_The letter, as published by [Hybrid](https://hybrid.co.id/post/dns-nasional/) in May 2015._

Point 3 orders the redirection:

> Penyelenggara Jaringan wajib melakukan _redirection_ seluruh _traffic_ DNS dari pengguna akhir internet (pelanggan) menuju DNS Nasional.

In English, "Network operators must redirect all DNS traffic from internet end users (customers)
to the National DNS." Points 1 and 2 make the DNS of TRUST+Positif, the ministry's blocklist, the
National DNS and tell operators to synchronise their resolvers with it. Point 4 sets a deadline
of 31 May 2015. Point 5 extends the redirection to ISPs that use another operator's network. The
chairman of the ISP association APJII
[objected to points 3 and 5](https://inet.detik.com/law-and-policy/d-2909671/ketua-apjii-dns-nasional-sulit-diterapkan)
and asked for synchronisation without redirection.

The letter supports Biznet's answer that the government requires this. I could not settle four
questions about it:

- **Whether it still applies.** I found no later order that repeats or withdraws it, and Biznet did not cite it.
- **Whether Biznet received it.** The list of recipients was an attachment, and the photo does not show it.
- **Why Biznet started in January 2025.** That is almost ten years after the deadline. Most Biznet probe samples from July 2017 until then reached the real K-root ([Finding 5](#finding-5-it-began-on-21-january-2025-across-biznet)).
- **Whether it covers everything Biznet does.** The letter says to send queries to the National DNS, and Biznet answers them from resolvers in its network. The photographed page does not mention port 53, forged source addresses, TTLs or DNSSEC.

Biznet had restricted outside resolvers before. In October 2014 its president director
[told CNN Indonesia](https://www.cnnindonesia.com/teknologi/20141008125322-192-5719/pengguna-internet-dilarang-pakai-dns-google)
that the company had received an order and had blocked Google's DNS. The ministry
[said on 9 October 2014](https://web.archive.org/web/20170518054415/https://kominfo.go.id/content/detail/4199/siaran-pers-no59pihkominfo102014-tentang-penjelasan-kementerian-kominfo-terkait-internet-service-provider-isp-blokir-google-publik-domain-name-system-dns/0/siaran_pers)
that it had never asked ISPs to block any particular DNS server.

### Follow-up questions

On 25 December 2026 I thanked Biznet, sent the same two teams a link to the section above, and
asked six more questions. The first four are about its answers. The last two are technical
points for the network operations team. I asked for a reply by 4 January 2027 and will add it
here. The questions are quoted as I sent them.

> **1.** Which regulation or ministry order sets port 53 redirection as the method? I searched the laws and regulations you listed for "DNS" and "port 53" and found neither. Article 18 of Regulation No. 5 of 2020 says ISPs must block using the method the Minister sets. A document number or a link would be very helpful.
>
> **2.** When do you expect the blocking of DNS-over-TLS and DNS-over-HTTPS to start? Will it cover all providers or only some, and is it required by a regulation? Will customers be told beforehand?
>
> **3.** Can Biznet Home customers register their own DNS resolver, or is that only for Dedicated Internet customers?
>
> **4.** Would Biznet consider adding a short explanation of the DNS redirection to the Safe Surf page? When I read it on 25 December, it explained why a site is blocked but did not mention DNS.
>
> **5.** Records signed with DNSSEC are also returned with a TTL of 3600 seconds. For example, cloudflare.com is signed with an original TTL of 300, and RFC 4035 section 5.3.3 does not allow a higher value. Could signed records keep their original limit?
>
> **6.** When two queries for the same name arrive within about two seconds, the second one gets the result of the first, even if only one of them has the CD (checking disabled) flag set. A normal query can then receive records that failed DNSSEC validation. I saw this with dnssec-failed.org, a test domain with broken signatures, and only from one connection. Could you check whether one customer's query can affect another customer's answer? I am happy to send the commands and logs.

I sent question 1 before I found [the 2015 letter](#the-2015-ministry-letter). An answer would
show whether Biznet relies on that letter or on a later order. Questions 2 and 3 decide what a home
customer can do about the interception. Encrypted DNS is the workaround I recommend above, and
the exemption Biznet described needs a company letter. Questions 5 and 6 come from Finding 7.
I can only test from one line, so Biznet is better placed to check whether the CD behaviour
crosses from one customer to another.

## Updates

**18 December 2026, evening.** I reran the tests after emailing Biznet. Nothing had
changed. It was the same `dns-btv-redirect` front end, with one IP TTL and one IP ID
counter, no AD bit and the one-hour TTL floor, and TCP and DoT still reached the real
resolvers. The rerun
corrected two passages. The CD paragraph in Finding 7 said the behaviour changed during
the night and that a CD query exposes bogus data to everyone, and it now describes the
timing effect I measured and leaves the cross-customer question open. The hop paragraph
in Finding 3 no longer claims two fixed routes. Answers of 1237 to 3739 bytes were
truncated every time even with a 4096-byte client buffer, 69 of 99 destinations across
56 /8s were intercepted, and only UDP port 53 is caught. These are tests T38 to T50 in
the repo's round 3. I also found that the line sits behind carrier-grade NAT, so the post
now calls 112.78.x.x my line's public NAT address. No finding depends on the difference.

**25 December 2026.** Biznet replied on 24 December. Its answers are quoted in full under
[Right of reply](#right-of-reply), and I added its confirmation and its plans for encrypted
DNS to the key findings and recommendations. The measurements are unchanged.

**26 December 2026.** I added the six questions I sent Biznet on 25 December, under
[Follow-up questions](#follow-up-questions). I also corrected the sentence on when Biznet
replied, which could be read as 18 December. The reply came on 24 December. I also
found [the 2015 ministry letter](#the-2015-ministry-letter) that orders DNS redirection. The post
had said I could not find the text of such a rule, and I changed that passage, the key findings
and the notes on Biznet's legal basis.

## Limitations

Everything here comes from one Biznet Home line in Denpasar on the night of 17 December
2026, a rerun on the evening of 18 December, plus public RIPE Atlas data from 518 Indonesian probes. The Atlas sample for Biznet
after the switch is small, seven probes with three active today, though they span four
cities. Atlas samples here are one hour a month, except January 2025, which I examined
result by result. I did not test IPv6, which my line does not have, or source ports below
1024. The canary rules out replays that reach an authoritative server within about an hour,
and nothing more. The meaning of `noc-dev`, `dns-redirect-2` and `dns-btv-redirect`, and how
many machines sit behind them, is unknown.

### The AdGuard outage

The outage that started this remains unexplained. Between 22:15 and 22:19, port 853 on all five
AdGuard addresses I tried failed from both the laptop and the router, while port 443 on
the same addresses worked. In the same minutes, through Mullvad's relay in Kuala Lumpur,
AdGuard DoT worked and returned 0.0.0.0 for `doubleclick.net`, so AdGuard was up. From
22:20 both ports became slow, and by 22:29 everything connected in 34 ms.

I then sampled four AdGuard addresses on 853 and 443 every two minutes for an hour, from the
laptop and the router at once. All 248 connections from each succeeded, AdGuard DoT
returned filtered answers 31 times out of 31, and DoQ to AdGuard worked as well. Whatever
broke AdGuard DoT that evening, I cannot reproduce it, and I cannot show it was deliberate.
The router also auto-updated its firmware and rebooted at 21:33, half an hour after the
outage began, which is a confound I cannot untangle. During the failures, SYNs went
unanswered or were reset by something at AdGuard's distance. No reset carried the
interceptor's TTL, and nothing reacted to the TLS server name. A Strict configuration with
a single encrypted provider has no way round a failure like that, so my house lost DNS
entirely.

Two other dead ends are probably not Biznet. ControlD refuses port 853 on its bare
anycast addresses from Kuala Lumpur too. Mullvad's public DNS, 194.242.2.2, is unreachable
from my line on every port, and traceroutes loop between two Biznet routers (202.169.59.77
and .78). It also failed from Kuala Lumpur, so I leave that one open.

## Data and code

The repo has every test numbered, with the exact command, timestamp and raw output, the
packet capture text, the canary log, the Atlas fetch and classification scripts, and a
"not proven" list for each round:
[github.com/snehankekre/biznet-dns](https://github.com/snehankekre/biznet-dns).
