# AuctionatorPlus-Enhanced (3.3.5a) — Registro de cambios

> **Nota:** Este registro recoge los cambios documentados disponibles; pueden existir retoques menores o ajustes previos no detallados aquí.

## v1.2.1 (2026-12-29)

- **Metadatos y versión (`Auctionator.toc`):**
  - Actualizada `## Version` a `3.1.5 (v1.2.1)` manteniendo el título `AuctionatorPlus-Enhanced`.
- **Panel *Acerca de* y localización:**
  - Actualizado el encabezado de la sección *About* a `Acerca de AuctionatorPlus-Enhanced`.
- **Comprobación de versión (`Auctionator.lua`):**
  - Refactorizada `Atr_ParseForkVersion` para eliminar la coincidencia con `backport`, extraer versiones con prefijo `v`/`V` entre paréntesis (ej. `3.1.5 (v1.2.1)`, `3.1.5 (v1.3)`, `3.1.5 (v1.3.0)`) o cadenas con prefijo `v`/`V` directa, y evitar falsos positivos con cadenas sin versión de fork.

## v1.2 (2026-12-25)

- **Botón de subastas en profesiones (`Atr_ModTradeSkillFrame`):**
  - Actualizado el texto de `"Scan AH"` a `ZT("Scan Auctions")` para mantener coherencia con la localización.
  - Ajustado el tamaño a `122x20` px para reducir el margen vertical sobrante y acotar el ancho respecto al texto.
  - Reanclado con `ClearAllPoints()` vinculando el borde inferior a `TradeSkillSkillIcon` (con fallback a `TradeSkillDetailScrollChildFrame` en `-56` px) y `BOTTOMRIGHT` en `-4, 0` para alinear el marco del botón con la base del icono sin invadir la cabecera ni la descripción.
  - Conservados todos los comentarios y la estructura original de la función.
- **Botón guardar lista temporal (`Atr_SaveThisList_Button` · XML):**
  - Sustituido el texto fijo `"Save this Shopping List"` por carga localizada en `<OnLoad>` mediante `self:SetText(ZT("Save this Shopping List"))`.
- **Diálogo de error (`Atr_Error_Frame` · `Auctionator.xml`):**
  - Sustituidos el fondo y el borde discordantes por un fondo neutro oscuro (`Interface\DialogFrame\UI-DialogBox-Background-Dark`) y un borde fino (`Interface\Tooltips\UI-Tooltip-Border`, `EdgeSize` `16`, `BackgroundInsets` `4`).
  - Actualizados los colores de `<OnLoad>` (`SetBackdropColor(0, 0, 0, 0.9)` y `SetBackdropBorderColor(0.35, 0.35, 0.35, 1)`) para mantener coherencia visual.
- **Interfaz (`Auctionator.xml`):**
  - Reajustado `AuctionatorMessage2Frame` (`TOPLEFT`, `x="78"`, `y="-106"`, `x="350"`, `y="36"`, `justifyH="LEFT"`, `justifyV="BOTTOM"`) para evitar que los mensajes de **Actual** e **Historial** se superpongan con el icono del objeto o invadan las pestañas, manteniendo una posición equivalente entre ambas pestañas.
- **Compra y confirmación (`AuctionatorBuy.lua`):**
  - Sustituido el texto fijo `"Buy"` en `Atr_Buy_Confirm_OKBut` por `ZT("Buy")` tanto en `Atr_Buy1_Onclick` como en `Atr_Buy_CheckForMatches`, usando la traducción de `AtrL`.
- **Búsqueda avanzada (localización de rarezas):**
  - Actualizada `Atr_ItemRariryText2QualityIndex` en `AuctionatorScan.lua` para aceptar tanto las claves internas en inglés (`Poor`, `Common`, `Uncommon`, `Rare`, `Epic`) como sus traducciones mediante `ZT(...)`, conservando compatibilidad con búsquedas guardadas o previas.
  - Modificada `Atr_Adv_Search_Do` en `AuctionatorShop.lua` para construir la cadena de búsqueda con `ZT(itemRarity)` en lugar del texto sin traducir.
  - Verificado que el filtro de rareza actúa como calidad mínima (comportamiento nativo de `QueryAuctionItems` en WoW 3.3.5a), sin requerir cambios en el motor de escaneo.
