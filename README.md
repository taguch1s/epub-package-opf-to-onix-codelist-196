# EPUB `package.opf` to ONIX 3.1 accessibility codes

A reference for keeping two sets of accessibility metadata in agreement: the Schema.org values inside an EPUB's `package.opf`, and the codes in the ONIX 3.1 record you send to distributors.

- [`snippets/package-opf-accessibility-example.xml`](snippets/package-opf-accessibility-example.xml): a `package.opf` for a made-up book
- [`snippets/onix-3-1-accessibility-block.xml`](snippets/onix-3-1-accessibility-block.xml): the ONIX block that matches it

## Two feature types, two code lists

Accessibility details and hazards both go in `<ProductFormFeature>`, but `<ProductFormFeatureType>` decides which list the value is read from.

| `ProductFormFeatureType` | Code list | Used for |
| --- | --- | --- |
| `09` | [List 196](https://ns.editeur.org/onix/en/196) | Accessibility features, conformance and summary |
| `12` | [List 143](https://ns.editeur.org/onix/en/143) | Hazards such as flashing, sound and motion |

The same value means different things in each list. `00` is *Accessibility summary* under type `09`, and *No known hazards or warnings* under type `12`.

```xml
<!-- Page list navigation: type 09, List 196 -->
<ProductFormFeature>
  <ProductFormFeatureType>09</ProductFormFeatureType>
  <ProductFormFeatureValue>41</ProductFormFeatureValue>
</ProductFormFeature>

<!-- No known hazards: type 12, List 143 -->
<ProductFormFeature>
  <ProductFormFeatureType>12</ProductFormFeatureType>
  <ProductFormFeatureValue>00</ProductFormFeatureValue>
</ProductFormFeature>
```

## Mapping tables

These follow the W3C [Accessibility Metadata Crosswalk](https://www.w3.org/community/reports/publishingcg/CG-FINAL-crosswalk-20260326/) and the EDItEUR code lists. They cover common values for text-led books, not every code.

### `schema:accessibilityFeature` to type `09`, List 196

| `package.opf` | Code | ONIX meaning | Claim it only when |
| --- | --- | --- | --- |
| `tableOfContents` | `11` | Table of contents navigation | The navigation document links to the sections. The ONIX definition is stricter: it expects all chapters, sections and subsections, plus tables and figures |
| `index` | `12` | Index navigation | Index entries link to the text |
| `readingOrder` | `13` | Single logical reading order | Someone has checked the order, including sidebars, notes and captions |
| `alternativeText` | `14` | Short alternative textual descriptions | Every informative image has useful alt text |
| `longDescription` | `15` | Full alternative textual descriptions | Complex images have extended descriptions |
| `pageBreakMarkers` (formerly `printPageNumbers`) | `19` | Print-equivalent page numbering | The text contains page break markers |
| `structuralNavigation` | `29` | Next / Previous structural navigation | Headings are real heading elements at the right levels |
| `ARIA` | `30` | ARIA roles provided | Structural ARIA roles are present |
| `displayTransformability` | `36` | Appearance of all textual content can be modified | Readers can change font, size, spacing and colors |
| `pageNavigation` | `41` | Page list navigation | The navigation document has a page list |
| `none` | `09` | Inaccessible, or known limited accessibility | You know that the book lacks these features |
| `unknown` | `08` | Unknown accessibility | Nobody has assessed the book yet |

Codes `19` and `41` are separate claims. `19` is about page markers in the text, and `41` is about a list that navigates to them. A book can have one without the other.

### `schema:accessModeSufficient` to type `09`, List 196

| `package.opf` | Code | ONIX meaning |
| --- | --- | --- |
| `textual` | `52` | All non-decorative content supports reading without sight |
| `auditory` | `51` | All non-decorative content supports reading via pre-recorded audio |
| `textual,visual` | None | No equivalent. Don't send `52` for this |

### `schema:accessibilitySummary` to type `09`, List 196

The code is `00`. Put the text in `<ProductFormFeatureDescription>`.

### `dcterms:conformsTo` to type `09`, List 196

| `package.opf` | Codes |
| --- | --- |
| `EPUB Accessibility 1.1 - WCAG 2.1 Level AA` | `04` + `81` + `85` |
| `EPUB Accessibility 1.1 - WCAG 2.2 Level AA` | `04` + `82` + `85` |
| `http://www.idpf.org/epub/a11y/accessibility-20170105.html#wcag-aa` | `03` |

Send each code in its own `<ProductFormFeature>`. Passing EPUBCheck or an automated accessibility checker isn't enough to support any of these claims.

### `schema:accessibilityHazard` to type `12`, List 143

| Hazard | Present | Not present | Unknown |
| --- | --- | --- | --- |
| Flashing | `flashing` → `13` | `noFlashingHazard` → `14` | `unknownFlashingHazard` → `24` |
| Sound | `sound` → `15` | `noSoundHazard` → `16` | `unknownSoundHazard` → `25` |
| Motion simulation | `motionSimulation` → `17` | `noMotionSimulationHazard` → `18` | `unknownMotionSimulationHazard` → `26` |

`none` maps to `00`. The general value `unknown` has no List 143 equivalent.

## Common mismatches

**A hazard code sent under type `09`**

```xml
<!-- Wrong: this says "Accessibility summary" and has no summary text -->
<ProductFormFeature>
  <ProductFormFeatureType>09</ProductFormFeatureType>
  <ProductFormFeatureValue>00</ProductFormFeatureValue>
</ProductFormFeature>
```

Use type `12` for *No known hazards or warnings*.

**Alt text claimed in the feed, but not true of the book.** ONIX has `14`, but some informative images have missing or placeholder `alt` attributes. Fix the images, or remove the claim from both places. An empty `alt=""` is correct only for decorative images.

**A page list claimed without one.** ONIX has `41`, but `nav.xhtml` has no `<nav epub:type="page-list">`. If the book has only page markers in the text, use `pageBreakMarkers` and `19`.

**`textual,visual` sent as `52`.** Code `52` says the book can be read without sight. If readers need to see the images, leave it out.

**A conformance claim on one side only.** `package.opf` has no `dcterms:conformsTo`, but the feed has `04`, `81` and `85`. Both should come from the same evaluation.

**`none` combined with a specific hazard.** Use `none` (`00`) alone, or list the individual values.

Most of these start when the EPUB and the ONIX record are edited separately. Decide what is true of the final EPUB first, then write both from that one list.

## Related tool

[Backlist EPUB Tools](https://backlist-epub-tools.pages.dev/?utm_source=github-epub), from the maintainer of this repository, is a paid service that repairs structure and metadata in reflowable, text-led EPUBs and returns a matching ONIX block. You can read a [sample before-and-after report](https://backlist-epub-tools.pages.dev/sample-report?utm_source=github-epub) or request one title free.

## Disclaimer

This project is independent. It isn't affiliated with or endorsed by EDItEUR, W3C, DAISY or any distributor, and each distributor decides what it accepts. It isn't legal advice, and following it doesn't certify a book under the European Accessibility Act, WCAG or EPUB Accessibility. Code lists change, so check the current EDItEUR issue before you send a feed.

## License

[MIT](LICENSE). The license covers the files in this repository, not the EDItEUR code lists or W3C documents.
