# Auctionator+ (3.3.5a) — Changelog

## v1.1 (2026-12-19)

### English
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
  - Shortened the `The latest information on Auctionator can be found at` string in `esES.lua` (`Más información sobre Auctionator en:`) to prevent extra wrapping and overlap with the author and version lines, both with and without ElvUI.

### Español
- **Corrección (`Auctionator.lua`):** Se evitó que `Atr_Recommend_Text` mostrara la cadena literal `"nil"` en `Atr_Main_Panel` al intentar arrastrar objetos ligados al alma o rechazados por la ranura de venta en la pestaña Vender.
  - En `Atr_OnDropItem`, se añade la comprobación de `GetAuctionSellItemInfo()` y del estado válido de `gCurrentPane.activeScan` antes de invocar `Atr_ShowItemNameAndTexture`.
  - En `Atr_ShowItemNameAndTexture`, se añade una guarda con retorno temprano si `itemName` es `nil` o está vacío.
- **Comprobación de versión (`Auctionator.lua`):**
  - Añadido `Atr_ParseForkVersion` para extraer y comparar numéricamente los segmentos (`major`, `minor`, `patch`) de cadenas `3.1.5 (backport 3.3.5a - vX.Y.Z)` y formatos simples tipo `vX.Y.Z`.
  - Actualizado `CheckVersion` para evitar comparaciones por texto y descartar cadenas sin versión válida.
  - Aislado el intercambio de versión (`VREQ_` y `V_`) bajo el prefijo `ATRPE` en `Atr_OnChatMsgAddon` y `Atr_SendAddon_VREQ`, manteniendo `ATR` para listas de compras e `IREQ_`.
  - Añadida comprobación segura de `VREQ_sent` antes de calcular el margen de 5 segundos.
  - Registrado `ATRPE` junto con `ATR` en `Atr_OnPlayerEnteringWorld` (cuando exista `RegisterAddonMessagePrefix`).
- **Manifiesto y enlaces (`Auctionator.toc`, `AuctionatorConfig.lua`, `esES.lua`):**
  - Eliminada la variable duplicada `Title` en `Auctionator.toc`.
  - Actualizada la URL de `X-Website` en `Auctionator.toc` a `https://github.com/MrJustMe/AuctionatorPlus-Enhanced`.
  - Actualizado el enlace mostrado en el panel *Acerca de* (`AuctionatorConfig.lua`) a `github.com/MrJustMe/AuctionatorPlus-Enhanced.` con salto de línea `<br/>` para mantener el texto arriba y la dirección entera debajo.
  - Acortada la cadena `The latest information on Auctionator can be found at` en `esES.lua` (`Más información sobre Auctionator en:`) para evitar saltos de línea adicionales y el solapamiento con los textos de autor y versión, tanto con ElvUI como sin él.

---

## v1.0 (2026-12-15)
*Fork based on / Fork basado en: AuctionatorPlus (3.3.5a)*

### English
- **Localization:** Extended and refined Spanish (`esES`) and base English (`enUS`) localizations (including added keys and updates to `enUS`), while keeping other languages untouched.
- **UI & Visual Integration:** Adjusted layouts, text alignment/wrapping, sizes, textures, and element positioning across addon tabs and sections integrated into the Auction House and configuration menus. Text sizing and layout fitting across the addon were tuned primarily for Spanish, so some English strings may still appear clipped or slightly out of place on screen.
- **Title Bar:** Updated the Auction House window title header to `AuctionatorPlus-Enhanced` in `Auctionator.lua`.
- **Window Management:** Resized the edit and interface windows, added drag-and-drop support, and enabled closing both with the `Esc` key.
- **Metadata & Manifest:** Updated `Title` to `AuctionatorPlus-Enhanced` and `Version` to `3.1.5 (backport 3.3.5a - v1.0)` in `Auctionator.toc`, keeping `Zirco` as `Author`.
- **Fixes:** Fixed text-only searches in Advanced Search when no category is selected (`itemClass == 0`) and resolved issues encountered while editing and adapting the addon.
- **Note:** Most changes were made over several intensive days prior to the window updates on 2026-12-14 while extending initial Spanish localization fixes across the addon; not every individual file or minor tweak is listed separately.

### Español
- **Localización:** Ampliación y refinamiento de la localización en español (`esES`) y del inglés base (`enUS`) (incluyendo claves añadidas y retoques en `enUS`), conservando sin modificar el resto de idiomas.
- **Interfaz e integración visual:** Reajuste de disposiciones, textos, tamaños, texturas y posiciones de elementos en las pestañas y secciones integradas del addon (casa de subastas y menús de configuración). El ajuste visual de textos en todo el addon se realizó pensando principalmente en el español, por lo que en inglés algún texto puede verse cortado o fuera de su sitio en pantalla.
- **Barra de título:** Actualizada la cabecera del título de la ventana de subastas a `AuctionatorPlus-Enhanced` en `Auctionator.lua`.
- **Gestión de ventanas:** Redimensionado de las ventanas de edición e interfaz, incorporación de arrastrar y soltar (`drag & drop`) y cierre con la tecla `Esc` en ambas.
- **Metadatos y manifiesto:** Actualizados `Title` a `AuctionatorPlus-Enhanced` y `Version` a `3.1.5 (backport 3.3.5a - v1.0)` en `Auctionator.toc`, manteniendo a `Zirco` como `Author`.
- **Correcciones:** Solucionadas las búsquedas solo por texto en Búsqueda avanzada sin categoría seleccionada (`itemClass == 0`) y corregidos fallos surgidos durante la edición y adaptación del addon.
- **Nota:** La mayor parte del trabajo se realizó durante varios días intensivos previos a los cambios de ventanas del 14/12/2026 al extender la corrección inicial del español a otros archivos del addon; no se detallan uno a uno todos los archivos ni retoques menores.