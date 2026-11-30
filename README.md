# REACH

The website for REACH, a Solana launchpad where a share of each coin's trading fees pays for that coin's ads on the biggest social platforms, and every ad that runs gets a public link.

The site runs on Vercel: the pages, plus a small server in the `api` folder that launches coins on pump.fun and runs the admin panel. Nothing on the live site is made up. Explore lists coins launched on the site, REACH's own coin once you paste its contract address, and any coin you add from the admin panel.

## What's in here

Keep every file where it is: the pages look for their fonts, logos and settings right next to `index.html`, and the server code lives in the `api` folder.

| File | What it is |
| --- | --- |
| `index.html` | The whole site: the home page, the Launch page, the Explore page and the coin pages |
| `admin.html` | The admin panel: the treasury wallet, launches on or off, REACH's own coin, REACH's X link and what shows on Explore |
| `api/launch.js` | Launches a coin: uploads its image, builds the launch for the creator's wallet to sign, and sends it |
| `api/site.js` | What the public pages read: the launch settings, every coin launched on the site, and coin pictures |
| `api/admin.js` | The admin panel's log in and settings |
| `api/_core.js`, `api/_pump.js`, `api/_libs.js` | Shared server code. `_libs.js` is the Solana and pump.fun code from the pump launcher extension |
| `vercel.json`, `package.json` | Vercel's settings for the site. There's nothing to install. Saves to `data/` don't trigger a new deploy |
| `data/reach.json` | Made by the site itself the first time you save in the admin panel: your settings and every coin launched on the site. Don't edit it by hand |
| `reach.config.json` | Your links, the platforms, automation switches and ads |
| `wallet-phantom.svg`, `wallet-metamask.svg`, `wallet-solflare.svg` | The wallet logos in the Connect wallet list |
| `youtube.png`, `tiktok.png`, `instagram.png`, `x.png`, `facebook.png`, `snapchat.png`, `reddit.png`, `telegram.png` | The eight platform logos |
| `dmsans.woff`, `dmmono.woff` | The fonts (free under the OFL licence in `OFL-DMSans.txt` and `OFL-DMMono.txt`) |
| `favicon.svg`, `apple-touch-icon.png` | The REACH logo: the browser tab icon (also the logo in the top bar) and the phone home-screen icon |
| `og.png` | The picture shown when someone shares the site |
| `CNAME` | The site's domain, `reachlaunch.xyz`. The server reads it to know the site's address |
| `.nojekyll` | Only used by GitHub Pages. Vercel ignores it |

## The pages

| Page | Address | What's on it |
| --- | --- | --- |
| Home | `/` | The headline, two buttons, the glowing REACH mark with the platform logos around it, REACH's coin with a Copy CA button (once its address is set), with the one-line footer just below the first screen |
| Launch | `/#launch` | A live preview of the coin's ad on the left, the launch form on the right, and the **Connect wallet** button |
| Explore | `/#explore` | Every coin, one card each, with live market cap, 24h change and 24h volume. REACH's own coin is pinned first |
| A coin | `/#coin-ID` | One coin's links, contract address, fee split and its ads |
| Admin | `/admin.html` | The admin panel. Not linked from the site and hidden from search engines |

On a phone, a tab bar at the bottom of the screen switches between Home, Explore and Launch.

## Put it online with Vercel (once)

Menu names on these sites change now and then, so a label may differ slightly.

