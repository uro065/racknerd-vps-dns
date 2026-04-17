# RackNerd VPS DNS: Complete Migration Guide, rDNS Setup & Free Nameserver Options

So you've landed on a RackNerd VPS — or you're seriously thinking about it — and somewhere in the setup process you hit the wall that everyone hits: DNS.

It shouldn't be complicated. In theory, it's three letters and a record type. In practice, you're staring at your domain registrar's control panel at 11pm wondering why your site still isn't resolving, and whether "propagation" is just a word hosting companies invented to avoid answering support tickets.

This guide cuts through all of that. Whether you're switching from another host, setting up DNS fresh on a new RackNerd VPS, or just trying to understand how rDNS works on the SolusVM control panel, here's everything in one place — step by step.

---

## Why DNS on a VPS Is Different From Shared Hosting

When you're on shared hosting, DNS is basically someone else's problem. The host gives you nameservers, you point your domain there, done.

A VPS is different. You have a raw IP address, full root access, and nobody holding your hand. You can either:

- **Use a third-party DNS service** (Cloudflare, HE Free DNS, etc.) that points to your VPS IP
- **Run your own DNS server** directly on the VPS
- **Use your domain registrar's DNS** and just add an A record pointing to your IP

Each approach has tradeoffs, and most people end up on a hybrid — which is exactly the confusion this guide is here to resolve.

---

## Before You Switch: What You Actually Need to Know

Before migrating your DNS to point at a RackNerd VPS, nail down these three things:

