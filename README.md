# AH History

Never wonder again what you bought at the Auction House. AH History records every purchase you make and adds a **History** tab to the Blizzard Auction House, plus a **Previously bought** view in the Buy tab that shows which of your usual items are listed right now.

## Features

### History tab
- A new **History** tab next to Buy, Sell and Auctions
- Every item appears only once: buying it again moves it to the top and increases its counter
- Filter by character or show all characters of your account
- Search by item name
- Sidebar with item categories (like the Buy tab) and a time range filter (24 hours, 7 days, 30 days, all time)
- Sort by last purchase or by how often you bought an item (number of purchases, not quantity), with the toggle at the bottom right
- The tooltip of an item lists every character that bought it, with purchases, quantity and gold spent
- Click an item to open it in the Buy tab, alt-click to search by name, shift-click to link it in chat
- Right-click to add an item to your Auction House favorites, to remove it from the list, or clear the whole list

### Previously bought (Buy tab)
- A **Previously bought** entry at the top of the Buy tab categories
- Shows all items you have bought before that are currently listed, with current prices
- Subentries per character and per category, just like Blizzard's own categories
- Available items are listed first

### Buy tab search results
- Items you have bought before are grouped at the top of your search results
- Optional colored highlight for those rows, with a color picker
- Optionally the price you paid last time is shown next to the item name (off by default)

### Price comparison when buying
- When you open an item to buy it, **Last paid** shows the unit price you paid last time and which character paid it
- Below it, **Average** shows the average unit price you paid. For purchases from before version 1.1 it starts from the last known price of each character
- Green means the cheapest listing is cheaper now, red means it is more expensive
- Works for stackable goods (below the buy button) as well as for pets and equipment (in the item header). For equipment the price is shown regardless of the item level

### Tooltips
- Every item tooltip shows how often you bought the item, the total quantity and the gold spent, e.g. `AH: bought 12x, 2,400 total, 350g`
- Works for caged battle pets too

### Gold spent
- AH History records how much gold you spend on each item, per character
- `/ahhistory gold` shows your total, the spending per character and the items you spent the most gold on
- Gold is recorded from version 1.1 on, older purchases only have their counters

## Options

Open **Esc > Options > AddOns > AH History** or type `/ahhistory options`.

- Language (automatic or a fixed language, takes effect after a reload)
- Show purchase counter in item tooltips
- Maximum list entries (500 to 10,000, default 5,000)
- Show category and time filters in the History tab
- Show only the current character by default
- Group previously bought items first in the Buy tab
- Results to load for grouping (default 500, higher values can slow down the Auction House)
- Highlight previously bought items, with color picker
- Show the price you paid last time
- Show the last price in the search results (off by default)
- Show categories under "Previously bought"

Purchase counters are kept permanently. Clearing or limiting the list never resets them.

## Good to know

- Purchases are recorded from the moment the addon is installed. There is no way to import older purchases.
- Buyouts are tracked, regular bids are not.
- AH History extends the Blizzard Auction House. If you use TradeSkillMaster, switch to the default Blizzard UI to see the History tab. Purchases made through TSM are still recorded.
- Data is stored account-wide in `WTF/Account/<ACCOUNT>/SavedVariables/AHHistory.lua` and survives addon updates.
- From version 1.1 on, every single purchase is also logged (time, price, quantity, character, item level for equipment), up to the newest 50,000. It is not shown yet and is collected for future features such as spending over time.

## Commands

| Command | Description |
|---|---|
| `/ahhistory` | Shows the number of stored items |
| `/ahhistory options` | Opens the options |
| `/ahhistory gold` | Shows the gold you spent, per character and per item |
| `/ahhistory color` | Opens the highlight color picker |
| `/ahhistory debug` | Toggles debug output in chat (resets on reload) |
| `/ahhistory tabcheck` | Diagnostic info for the History tab position |
| `/ahhistory catcheck` | Diagnostic info for the Buy tab categories and highlight |

## Languages

English, German, French, Spanish, Portuguese (Brazil), Italian and Russian. By default the language of your game client is used, you can pick another one in the options. The translations other than German have not been checked by native speakers yet. If you spot a wrong or awkward text, please open an issue or leave a comment, corrections are very welcome. Diagnostic output stays in English.

## Bug reports

Please open an issue on GitHub or leave a comment on CurseForge. If something in the Auction House does not work, the output of `/ahhistory debug`, `/ahhistory tabcheck` or `/ahhistory catcheck` (a screenshot of the chat is fine) helps a lot.

## License

MIT, see [LICENSE](LICENSE).
