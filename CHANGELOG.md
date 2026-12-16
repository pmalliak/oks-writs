# OKS Writ Shopper

## 0.10.0
- Legacy reputation bonus: the Diplomat perk (2% per rank, up to 10%) is now counted in every reputation number: writ rep, gold per rep, receipts and plans. It is per character. On Auto the addon finds it the first time you hand in a writ, by comparing the reputation you got with the writ's base reward. You can also set it yourself on the Crates & Receipts tab. /writs legacy shows what is counted.
- New "One-time quests at the trade camp" box on the Crates & Receipts tab: You're Hired! (3000 rep, 25 favor) and Special Deliveries (4000 rep, 30 favor), with the bonus applied and whether this character has done them. The addon ticks them when it sees you hand them in, or you can tick them yourself.
- Checked against the latest Forever hotfixes (up to 15 December): writ rewards (175 / 225 / 300 rep), level limits, receipt and crate values are unchanged since 0.9.11.

## 0.9.11
- Updated for the WoW: Forever hotfixes of 8 December 2026: writs now pay 175 / 225 / 300 reputation (journeyman / expert / artisan), so gold per rep and the reputation plan use the new values.
- Writs are one-time quests now: writs this character has done are hidden (new "Hide done" box) and left out of reputation plans.
- Expert writs need level 20 and artisan writs level 35: too-low writs are greyed out and left out of plans.

## 0.9.10
- Fixed writ prices: for items that are not commodities (writs, gear) the auction house already gives the price of one item, and the scan divided it again by how many were listed, so writs looked far too cheap. Old scans are cleared once; Naowh or TSM prices show until you scan again.
- Buying writs and other non-commodity items: one click buys one, then the list checks the auction house again before the next click.
- Scan prices covers every writ when the writ window has not been opened yet.
- Naowh prices that come from TSM no longer break the price age text.

## 0.9.9
- Removed flight point pins from the map: the game data showed flight paths that do not exist in Forever.

## 0.9.8
- First build packaged by CurseForge straight from GitHub. Same addon as 0.9.7.

## 0.9.7
- Removed sending items to Naowh's Shopping List: everything goes on the addon's own buy list (Naowh prices are still used).

## 0.9.6
- World map pins for writ NPCs (spot letter and colour) and your flight masters; tooltips name the nearest flight point.
- Right-click a writ for a waypoint and the map at its zone.

## 0.9.5
- Writs and items a scan found no listings for show in red ("not on AH").

## 0.9.0 - 0.9.4
- Crates & Receipts became a tab of the writ window.
- Plans walk the AH listings, so buying many is priced like the real purchase; shows what you pay and what comes back.
- Buy list shows the rep and gold per rep it leads to, stays editable after Check prices, remembers its position and sits above other AH addons.
- Unknown writ NPCs are learned when you hand the writ in.
- Spot letters, spot sorting fixes, filters untick hidden writs, price source and age shown.
