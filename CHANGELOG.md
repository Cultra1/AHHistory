# AH History

## v1.1.1

- Fixed: in combat (e.g. in arena) the action bar could report "AHHistory tried to call the protected function SetAttribute". The purchase counter is no longer added to tooltips during combat.

## v1.1.0

- New sort toggle in the History tab (bottom right, next to your gold): sort by last purchase or by how often you bought an item (number of purchases, not quantity).
- The History tab tooltip now always lists all characters that bought the item. With a character filter, that character is listed first.
- Gold spent is now recorded for every purchase and shown in the tooltips. New command `/ahhistory gold` shows the total, the spending per character and the items you spent the most gold on. Only purchases from this version on are counted.
- Price comparison: when you open an item to buy it, "Last paid: ..." shows the unit price you paid last time (stackable goods below the buy button, pets and equipment in the item header). Green means cheaper now, red more expensive. Below it, the average unit price of your purchases. Optionally also in the search results, off by default.
- Right-click an item in the History tab to add it to or remove it from Blizzard's Auction House favorites.
- Caged battle pets now show the purchase counter in their tooltip as well.
- Every purchase is now also stored individually (time, price, quantity, character), up to the newest 50,000, as a basis for future features like spending over time. Clearing the list does not touch it.
- Translations: German, French, Spanish, Portuguese (Brazil), Italian and Russian. The language can be changed in the options, independent of the game language.

## v1.0.3

- Fixed: Lua error in `ScrollBox.lua` when opening the Auction House.

## v1.0.2

- Fixed: the History tab overlapped with tabs of other addons such as Auctioneer.
- Clicking an item in the History tab now opens it directly in the Buy tab's purchase view. Alt-click searches by name as before.
- If equipment has no listings at the item level you bought, all available versions are shown instead.
- Fixed: "Back" in the purchase view now returns to the History tab, and the History tab can be clicked while the purchase view is open.
- The addon now has its own icon and is listed under "Auctions" in the AddOns list.
- New diagnostic command `/ahhistory tabcheck`

## v1.0.1

- Updated for the current WoW patch.

## v1.0.0

First public release.

- History tab in the Auction House with your purchased items, per character or account-wide
- Duplicates are merged: buying an item again moves it to the top and increases its counter
- Search, category sidebar and time range filter in the History tab
- Purchase counter and total quantity in every item tooltip
- "Previously bought" entry in the Buy tab categories, with characters and categories as subentries
- Previously bought items are grouped at the top of Buy tab results and highlighted in a color of your choice
- Options under Esc > Options > AddOns > AH History
