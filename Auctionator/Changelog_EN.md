# AuctionatorPlus-Enhanced (3.3.5a) — Changelog

> **Note:** This log covers the documented changes available; minor tweaks or earlier adjustments may not all be listed here.

## v1.2.1 (2026-12-29)

- **Metadata & Version (`Auctionator.toc`):**
  - Updated `## Version` to `3.1.5 (v1.2.1)` while keeping the title `AuctionatorPlus-Enhanced`.
- **About Panel & Localization:**
  - Updated the *About* section header to `About AuctionatorPlus-Enhanced` / `Acerca de AuctionatorPlus-Enhanced`.
- **Version Checking (`Auctionator.lua`):**
  - Refactored `Atr_ParseForkVersion` to remove the `backport` match, extract versions with a `v`/`V` prefix inside parentheses (e.g., `3.1.5 (v1.2.1)`, `3.1.5 (v1.3)`, `3.1.5 (v1.3.0)`) or standalone `v`/`V`-prefixed strings, and avoid false positives from strings without a fork version.

## v1.2 (2026-12-25)

- **Trade Skills Auction Button (`Atr_ModTradeSkillFrame`):**
  - Updated the label from `"Scan AH"` to `ZT("Scan Auctions")` for localization consistency.
  - Resized to `122x20` px to reduce excess vertical padding and tighten width relative to the text.
  - Re-anchored with `ClearAllPoints()`, tying the bottom edge to `TradeSkillSkillIcon` (falling back to `TradeSkillDetailScrollChildFrame` at `-56` px) and `BOTTOMRIGHT` at `-4, 0` to align with the icon base without overlapping the header or description.
  - Preserved all comments and the original function structure.
- **Save Shopping List Button (`Atr_SaveThisList_Button` · XML):**
  - Replaced the hardcoded `"Save this Shopping List"` string with localized loading in `<OnLoad>` via `self:SetText(ZT("Save this Shopping List"))`.
- **Error Dialog (`Atr_Error_Frame` · `Auctionator.xml`):**
  - Replaced the mismatched backdrop and border with a dark neutral backdrop (`Interface\DialogFrame\UI-DialogBox-Background-Dark`) and a slim border (`Interface\Tooltips\UI-Tooltip-Border`, `EdgeSize` `16`, `BackgroundInsets` `4`).
  - Updated `<OnLoad>` backdrop colors (`SetBackdropColor(0, 0, 0, 0.9)` and `SetBackdropBorderColor(0.35, 0.35, 0.35, 1)`) for visual consistency.
- **UI (`Auctionator.xml`):**
  - Updated `AuctionatorMessage2Frame` (`TOPLEFT`, `x="78"`, `y="-106"`, `x="350"`, `y="36"`, `justifyH="LEFT"`, `justifyV="BOTTOM"` — note: the earlier EN snippet also referenced `TOP` at `x="-78"`, `y="-80"` / `y="100"`) so no-auction messages in the Sell tab do not overlap the item icon or clip into the tabs bar.
- **Buy Confirmation (`AuctionatorBuy.lua`):**
  - Replaced hardcoded `"Buy"` on `Atr_Buy_Confirm_OKBut` with `ZT("Buy")` in both `Atr_Buy1_Onclick` and `Atr_Buy_CheckForMatches` to pull from `AtrL`.
- **Advanced Search (rarity localization):**
  - Updated `Atr_ItemRariryText2QualityIndex` in `AuctionatorScan.lua` to accept both internal English keys (`Poor`, `Common`, `Uncommon`, `Rare`, `Epic`) and their localized strings via `ZT(...)`, preserving compatibility with saved or previous searches.
  - Modified `Atr_Adv_Search_Do` in `AuctionatorShop.lua` to build the search query string using `ZT(itemRarity)` instead of the untranslated English token.
  - Verified that the rarity filter behaves as a minimum quality threshold (native `QueryAuctionItems` behavior in WoW 3.3.5a), requiring no changes to the scanning engine.
- **Full Scan & Reload (`AuctionatorScanFull.lua`):**
  - Applied dynamic localization to the **Reload** button (`Atr_ReloadUI`) via `AtrL["Reload"]`, using the existing load order in `Auctionator.toc` without altering the XML structure.
  - Localized `Atr_FullScanFrameIdle` status strings (`Page %s of %s`, `Waiting for auction data...`, `Updating database.`, `Scan complete!`, `Analyzing data...`, and ` %i out of %i chunks`) via `AtrL[...]`, preserving counters and elapsed time.
  - Localized `items` and `time:` in the `<Auctionator>` chat summary line via `AtrL["items"]` and `AtrL["time:"]`.