1. **Make the repository.** On GitHub, make a new repository for REACH (for example `reach`). Open **Add file**, **Upload files**, and drag in every file plus the `api` folder itself (drag the folder, not the files inside it, so GitHub keeps them in `api/`). Commit.
2. **Make the project.** On <https://vercel.com>, click **Add New**, **Project**, and import the new repository. Leave the framework as **Other** and every build setting empty. Click **Deploy**.
3. **Make a GitHub token.** On GitHub: your picture, **Settings**, **Developer settings**, **Personal access tokens**, **Fine-grained tokens**, **Generate new token**. Name it `REACH`. **Repository access**: Only select repositories, this repository. **Repository permissions**: **Contents**, Read and write. Generate and copy it. The site saves its settings and launched coins in `data/reach.json` in the repository with it.
4. **Add the secrets.** In the Vercel project open **Settings**, **Environment Variables**, and add:

   | Name | What to put |
   | --- | --- |
   | `ADMIN_PASSWORD` | A long password for the admin panel. Only you should know it |
   | `GITHUB_TOKEN` | The token from step 3 |
   | `RPC_URL` | Your Solana mainnet RPC link, with its key in it (for Helius it looks like `https://mainnet.helius-rpc.com/?api-key=...`) |
   | `PINATA_JWT` | The JWT of a Pinata API key that can upload files (from <https://app.pinata.cloud>, **API Keys**) |
   | `SESSION_SECRET` | Optional. Any random text of 16 characters or more. Changing it logs the admin out everywhere |
   | `GITHUB_REPO` | Only if the Setup list asks for it: the repository as `owner/name` |

   If you'd rather keep the data out of the repository, connect Upstash (Redis) from the project's **Storage** tab instead; the site uses it when it's there.

5. **Redeploy** so the new settings take effect: **Deployments**, the newest one, the **…** menu, **Redeploy**.
6. **Open the admin panel** at your Vercel address plus `/admin.html` and log in with `ADMIN_PASSWORD`. The **Setup** list shows a green **Done** next to each piece that's in place, and says how to fix anything missing.
7. **Set the treasury and turn launches on** in the admin panel (see below).

Keep these secrets in Vercel only. Never put them in a file, in the page, or in a chat.

### Your domain: reachlaunch.xyz

1. In the Vercel project, open **Settings**, **Domains**, and add `reachlaunch.xyz`. If Vercel asks how to handle `www`, pick the option that sends `www.reachlaunch.xyz` to `reachlaunch.xyz`, so the plain address is the main one (the share picture is linked from it).
2. At Porkbun, open **Domain Management**, then the domain's **DNS** records. Delete the records that point to `pixie.porkbun.com` (Porkbun's parking page; it won't let you add the new records while they're there). Then add the records the domain card in Vercel shows: the `A` record with **Host** left empty, and the `CNAME` with **Host** `www`.
3. Once the card turns green, Vercel sets up HTTPS by itself.
4. The `CNAME` file in this folder already holds `reachlaunch.xyz`, so the server knows the site's address: the admin panel's **Open the site** link goes there, and the server accepts the site at that address with and without `www`. If the domain ever changes, change that file (setting `SITE_URL` in Vercel to the new address does the same) and the two `reachlaunch.xyz` lines at the top of `index.html`.

Until the domain works, the site's own pages at the Vercel address work for checking things (`/index.html`); the Vercel address itself opens the admin panel.

To update the site later, upload the changed files to the repository the same way. Vercel puts each commit live in about a minute.

## The admin panel

Open `/admin.html` and log in with `ADMIN_PASSWORD`. You stay logged in on that browser for 12 hours. **Log out** ends it. After 10 log-in tries from one place within 15 minutes, it makes you wait.

- **Setup.** Shows whether storage (your GitHub repository), the Solana RPC, image uploads, the treasury and launches are ready.
- **Launches.** The **treasury wallet** gets every coin's ad share. **Launches on** opens launching on the site; it can't be turned on without a treasury. **Ad share** sets the slider's range: lowest, highest, step and where it starts (it ships fixed at 100%: lowest, highest and start all 100). **Jito tip** is what each launch pays to go out as one bundle (0.003 SOL to start).
- **REACH's coin.** Paste the contract address once the coin is live. Only the address is needed: the name, ticker and picture are found from it. It goes first on Explore, and on the front page as a bar with a **Copy CA** button. Its market cap, 24h change and volume fill in once DexScreener lists it. **Clear** takes it off.
- **REACH on X.** Paste REACH's X profile (a link or the @name). The site then shows an X link in its top bar and footer. **Clear** takes it off.
- **Explore.** Coins launched on the site show up by themselves. **Hide** takes one off Explore and **Show again** puts it back. You can also add a coin that launched somewhere else by its contract address; if DexScreener doesn't know it yet, type its name and ticker. **Remove** (two clicks) deletes a coin you added.