**1. Your VPS IP address**
RackNerd sends this in the activation email the moment your VPS is provisioned (and it's instant — KVM VPS orders are live within seconds of completing checkout). If you've lost the email, it's visible in the SolusVM/NerdVM control panel.

**2. Your domain registrar's DNS management panel**
Every registrar calls it something slightly different — "DNS Management," "Zone Editor," "Manage Domain." Find it before you start.

**3. Your current TTL values**
If you're migrating from another host, set your TTL to a low value (like 300 seconds) *before* you make changes. This makes propagation faster when you cut over. Forgot to do this? Your new records might take up to 48 hours to fully propagate globally.

---

## Step 1: Choosing Your DNS Strategy on RackNerd VPS

This is the fork in the road most people don't realize exists.

### Option A: Third-Party DNS Service (Recommended for Most Users)

Point your domain's nameservers to a service like Cloudflare, HE Free DNS (`dns.he.net`), or Afraid FreeDNS (`freedns.afraid.org`). Then within that service, create an A record pointing your domain to your RackNerd VPS IP.

**Why this works well:** You get multiple points of presence for DNS resolution worldwide, faster lookup times, and you don't have to worry about your DNS going down if something goes wrong on your VPS. Cloudflare adds the bonus of DDoS protection and caching on top.

This is exactly what RackNerd's own knowledgebase recommends as the primary approach.

### Option B: Your Registrar's Built-In DNS

Log into your domain registrar, find DNS management, and add an A record:

- **Name/Host:** Leave blank (or `@` for root domain), or enter `www` for a subdomain
- **Value/Target:** Your RackNerd VPS IP address
- **TTL:** 300–3600 seconds depending on how stable your setup is

This is the simplest approach if you just want your domain to resolve to your VPS without additional services in the mix.

### Option C: Run Your Own DNS Server on the VPS

This involves installing something like BIND, PowerDNS, or NSD on your RackNerd VPS and registering "child nameservers" (`ns1.yourdomain.com`, `ns2.yourdomain.com`) with your registrar pointing to your VPS IP.

This gives you maximum control but is overkill for most setups. It also means your DNS goes down if your VPS goes down — which is why Option A is usually smarter.

👉 [Get a RackNerd VPS and start configuring your DNS](https://my.racknerd.com/aff.php?aff=16470)

---

## Step 2: Setting Up DNS Records — The Practical Walk-Through

Here's what the actual process looks like once you've picked your approach:

### Setting an A Record (Domain → VPS IP)

1. Log into your domain registrar or DNS service control panel
2. Navigate to DNS Management / Zone Editor
3. Add a new A Record:
   - **Host:** `@` (for root domain) or `www`
   - **Points to:** Your RackNerd VPS IP (e.g., `198.x.x.x`)
   - **TTL:** 300 to start, raise it later
4. Save changes
5. Wait for propagation — anywhere from minutes to 24–48 hours

To verify: use `nslookup yourdomain.com` from the command line, or check via `dnschecker.org` to see global propagation status.

### Setting Up a Subdomain

Same process as above, but in the **Host** field, enter the subdomain name (e.g., `app` for `app.yourdomain.com`).

---

## Step 3: Configuring rDNS on Your RackNerd VPS

This one trips people up because it's not obvious where to do it.

**rDNS (reverse DNS)** maps your IP address back to a hostname — so instead of an email showing as coming from `198.52.x.x`, it resolves to `mail.yourdomain.com`. This matters a lot for email deliverability and is often required for mail servers.

On RackNerd, rDNS is managed through the **SolusVM control panel** (also called NerdVM):

1. Log into your RackNerd client area
2. Navigate to your active VPS service
3. Click "Manage" to open the VPS control panel
4. Look for the **rDNS** or **Reverse DNS** option
5. Enter the hostname you want your IP to resolve to (e.g., `mail.yourdomain.com`)
6. Save and allow some time for propagation

RackNerd's control panel video tutorial covers this feature explicitly — it's one of the things built directly into the SolusVM panel alongside reboots, reinstalls, VNC access, and root password resets.

---

## Step 4: Migrating Your DNS From Another Host

This is where people make the most mistakes. The sequence matters.

**The Wrong Way (causes downtime):**
1. Cancel old hosting immediately
2. Try to point DNS to new server
3. Panic when site goes down

**The Right Way:**
1. Set up your content/application on the RackNerd VPS first — don't touch DNS yet
2. Verify everything works by accessing your VPS via its direct IP
3. *Then* update your DNS records to point to the new IP
4. Wait for propagation (monitor with dnschecker.org)
5. Only after confirming global propagation — close or let the old hosting expire

For Apache or OpenLiteSpeed setups, you'll also need to configure a **virtual host** that tells your web server which domain maps to which document root. The DNS change tells the internet where to find your server; the virtual host config tells the server what to serve when requests arrive.

---

## Step 5: Common DNS Issues on RackNerd VPS (and Fixes)

**Site not resolving after 48 hours:**
- Double-check your A record is saved correctly (missing the trailing dot or wrong IP is common)
- Flush your local DNS cache: `ipconfig /flushdns` on Windows, `sudo dscacheutil -flushcache` on macOS
- Try a different DNS server (use 8.8.8.8 temporarily) to rule out local caching

**Email not being received:**
- Make sure you have an MX record pointing to your mail server
- Set up rDNS via the SolusVM panel (see Step 3)
- Check SPF, DKIM, and DMARC records if deliverability is the issue

**rDNS not updating:**
- Give it 24–48 hours after setting it in the SolusVM panel
- Verify with: `dig -x YOUR_VPS_IP`

**"NXDOMAIN" error:**
- Your domain isn't resolving at all — usually means the A record wasn't saved, or you're looking at cached old data

---

## RackNerd KVM VPS Plans — Full Comparison

Here's the complete current lineup. The New Year promotional pricing is still available through the site:

| Plan | vCPU | RAM | SSD Storage | Bandwidth | Price | Order |
|------|------|-----|-------------|-----------|-------|-------|
| Starter | 1 Core | 1 GB | 24 GB SSD | 2,000 GB | $11.29/yr |  [Order Now](https://my.racknerd.com/cart.php?a=add&pid=903&aff=16470) |
| Basic | 1 Core | 2 GB | 40 GB SSD | 3,500 GB | $18.29/yr |  [Order Now](https://my.racknerd.com/cart.php?a=add&pid=904&aff=16470) |
| Popular ⭐ | 2 Cores | 3.5 GB | 65 GB SSD | 7,000 GB | $32.49/yr |  [Order Now](https://my.racknerd.com/cart.php?a=add&pid=905&aff=16470) |
| Standard | 3 Cores | 4 GB | 105 GB SSD | 9,000 GB | $43.88/yr |  [Order Now](https://my.racknerd.com/cart.php?a=add&pid=906&aff=16470) |
| Pro | 4 Cores | 6 GB | 140 GB SSD | 12,000 GB | $59.99/yr |  [Order Now](https://my.racknerd.com/cart.php?a=add&pid=907&aff=16470) |
| Standard Monthly | 2 Cores | 1 GB | 50 GB SSD | 1 TB | $17.99/mo |  [Order Now](https://my.racknerd.com/cart.php?a=add&pid=20&aff=16470) |
| Plus Monthly | 3 Cores | 2 GB | 75 GB SSD | 2 TB | $20.59/mo |  [Order Now](https://my.racknerd.com/cart.php?a=add&pid=21&aff=16470) |
| Business Monthly | 4 Cores | 4 GB | 130 GB SSD | 3 TB | $24.59/mo |  [Order Now](https://my.racknerd.com/cart.php?a=add&pid=22&aff=16470) |
| Power Monthly | 5 Cores | 6 GB | 170 GB SSD | 4 TB | $27.59/mo |  [Order Now](https://my.racknerd.com/cart.php?a=add&pid=23&aff=16470) |
| Max Monthly | 6 Cores | 8 GB | 220 GB SSD | 5 TB | $36.59/mo |  [Order Now](https://my.racknerd.com/cart.php?a=add&pid=24&aff=16470) |
| Ultra Monthly | 7 Cores | 12 GB | 300 GB SSD | 6 TB | $55.99/mo |  [Order Now](https://my.racknerd.com/cart.php?a=add&pid=25&aff=16470) |

All plans include: 1 Gbps network port, KVM virtualization, SolusVM control panel with rDNS management, full root access, 1 dedicated IPv4, free Clientexec license, and instant deployment across 21 datacenter locations worldwide.

**Available promo codes:**
- `INTENSEINVESTOR` — 30% recurring discount on KVM VPS (applies to monthly and yearly)
- `DRWOOKIEE` — 30% recurring discount on VPS plans
- `15OFFDEDI` — 15% off dedicated servers, lifetime discount

---

## After Migration: Optimizing Your RackNerd VPS DNS Setup

Once everything is pointing where it should be, a few optimizations worth doing:

**Put Cloudflare in front of it.** Even if you're running your own apps on the VPS, putting Cloudflare as the DNS layer gives you DDoS mitigation, SSL termination, and global caching with zero extra cost. Your VPS IP stays hidden behind Cloudflare's proxies.

**Set sensible TTLs.** Once your setup is stable and you're not expecting to change IPs, bump your TTL to 3600 (1 hour) or even 86400 (24 hours). This reduces DNS lookup time for visitors.

**Don't neglect PTR records.** If you're running a mail server on your RackNerd VPS, set the rDNS/PTR record through the SolusVM panel. Many mail providers will flat-out reject email from IPs without valid rDNS. Takes 30 seconds in the panel, saves hours of mail deliverability debugging.

**IPv6 availability:** RackNerd offers up to 100 free IPv6 addresses on request in their Los Angeles and France locations. If you need IPv6, open a support ticket after ordering and they'll provision them.

---

## Wrapping Up

DNS on a RackNerd VPS isn't complicated once you know the sequence: get your IP, choose your DNS strategy (third-party service is usually smartest), set your A records, configure rDNS through SolusVM if you need it, and wait out propagation.

The control panel makes rDNS setup genuinely easy — it's one of the built-in features alongside reboots, reinstalls, and VNC access. And the pricing makes it hard to argue with running your infrastructure here: $11.29/year for a 1 GB KVM VPS is real money, not a bait-and-switch first-month discount.

If you're switching from another host, follow the migration sequence (set up first, cut DNS over second, close old hosting last) and you'll avoid the 2am "why is my site down" moment that gets everyone at some point.

👉 [Start your RackNerd VPS and set up DNS today](https://my.racknerd.com/aff.php?aff=16470)
