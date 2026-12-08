---
description: Suchen Sie nach einem oder mehreren Signalen, basierend auf ihren jeweiligen Schlüssel-Wert-Paaren.
seo-description: Search for one or multiple signals, based on their respective key-value pairs.
seo-title: Search Signals by Key-Value Pairs
title: Suchsignale nach Schlüssel-Wert-Paaren
uuid: 2a38d0d4-4a2e-4ca5-b9ec-af9d4963d876
feature: Data Explorer
exl-id: d598da6b-8dc0-47ce-8389-1973b1803711
TQID: 'https://experienceleague.adobe.com/Apm-P3y-WJlOGO1UIbRJCfzAsgTzzk991PdU4DDLtGU'
product_v2:
  - id: df80eeb1-8d72-467e-b0df-9d51c7d3a0a1
    internal-label: Audience Manager
feature_v2:
  - id: d8f86c1e-15ad-457f-9d6f-5e756573fad4
    internal-label: Audience Marketplace
subfeature_v2:
  - id: a2c6d65b-635d-4454-a9cc-9771ed501bb4
    internal-label: Data Explorer
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: f188b550f327b59bab9f26bdd5e95bda6c1c0be9
workflow-type: tm+mt
source-wordcount: '302'
ht-degree: 0%
---
# Suchsignale nach Schlüssel-Wert-Paaren {#search-signals-by-key-value-pairs}

Suchen Sie nach einem oder mehreren Signalen, basierend auf ihren jeweiligen Schlüssel-Wert-Paaren.
Um nach mehr als einem Signal zu suchen, klicken Sie auf die Schaltfläche ![Hinzufügen](assets/icon_add.png). Geben Sie die Schlüssel-Wert-Paare ein, nach denen Sie suchen möchten, und nutzen Sie dann die folgenden Filter, um Ihre Ergebnisse einzugrenzen.

* **Signalstatus**: nach Signalen suchen, die in Merkmalen, nicht verwendeten Signalen oder beidem enthalten sind.
* **Datensätze anzeigen für**: Wählen Sie das Zeitintervall aus, in dem nach empfangenen Signalen gesucht werden soll.
* **Mindestanzahl**: Zeigt im ausgewählten Intervall nur Signale mit der angegebenen Mindestgesamtanzahl an.

>[!IMPORTANT]
>
>Für ein optimiertes Benutzererlebnis basieren Suchergebnisse für Schlüssel-Wert-Paare auf Daten-Sampling. Unter [Datenstichproben- und Fehlerquoten](/help/using/reporting/report-sampling.md) finden Sie Details dazu, wie [!DNL Audience Manager] die Datenstichprobenahme verwendet und warum beim Vergleich der Schlüssel-Wert-Suche mit allgemeinen Suchen leichte Ergebnisvarianzen auftreten können.

Bei der Suche nach Signalen mit mehreren Schlüssel-Wert-Paaren verknüpft [!DNL Audience Manager] die Paare mit dem logischen **AND**-Operator. Angenommen, Sie führen eine Suche mit den folgenden Schlüssel-Wert-Paaren durch:

* [!DNL c_creative == "12345"]
* [!DNL c_product == "smartphone"]
* [!DNL c_location == "europe"]

Diese Suche gibt nur Ergebnisse zurück, die für alle drei Filter im selben Aufruf qualifiziert sind: `c_creative == "12345"` `AND` `c_product == "smartphone"` `AND` `c_location == "europe"`.

![](assets/signals-search.png)

## Aus der Signalsuche ausgeschlossene Signale {#excluded-signals}

Die von Audience Manager verwendeten Schlüsselvariablen, denen die Präfixe `d_` und `h_` vorangestellt sind, werden nicht von [!UICONTROL Signals Search] angezeigt. Detaillierte Informationen finden Sie unter [Präfixanforderungen für Schlüsselvariablen](../../traits/trait-variable-prefixes.md).

## Groß-/Kleinschreibung und automatische Vervollständigung der Suche {#case-insensitivity}

Bei den Suchfeldern für Schlüssel und Wert wird zwischen Groß- und Kleinschreibung unterschieden. Das Feld Schlüsselsuche enthält Vorschläge mit automatischer Vervollständigung.

![](assets/signal-search-suggestions.png)

Angenommen, [!DNL Audience Manager] hat die folgenden Signale erhalten:

* `productCategory == smartphone`
* `newProduct == iPhone`
* `PRODUCT == phone`
* `product == PHONE`

Wenn Sie `product` im Feld für die Schlüsselsuche eingeben, erhalten Sie Vorschläge mit automatischer Vervollständigung für `productCategory` und `product`.

Wenn Sie nach `product == PHONE` suchen, gibt [!UICONTROL Data Explorer] auf ähnliche Weise Ergebnisse nur für `product == PHONE` zurück.

Bei aufgestockten Eigenschaftsrealisierungen wird ebenfalls zwischen Groß- und Kleinschreibung unterschieden. Eine Eigenschaft, die das Signal mit dem Schlüssel-Wert-Paar `PRODUCT == SMARTPHONE` enthält, qualifiziert das Signal mit dem Schlüssel-Wert-Paar `product == smartphone` nicht.