- **Localization & Dictionaries (`Locales/enUS.lua`, `Locales/esES.lua`):**
  - Added/restored `AtrL["Scan Auctions"]`, `AtrL["Save this Shopping List"]`, `AtrL["Reload"]`, full-scan status/summary keys, and their `esES` translations.
  - Shortened the `esES` reagent scan tooltip (`AtrL["When the Auction House is open\nclicking this button tells Auctionator\nto scan for the item and all its reagents."]`) by ~20 characters while preserving meaning and formatting.
  - Preserved all other originally included locale files (`deDE`, `ruRU`, `frFR`, `svSE`, `zhTW`) untouched with no maintenance planned; active localization support is limited to `enUS` and `esES`.

## v1.1 (2026-12-19)

- **Bug Fix (`Auctionator.lua`):** Prevented `Atr_Recommend_Text` from displaying the literal `"nil"` string inside `Atr_Main_Panel` when dragging soulbound or rejected items into the Sell tab slot.
  - In `Atr_OnDropItem`, guarded `Atr_ShowItemNameAndTexture` with `GetAuctionSellItemInfo()` and a valid `gCurrentPane.activeScan` check.
  - In `Atr_ShowItemNameAndTexture`, added an early return if `itemName` is `nil` or empty.
- **Version Checking (`Auctionator.lua`):**
  - Added `Atr_ParseForkVersion` to parse and numerically compare `major`, `minor`, and `patch` segments from `3.1.5 (backport 3.3.5a - vX.Y.Z)` strings and simple `vX.Y.Z` formats.
  - Updated `CheckVersion` to avoid lexicographical comparisons and ignore invalid version strings.
  - Isolated version requests/responses (`VREQ_` and `V_`) under the `ATRPE` prefix in `Atr_OnChatMsgAddon` and `Atr_SendAddon_VREQ`, keeping `ATR` intact for shopping lists and `IREQ_`.
  - Guarded `VREQ_sent` before checking the 5-second response window.
  - Registered `ATRPE` alongside `ATR` in `Atr_OnPlayerEnteringWorld` (when `RegisterAddonMessagePrefix` is available).
- **Manifest & Links (`Auctionator.toc`, `AuctionatorConfig.lua`, `esES.lua`):**
  - Removed the duplicate `Title` variable in `Auctionator.toc`.
  - Updated `X-Website` in `Auctionator.toc` to `https://github.com/MrJustMe/AuctionatorPlus-Enhanced`.
  - Updated the link shown in the *About* panel (`AuctionatorConfig.lua`) to `github.com/MrJustMe/AuctionatorPlus-Enhanced.` with a `<br/>` line break to keep the intro text on top and the full URL below.
  - Shortened the `The latest information on Auctionator can be found at` string in `esES.lua` (`Más información sobre Auctionator en:`) to prevent extra wrapping and overlap with the author and version lines.

## v1.0 (2026-12-15)
*Fork based on: AuctionatorPlus (3.3.5a)*

- **Localization:** Extended and refined Spanish (`esES`) and base English (`enUS`) localizations (including added keys and updates to `enUS`), while keeping other languages untouched.
- **UI & Visual Integration:** Adjusted layouts, text alignment/wrapping, sizes, textures, and element positioning across addon tabs and sections integrated into the Auction House and configuration menus. Text sizing and layout fitting across the addon were tuned primarily for Spanish, so some English strings may still appear clipped or slightly out of place on screen.
- **Title Bar:** Updated the Auction House window title header to `AuctionatorPlus-Enhanced` in `Auctionator.lua`.
- **Window Management:** Resized the edit and interface windows, added drag-and-drop support, and enabled closing both with the `Esc` key.
- **Metadata & Manifest:** Updated `Title` to `AuctionatorPlus-Enhanced` and `Version` to `3.1.5 (backport 3.3.5a - v1.0)` in `Auctionator.toc`, keeping `Zirco` as `Author`.
- **Fixes:** Fixed text-only searches in Advanced Search when no category is selected (`itemClass == 0`) and resolved issues encountered while editing and adapting the addon.
- **Note:** Most changes were made over several intensive days prior to the window updates on 2026-12-14 while extending initial Spanish localization fixes across the addon; not every individual file or minor tweak is listed separately.