Changes show on the site within a minute.

## Launching (real launches on pump.fun)

This is the launch method from the pump launcher extension, moved onto the server. The creator signs in their own wallet. Nobody's private key ever touches the site or the server.

What happens when someone presses Launch:

1. The server puts the coin's image and details on IPFS through Pinata, and builds the launch with pump.fun's own program code: the create transaction (with the dev buy, if there is one), and the fee split.
2. It runs both through a dry run on Solana first. If the wallet is short on SOL, or pump.fun would refuse, the creator is told why and nothing is sent.
3. The creator's wallet shows the launch and they approve it, both transactions in one approval where the wallet can.
4. The server checks that what came back signed is exactly what it built, adds the new coin's own signature, and sends everything to Jito as one bundle. A bundle lands all together or not at all, so a coin never goes live without its fee split.
5. Once Solana confirms it, the coin is on Explore and the page says it's live, with links to pump.fun, its REACH page and the transaction.

### The fee split

Every coin sends 100% of its creator fees to your treasury wallet through pump.fun's fee sharing, set up in the same bundle as the launch, and the treasury spends them on that coin's ads. (The admin panel can still open a range instead, which brings the slider back on the launch form.) The treasury claims its share on pump.fun, logged in with the treasury wallet.

Two things pump.fun decides, not REACH:

- **The creator can change the split later.** pump.fun gives the coin's creator control of its fee sharing, so a creator could edit it on pump.fun after launch. The site sets it correctly at launch but can't lock it.
- **No "rest to holders" option.** pump.fun's holder rewards can't be combined with fee sharing to the treasury, so the part that isn't for ads always goes to the creator.

### What a launch costs the creator

The dev buy (if any), the Jito tip, Solana's network fees and the rent for the coin's accounts. Without a dev buy that's roughly 0.03 SOL plus the tip. The dry run checks the wallet has enough before anything is signed.

### What everyone can see about a launch

A launch is two transactions sent together as one Jito bundle, both signed only by the creator's wallet: the first creates the coin and does the dev buy, the second sets the fee split and pays the Jito tip. Trading terminals show that as a "Jito bundle" with 2 transactions. It isn't bundled wallets.

- Nothing on-chain names the site. The coin's info says it was created on pump.fun.
- The coin's address is random, where coins made on pump.fun's own page have addresses ending in `pump`.
- Bots read every new pump.fun coin off the chain the moment it lands and buy the ones that pass their filters, sometimes in the same block. Terminals count a wallet that buys in the launch block as a "bundler", so a coin can show bundlers the creator had nothing to do with.
- The dev buy is in the first transaction, so nothing can buy ahead of it.

### Coin pictures

A coin's picture is stored on IPFS, and the address the coin carries for it (`ipfs.io`) answers browsers with a bot check instead of the picture. So the site asks REACH's server for it (`/api/site?r=img&m=<coin address>`). The server reads the picture from several IPFS gateways, checks it really is a PNG, JPG, GIF or WebP, and hands it over. It only serves pictures of coins that are on the site. If the server can't be reached the site tries the gateways itself, and if none has the picture the coin shows a drawn tile instead of a broken image.

## The home page

The top of the page is the headline, a **Launch a coin** button and an **Explore coins** button, next to the REACH mark glowing inside two thin rings. The eight platform logos sit on white tiles around the outer ring, which turns slowly; the logos always stay upright.

The explanations are pages of their own, opened from the tabs in the top bar: **How it works** (`#how`, with the comparison at `#compare` and the example ad at `#anatomy`), **Calculator** (`#costs`), **Treasury** (`#treasury`) and **FAQ** (`#faq`). On a narrow screen the top bar has no room for them, so each of these pages has its own row of links and the phone's bottom bar has **Learn**. Under the hero, four cards lead to the same pages.