- **Escaneo completo y recarga (`AuctionatorScanFull.lua`):**
  - Localización dinámica del botón **Recargar** (`Atr_ReloadUI`) mediante `AtrL["Reload"]`, reaprovechando el orden de carga de `Auctionator.toc` sin alterar el XML.
  - Localizados los mensajes de estado de `Atr_FullScanFrameIdle` (`Page %s of %s`, `Waiting for auction data...`, `Updating database.`, `Scan complete!`, `Analyzing data...` y ` %i out of %i chunks`) mediante `AtrL[...]`, conservando contadores y tiempo transcurrido.
  - Localizados `items` y `time:` en la línea de resumen del chat (`<Auctionator>`) mediante `AtrL["items"]` y `AtrL["time:"]`.
- **Localización y diccionarios (`Locales/enUS.lua`, `Locales/esES.lua`):**
  - Añadidas/restauradas las claves `AtrL["Scan Auctions"]`, `AtrL["Save this Shopping List"]`, `AtrL["Reload"]`, los textos de estado/resumen del escaneo completo y sus equivalentes en español.
  - Acortada en `esES` la descripción emergente del escaneo de componentes (`AtrL["When the Auction House is open\nclicking this button tells Auctionator\nto scan for the item and all its reagents."]`) unos 20 caracteres manteniendo sentido y formato.
  - Conservados sin tocar ni plan de mantenimiento el resto de idiomas incluidos (`deDE`, `ruRU`, `frFR`, `svSE`, `zhTW`); el soporte activo se limita a `enUS` y `esES`.

## v1.1 (2026-12-19)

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
  - Acortada la cadena `The latest information on Auctionator can be found at` en `esES.lua` (`Más información sobre Auctionator en:`) para evitar saltos de línea adicionales y el solapamiento con los textos de autor y versión.

## v1.0 (2026-12-15)
*Fork basado en: AuctionatorPlus (3.3.5a)*

- **Localización:** Ampliación y refinamiento de la localización en español (`esES`) y del inglés base (`enUS`) (incluyendo claves añadidas y retoques en `enUS`), conservando sin modificar el resto de idiomas.
- **Interfaz e integración visual:** Reajuste de disposiciones, textos, tamaños, texturas y posiciones de elementos en las pestañas y secciones integradas del addon (casa de subastas y menús de configuración). El ajuste visual de textos en todo el addon se realizó pensando principalmente en el español, por lo que en inglés algún texto puede verse cortado o fuera de su sitio en pantalla.
- **Barra de título:** Actualizada la cabecera del título de la ventana de subastas a `AuctionatorPlus-Enhanced` en `Auctionator.lua`.
- **Gestión de ventanas:** Redimensionado de las ventanas de edición e interfaz, incorporación de arrastrar y soltar (`drag & drop`) y cierre con la tecla `Esc` en ambas.
- **Metadatos y manifiesto:** Actualizados `Title` a `AuctionatorPlus-Enhanced` y `Version` a `3.1.5 (backport 3.3.5a - v1.0)` en `Auctionator.toc`, manteniendo a `Zirco` como `Author`.
- **Correcciones:** Solucionadas las búsquedas solo por texto en Búsqueda avanzada sin categoría seleccionada (`itemClass == 0`) y corregidos fallos surgidos durante la edición y adaptación del addon.
- **Nota:** La mayor parte del trabajo se realizó durante varios días intensivos previos a los cambios de ventanas del 14/12/2026 al extender la corrección inicial del español a otros archivos del addon; no se detallan uno a uno todos los archivos ni retoques menores.