# 7 days to die dedicated server rental: 7d2d.net plans, real costs, crossplay limits and how to choose without regretting your renewal

If you want a server built specifically around **7 Days to Die**, rather than a generic game panel with a few 7D2D settings added, 7d2d.net is a strong contender. Its clearest advantage is the combination of a 7D2D-specific control panel, planned world sizes, overhaul support and world imports. Its middle plan, **M**, costs **$9.99/month** and is the one I would start by evaluating for a typical group of friends.

You can check the live prices and open checkout here:

[👉 Compare 7d2d.net’s current plans and start a server](https://7d2d.net?fpr=li-878011)

I earn a commission if you buy through links to 7d2d.net in this article. That also gives me a reason to be blunt about the limitations: crossplay severely restricts mods and player count, the 48-hour refund is not a full free trial, and you should not choose a plan merely by its advertised maximum player count.

Prices and terms below were checked against 7d2d.net’s official pages on **December 24, 2026**.

## 7d2d.net plans and prices

All four plans are subscription-based and renew monthly unless cancelled. Player counts and RWG limits below are the use cases and recommended envelopes published by 7d2d.net, not guarantees that a heavily modded server will run well at maximum capacity.

| Plan | Price and billing | Who it suits | World, mods and file access | Open plan |
| --- | --- | --- | --- | --- |
| **S** | Monthly subscription; live price is shown on the current plans/checkout page | Around **8 players**, primarily vanilla; RWG generation up to **6K** | The entry vanilla-focused tier. The pre-sales material does not list it among the M/L/XL tiers advertising FTP and daily backups | [ Check the live S price](https://7d2d.net?fpr=li-878011) |
| **M** | **$9.99/month** | Officially presented for **5–16 players**; modlets; RWG up to **10K** | FTP and save imports, daily backups, one-click Darkness Falls/War3zuk installation advertised for the paid feature set on M/L/XL | [ Open M at $9.99/month](https://7d2d.net?fpr=li-878011) |
| **L** | Monthly subscription; check the live plans page for the current price | Around **32 players**; heavier modpacks; RWG up to **12K** | Compatible imported worlds, FTP and daily backups; intended for larger communities and heavier packs than M | [ Check the live L price](https://7d2d.net?fpr=li-878011) |
| **XL** | Monthly subscription; check the live plans page for the current price | Up to **64 players**; the largest overhaul packs; RWG up to **16K** | Compatible larger world imports; explicitly positioned for very heavy overhauls such as Undead Legacy and War3zuk, with FTP and daily backups | [ Check the live XL price](https://7d2d.net?fpr=li-878011) |

The official material available for verification gives the exact public monthly price for **M**, but not numeric prices for S, L and XL. I have therefore left those for the live plans page rather than estimating them. Before paying, confirm three things on that page: the recurring monthly figure, the currency, and the final gross amount after any applicable VAT.

The official checkout description says pricing is shown upfront, gross, with VAT included where applicable. Subscriptions continue to renew until you cancel them under **Manage → Cancel Subscription**.

### Which plan I would pick

**M is the sensible default for most groups.** At $9.99/month, you are not paying for the largest-plan envelope just to get FTP, save uploads and a 10K RWG ceiling. It also covers modlets, which is a much broader category than “vanilla only,” without committing you to the infrastructure expectations of a public overhaul server.

Move to **L** when you already know the pack, world and population justify it. Thirty-two slots with a heavy modpack is not equivalent to thirty-two slots in vanilla. Horde nights, player-built bases, map changes and AI calculations all compete for the same server resources.

Choose **XL** for a specific reason, such as Undead Legacy, War3zuk, a large established save or a genuinely large community. It is poor value if the only feature you intend to use is a higher number in `ServerMaxPlayerCount`.

For a small vanilla group, **S may be enough**, but compare its live price with M. If the difference is modest, paying more for FTP, save imports and the larger upgrade path can be worthwhile. That comparison is only possible once you see S’s current checkout price.

## The refund and renewal terms to read before ordering

New purchases carry a **48-hour refund window**, described elsewhere on the site as a two-day window. Two deductions surprise people:

- Stripe or PayPal processing fees are **not refunded**.
- Refunds can be denied for violations of the Terms.

So the refund is a short compatibility guarantee, not a way to test a server casually for a weekend. Automatic renewal also remains in place until you cancel it yourself.

Use those 48 hours productively. On the first day, create or upload the world you actually intend to keep, install your real mod set and have your group join from their usual locations. On the second day, test a restart, a backup and a restore point if your panel workflow requires it. If you are testing crossplay, invite an actual console player rather than assuming that a PC client proves console compatibility.

Keep a copy of your world outside the server as well, especially before switching game branches or installing an overhaul.

## What you get in the control panel

The strongest reason to consider 7d2d.net over a general-purpose host is that its panel is designed around this game’s configuration schema.

You can edit `serverconfig.xml` options without manually editing XML, with value ranges and validation intended to reduce configuration mistakes. It also provides a real-time console, Telnet access, scheduled maintenance and restarts, a file manager, and admin permission controls. Steam and whitelist synchronization are included, while admin levels and bans can be managed from the panel.

For worlds and mods, the file manager handles uploads and ZIP extraction. That matters with 7D2D because uploading an archive and extracting it in the right directory structure is much easier than manually reproducing a nested folder layout over FTP. Backups are versioned, and the panel is built around rolling back when a mod or configuration change goes wrong.

The feature set covers more than initial installation:

- Start, stop, restart and recreate servers, with status messages when reconfiguration is scheduled.
- Upload or download mods and worlds, then restore from the Backups page.
- View live logs, send commands and track entity IDs.
- Manage players, whitelists and admin slots.
- Reveal FTP credentials and Telnet passwords without leaving the panel.
- Schedule restarts, maintenance, backups, reinstalls or other server tasks.

If you like using external administration tools, Telnet is available rather than hidden behind the panel. CSMM-style workflows, scripted administration and custom tooling therefore remain possible. 7d2d.net also advertises MySQL-related general hosting capabilities indirectly through tools integration, but 7 Days to Die itself does **not** need a MySQL database. Do not pay for extra database features merely because another game host bundles them.

## V3.0 configuration: why an old tutorial may not work

**V3.0 “Dead Hot Summer”**, stable on **June 29, 2026**, moved a large group of gameplay settings out of individual XML properties. More than **150 sandbox options** are now involved, replacing roughly 30 settings that previously appeared directly in `serverconfig.xml`.

Difficulty, experience rate, day length, loot abundance and Blood Moon settings are among the areas affected. Old instructions telling you to change a line such as `GameDifficulty` or `BloodMoonFrequency` can therefore be obsolete or incomplete for a current server.

The current workflow is:

1. Build the rules in the game’s Sandbox Options menu, or use a compatible SandboxCode generator.
2. Copy the generated **SandboxCode**.
3. Put it in the `SandboxCode` value in `serverconfig.xml` through your panel or file editor.
4. Restart the server and verify the behavior in game.

Properties concerned with ports, passwords, player slots, world selection and crossplay are still separate server settings. They did not all move into SandboxCode.

A save carried from an older version does not automatically preserve the intent of every former XML setting. Recreate those rules with SandboxCode and test them before inviting everyone back.

7d2d.net’s panel exposes game settings and SandboxCode configuration, and its official material also offers a SandboxCode generator. That is a practical advantage over having to hand-edit XML after every rule change.

## V3.5, experimental branches and updates

7d2d.net’s official hosting page lists support for **7 Days to Die 3.5 and earlier versions**. You can choose stable or experimental builds in the panel, subject to the build having been distributed to its nodes.

Back up the world before changing branches. Some versions require a new save, and rolling a server back to an older executable does not guarantee that a world already saved by a newer build will open cleanly.

This is another area where renting a server saves more than download time. With self-hosting, you must also keep every client on a compatible branch. A server updated to an experimental branch can leave friends on stable unable to join.

## Crossplay: decide whether you need it before buying mods

Crossplay between Steam PC, PlayStation 5 and Xbox Series X|S has worked on dedicated servers since **V2.0 in June 2025**, but the reliable configuration is narrow:

- Enable `ServerAllowCrossplay` by setting it to `true`.
- Keep **Easy Anti-Cheat enabled**.
- Run a **vanilla server** rather than relying on an overhaul or a folder full of mods.
- Expect an **eight-player cap** on a crossplay server. Hosts running crossplay document this as a console-side limitation.
- Keep the world size at **8192 or smaller**; crossplay setup guidance from Host Havoc specifies this limit.

Some hosting guides suggest that carefully chosen server-side modlets may be compatible with console players. Other official setup documentation says that mods in the `Mods` folder block console joins. For a paid community server, the dependable choice is vanilla. Do not buy a large overhaul package and assume you can add console players later without rebuilding the server.

7d2d.net’s panel includes **crossplay-safe templates**, which reduce the chance of enabling crossplay alongside incompatible settings. Still test with an actual PlayStation or Xbox account during your refund window.

A useful way to think about the trade-off is this: crossplay buys platform compatibility, not freedom. A PC-only server can have more slots, EAC disabled where required and major overhauls. A crossplay server is fundamentally an eight-person vanilla environment with specific configuration requirements.

If crossplay is your main reason for renting, check the current plan price and confirm the crossplay settings in the panel before purchase:

[👉 Check 7d2d.net for an eight-player crossplay setup](https://7d2d.net?fpr=li-878011)

## Mods and overhauls: what is officially supported

7d2d.net advertises support for **Darkness Falls, War3zuk, Undead Legacy, Sorcery** and other overhaul packs. Its pre-sales material also advertises one-click Darkness Falls and War3zuk installation on M, L and XL, with daily backups and FTP on those tiers.

For PC-only modded servers, overhauls commonly require **EAC off** and compatible PC clients. Client and server versions must match. Mods containing DLL components are an especially clear case for disabling EAC; do not turn EAC off for a crossplay server and then wonder why consoles cannot connect.

Darkness Falls and similar large overhauls also change the resource calculation. More content, items, AI behavior and world generation work can increase memory and CPU demands. Slots do not capture that load. If you intend to run a major overhaul on a 10K world, judge the server by observed memory use, restart behavior and horde-night performance, not by whether the game accepts a high `ServerMaxPlayerCount`.

The official hosting page describes RAM and disk space as “not limited.” Treat that as a marketing statement about its allocation model, not as a physical promise of infinite memory or storage. The pages verified here do not provide a clean numerical RAM allocation for each S, M, L and XL tier. Use the plan’s published player, RWG and mod use cases when sizing, and watch real usage after installation.

## Locations, latency and moving a server later

Named deployment regions include:

- Canada / US-East
- US-West in Portland
- United Kingdom
- France
- Sydney, Australia

That covers several useful North American, European and Australian routes, but location names alone do not guarantee good ping. The route from a particular ISP matters more than the straight-line distance to a city. Test from the friends’ actual homes, especially if your group spans continents.

You can switch regions later, but **worlds do not transfer automatically**. You would upload the world again through FTP. Plan a maintenance window for that, and keep your own backup so a slow upload does not leave you with only one copy of a valuable save.

Plan upgrades are also a deliberate migration rather than an invisible resource slider. The documented process is to buy the new plan, use **Move Server** to migrate data, then cancel the old plan. Verify the new server and its world before cancelling the old subscription so you do not lose access to the only working copy.

## How 7d2d.net compares on price

Direct comparisons are imperfect because hosts bundle different amounts of memory, storage, CPU priority and support into similarly named slots. Still, looking at official prices helps expose what $9.99 buys and where another model makes more sense.

| Provider and entry example | Official price shown | Where it can be the better fit |
| --- | ---: | --- |
| **7d2d.net M** | **$9.99/month**, 5–16 players, modlets and RWG up to 10K | You want a specialist panel, FTP/imports and a straightforward upgrade path for a private or small modded group |
| **Host Havoc** | **$10/month** for 8 slots | You want one-click installers for named overhauls such as Darkness Falls and are comfortable with its EAC and crossplay rules |
| **GTX Gaming Basic** | **£8.80/month** for 8 slots | You want up to 10GB RAM and 100GB NVMe listed as included, offsite backups, and a 24-hour money-back guarantee |
| **Gravel Host Wooden Club** | **$10.49/month** for 8GB DDR4 RAM and 2 vCores | You prefer a simple RAM-defined package with FTP, scheduled backups and 24/7 Discord support |
| **OuiHeberg Start** | **$6.56/month**, including French VAT; final amount can vary with billing country | You want an inexpensive 8GB server, no commitment and free migration assistance; mods are added manually over SFTP |
| **RespawnHost** | Prepaid from **7.99 €/month** for 4GB, or **6.39 €/month** on a 360-day term; pay-per-use from **0.0383 €/h** | Your group plays only occasionally and benefits from stopping the server to stop usage charges |

These figures are not all tax- or resource-equivalent. GBP, USD and euro prices should not be compared as though exchange rates and VAT do not matter. The longer-term discount at RespawnHost also requires a substantial prepayment: its advertised 6.39 €/month effective rate corresponds to **76.70 € upfront** for 360 days.

Competitors win in clear situations. RespawnHost’s per-second billing can be much cheaper for a group that only switches a server on for horde night and then stops it. OuiHeberg’s low entry price and migration service are attractive if you are comfortable installing mods manually. GTX’s 24-hour refund window and listed RAM allocation may appeal to someone who wants a generous-sounding resource bundle, though you should still test performance within that day. Host Havoc’s named one-click overhaul installers reduce setup work.

7d2d.net is easiest to justify when you care about **7D2D-specific configuration, importing an existing save, managing mod packs and automating maintenance**, rather than finding the absolute lowest entry price.

## Renting versus running your own dedicated server

The official server software is free. The machine, electricity, internet connection and maintenance time are not.

7 Days to Die provides a free headless dedicated server through SteamCMD under **App ID 294420**. A basic self-hosted installation looks like this:

1. Install SteamCMD and download the server with anonymous login:

   text
   steamcmd +login anonymous +app_update 294420 validate +quit
   

2. On Windows, install the **Visual C++ 2022 redistributables** if they are not already present.
3. Edit `serverconfig.xml`, including `ServerName`, `ServerPassword`, `ServerPort`, `ServerMaxPlayerCount`, `GameWorld` or `WorldGenSeed`, and the appropriate SandboxCode.
4. Forward the server ports on your router and firewall. The default server port is **26900**; published configurations use TCP/UDP 26900 and additional UDP ports in the 26901–26903 range, so match the exact ports documented for your server configuration.
5. Put modlets in the server’s `Mods` folder and install matching requirements on every client where needed.
6. Keep it running as a Windows service or inside `screen`/`tmux` on Linux.

A workable starting hardware target from dedicated-server guidance is a fast quad-core CPU around **3.2GHz or higher** and **8–16GB of RAM**, with more headroom for large overhauls. A GPU is not needed. The world lives in memory, and Blood Moon hordes place heavy pressure on the CPU.

Self-hosting makes sense when you already own a suitable always-on machine, enjoy administering it and want complete control. It is less attractive when you would run the server on your gaming PC. Doing that can double the practical memory pressure and makes your game session dependent on the same machine staying awake and stable.

With self-hosting, you are also responsible for SteamCMD updates, branch compatibility, backups, crash recovery and DDoS exposure. Managed rental removes those jobs from your household to-do list, but it does not remove the need to understand crossplay, EAC or save compatibility.

For reference, managed pricing commonly starts around **$6–$10/month** for modest servers, while large overhaul configurations can cost much more. WinterNode, for example, lists 3GB at **$5.97/month** and its recommended 6GB tier at **$11.94/month**, with 48-hour refunds rather than a free trial. That illustrates why a very cheap headline plan and a comfortable modded setup are often different purchases.

## A practical buying checklist

Before clicking checkout, be able to answer these questions:

- **How many people will actually be online together?** Use peak concurrent players, not the size of your Discord server.
- **Vanilla, modlets or overhaul?** This decision affects CPU and RAM needs far more than a small increase in slots.
- **PC-only or crossplay?** Crossplay means EAC on, an eight-player limit and a much safer vanilla setup.
- **New world or existing save?** M and above are the relevant tiers to examine for FTP and imports.
- **Which map size?** Smaller is easier on memory. Standard generated sizes commonly used in configuration are **6144, 8192 and 10240**.
- **Which region gives your group the best route?** A location nearby on a map can still have poor routing for one player’s ISP.
- **Do you need automatic daily backups and FTP?** If so, focus on M/L/XL rather than assuming S includes the same features.
- **Have you budgeted the recurring price?** The monthly subscription renews until cancelled, and a short promotional term elsewhere should not be confused with the normal renewal rate.

## My recommendation

For a typical PC group that wants modlets, a persistent world and room to grow, **start with 7d2d.net Plan M at $9.99/month**. It has the clearest published balance of price and features: 5–16 players, modlet support, RWG up to 10K, FTP, save imports and daily backups. The specialized panel is more valuable here than another vague promise of “high performance.”

Choose **S** only after comparing its live price with M and confirming that vanilla use and a roughly 6K RWG envelope are genuinely enough. Choose **L or XL** for an established community or a named heavy overhaul, not because bigger numbers feel safer.

For crossplay, keep expectations modest: eight players, EAC on, vanilla configuration and a world size no larger than 8192. For occasional three-hour game nights, a pay-per-use competitor may be cheaper. For a 24/7 world you do not want to babysit, 7d2d.net’s M tier is the place I would begin.

[👉 Open 7d2d.net’s live plans, confirm your recurring price and deploy](https://7d2d.net?fpr=li-878011)