- **How it works** is four steps in a row with a progress bar (they also play through on their own until you pick one): launch your coin, fees stack up on your coin, the fees buy its ads, people find your coin.
- **What fees buy** is a calculator: slide between 1, 5, 10, 50, 100, 500 and 1,000 SOL of a coin's fees, and each platform shows about how many times that shows the ad, at today's SOL price.
- **Why REACH** puts a normal launch and a REACH launch side by side.
- **Ad proof** shows an example ad with its link, and what each part of it means.
- **Treasury** explains the treasury wallet (see below).
- **Good to know** answers five common questions: what a launch costs, where a coin's ads show, who makes the ads, whether the split can change, and which wallets work.

### The Treasury tab

On pump.fun, a coin launched on REACH shows its ad share going to one wallet (the treasury wallet you set in the admin panel). People will ask about that, so the Treasury tab says what the treasury is, why part of a coin's fees shows as going to it, and what it does with them. It also shows the wallet itself: the full address, a Copy button and a Solscan link. It never shows a balance. The wallet card only appears once a treasury wallet is set.

Nowhere else names the wallet. Two places say the creator fees go to "the REACH treasury" and link to the Treasury page: How it works step 2, and every launched coin's page. The launch form keeps it to one line: "100% of the creator fees your coin earns automatically go to buying its ads."

### What fees buy: how the estimates are worked out

- The SOL price is read live in the visitor's browser from DexScreener. If it can't be read, the page says so and shows no estimates at all.
- Times shown = dollars / price per 1,000 times shown. The prices used are in `index.html` in one line, `const CPM={youtube:10,tiktok:9,instagram:10,x:6}`: the usual 2026 price of showing a feed ad 1,000 times on each platform. Change the numbers there when prices move.
- TikTok needs at least $50 a day (`TIK_MIN`), so a smaller amount shows "under its $50 a day minimum" instead of a number.

These are estimates of ad prices, not a promise of what an ad will do, and each platform decides which ads it accepts.

## Explore's filters

- **Bonding** shows coins still on pump.fun's bonding curve. **Graduated** shows coins that trade on a DEX. DexScreener says which.
- **MC** orders by market cap and is where the page starts. Coins with no market cap yet go last, newest first. REACH's coin stays pinned on top in every order.
- Sample mode has no Bonding / Graduated filter, because sample coins have no market data.

## Connect wallet

The top bar has a wallet button on every page, and the Launch page's button says **Connect wallet** until one is connected. Both open a list with Phantom, MetaMask and Solflare:

- On a computer, an installed wallet shows **Detected** and connects with one click. One that isn't installed shows **Install** and opens its download page.
- On a phone, each one shows **Open in app**, which opens the site inside that wallet's own browser.

Once connected, the top bar shows the wallet's icon and a short address. Clicking it opens a menu with the full address, **Copy**, a Solscan link and **Log out**. The wallet reconnects by itself when the visitor comes back.

What a visitor types on the Launch page stays on their device until they press Launch.

## See it with sample data

Add `#demo` to the end of the address. Explore opens with three made-up coins under a "Sample data" bar, and their pages show made-up ads tagged **Sample**. The "Show the real site" button goes back.

## Platform logos

`youtube.png`, `tiktok.png`, `instagram.png` and `x.png` sit next to `index.html`. To swap one, replace the file and keep the name (`.png` or `.svg`). A platform with no file shows its name instead.

Logos are the platforms' trademarks, and each platform decides how they may be used:

- YouTube: <https://www.youtube.com/howyoutubeworks/resources/brand-resources/>
- TikTok: <https://developers.tiktok.com/doc/getting-started-design-guidelines>
- Instagram: <https://www.meta.com/brand/resources/instagram/instagram-brand/>
- X: <https://about.x.com/en/who-we-are/brand-toolkit>

## Editing `reach.config.json`

Launch settings, the treasury, REACH's coin and Explore are set in the admin panel. The rest is in this file: edit it on GitHub (open it, click the pencil, commit).

### `brand`

Your X and Telegram, shown in the footer. Use a handle or a full link. Leave `null` to hide. The X link set in the admin panel wins over this one and also shows in the top bar.

### `wording`

`platformsLine` replaces the line under the calculator ("Each platform reviews ads and decides which ones it accepts."). `platformsHeading` isn't shown any more. Don't write that ads have run before they have.

### `platforms`

The platforms ad budgets go to. It ships with YouTube, TikTok, Instagram, X, Facebook, Snapchat, Reddit and Telegram.

```json
{ "id": "youtube", "name": "YouTube", "logo": null }
```

`id` is what an ad's `platform` field uses and the logo file name; `name` is what the page says; `logo` is only needed if the file has another name. Up to 8 platforms.

### `launch` and `fees`

The admin panel's settings override `launch.enabled`, `launch.url`, `launch.adShare` and `fees.adsWallet`, so leave those as they are. `fees.curveCreatorFeePct` is pump.fun's creator fee on the bonding curve, in percent (`0.3` = 0.30%). The site doesn't show it any more; it's kept for reference. `fees.reachCutPct` is the percent of each ad budget REACH keeps, if any (`null` = nothing).

### `automation`

Each switch adds an **Automatic** tag to a step under How it works. While any is off, the page says the untagged steps are handled by the REACH team. Turn one on only when that step really runs by itself.

| Key | Step |
| --- | --- |
| `launch` | The coin is created on-chain straight from the form |
| `fees` | The ad budget is claimed as soon as it covers the price of an ad |
| `creative` | Ads are made without anyone running it by hand |
| `placement` | Ads are bought without anyone placing them by hand |
| `links` | Each ad's link is added to the site without anyone adding it by hand |

### `coins`

Coins listed by hand, with more detail than the admin panel asks for (a `story`, a Telegram link and so on). Each gets a page at `#coin-ID`.

```json
{ "id": "kite", "name": "Kite", "ticker": "KITE", "story": "...", "mint": "THE_CONTRACT_ADDRESS", "image": "https://...", "x": "@kitecoin", "website": "kite.fun", "adShare": 50, "launched": "2026-12-01" }
```

The pump.fun button only appears when `mint` is a real Solana address. Market numbers come live from DexScreener for every coin with a `mint`; a coin it doesn't know yet shows a dash.

### `hidden`

Contract addresses to keep off Explore. The admin panel's **Hide** does the same thing.

### `ads`

One entry per ad that's live. Each shows as a card on its coin's page, with the link to the ad.

```json
{ "coin": "kite", "platform": "x", "date": "2026-12-02", "url": "https://x.com/yourhandle/status/..." }
```

`coin` is the coin's `id` (for a coin launched on the site, its contract address). `platform` is a platform `id`. `url` is the ad itself or its page in the platform's public ad library. `image` is optional. An ad without a `url` says "Link coming soon."

## Keeping it honest

- A coin only shows as live, and only gets onto Explore, after Solana has confirmed its launch.
- Market numbers are live from DexScreener or not shown at all. Sample coins never show any.
- The example ads on the home page use REACH's own $REACH (or the ticker the visitor types), not other projects' coins, so nothing suggests another coin advertises through REACH.
- The home page names where ad budgets go. It never says an ad has run, and ad cards only appear once real ads are in the file. Keep the wording on the site from suggesting a partnership with the platforms.
- Never add an ad that isn't live, and never put a made-up contract address, link or transaction in the file.

## Logo and share picture

The logo is the coin sending out its signal: a lime coin with two arcs, on dark navy (a soft gradient from `#1a2470` to `#080c26`). The lime part is always the coin. `favicon.svg` is the logo itself; the top bar shows it next to the word REACH, and the site's example ads draw the same picture. The site's colours are set in one block at the top of the styles: near-black navy `#020615` for the page with flowing blue light behind everything, see-through blue glass panels, white type and white glowing buttons. Lime `#d7ff3a` is kept for the coin in the logo.

`og.png` (1200×630) is what X and Telegram show when the site is shared. X only shows it when the page points to it by its full address, so the `og:image` line in `index.html` is `https://reachlaunch.xyz/og.png`.
