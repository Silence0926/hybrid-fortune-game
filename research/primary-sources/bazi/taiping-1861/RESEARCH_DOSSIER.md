# 1861 太平天国《辛酉拾壹年新曆頒行天下》研究档案

**Source ID:** BAZI-CAL-TAIPING-1861-XINYOU11  
**Snapshot date:** 2026-11-29  
**Status:** Institutional catalogue identity verified; original NYPL TIFF/capture identity not acquired; four short third-party derivative fragments transcribed provisionally.  
**Evidence level:** PRIMARY-CATALOGUE-VERIFIED + DERIVATIVE-MIRROR + INFERENCE.

## 1. Research question

Can the 1861 Taiping Heavenly Kingdom calendar be used as an independent historical witness for testing date conversion and day-cycle algorithms?

Potentially yes, but only after the exact NYPL captures and their relationship to the calendar's printed month pages are established. The present partial fragments are not sufficient to validate a complete month or year.

## 2. NYPL institutional record

Official record:
https://old-digitalcollections.nypl.org/items/6d7f2f1d-b7e1-ae9f-e040-e00a180648de

Catalogue metadata:
- Main title: *Tai ping tian guo xin you shi yi nian xin li ban xing tian xia*
- Additional title: 太平天囯辛酉拾壹年新曆頒行天下
- Date: 1861
- Division: Rare Book Division
- Image ID: `1707705`
- B-number: `b18005000`
- UUID: `908e8c40-004e-0130-f94b-58d385a7bc34`
- Shelf locator: `*OVQ 09-87`
- Physical description: `2, 2, 7, 24 p. ; 23 cm`
- Format: traditional Chinese double-leaf format
- Catalogue frame dimensions: approximately 19 × 10.5 cm
- Catalogue layout description: 8 lines; single black fish-tail; single border; white mouth; month engraved above; “辛酉拾壹年” in the middle; page number below.
- A separate “天王詔旨” section is described as red/black printing, 8 lines and 20 characters.
- Digitization year: 2015
- Place field: `Nanjing?` — preserve the question mark; the place is not certain.

These are catalogue descriptions. The project has not inspected the NYPL original image to independently verify the layout details.

NYPL's rights statement says it believes the item is public domain under United States law but has not determined status in other countries. A download interface label such as “Free to use without restriction” should not be turned into a universal worldwide legal conclusion.

## 3. NYPL image access and API status

The item page exposes choices described as 760px, 1600px, 2560px, Original, and High Res (TIF). The project has not retrieved the actual TIFF bytes, checksum, EXIF, or stable capture UUID.

NYPL URL structure documentation:
https://nypl-research.github.io/metadata-documentation/dc/url-structure/

- Item URLs use the item UUID.
- Capture URLs use the item UUID plus `?canvasIndex={capture sequence number}`.
- Capture sequence starts at zero and excludes suppressed captures.
- Capture UUIDs are not shown on the public Digital Collections item page; the documented route uses NYPL's internal Metadata Management System / DC Linker.

Legacy Repo API documentation:
https://api.repo.nypl.org/

The legacy API requires an access token and is marked deprecated from 2026-08-01; the documentation states no public API replacement is planned at that time. The current Collections API has public Swagger documentation:
https://api-collections.nypl.org/docs

The existence of public API documentation does not prove anonymous access to every endpoint, nor access to this item's original TIFF. NYPL's own client and the third-party downloader inspected during research use token configuration. No token-free bypass is assumed or attempted.

## 4. Third-party derivative mirror

GetArchive item:
https://nypl.getarchive.net/media/tai-ping-tian-guo-xin-you-shi-yi-nian-xin-li-ban-xing-tian-xia

The mirror identifies NYPL as the source but states GetArchive/PICRYL is not developed or endorsed by NYPL. It is therefore a derivative provider, not the institutional master.

Several derivative page records have been found. Current opened pages display original derivatives at 2883×3840 and an “upscale 2×” option at 5766×7680. A search snippet previously advertised 5428×7230 but redirected to a page currently showing 2883×3840. The dimensions are not stable enough to claim that a specific 5428×7230 asset was retrieved.

No image bytes, checksums, EXIF, NYPL capture UUID, or definitive capture-to-original-leaf mapping has been obtained.

## 5. Four provisional partial fragments

The project previously read four 320px thumbnail fragments from GetArchive derivatives. They are preserved in the companion CSV. The visible sequences are:

1. Fragment `getarchive-cbef83`: day 6 丁未 井 through day 13 甲寅 角.
2. Fragment `getarchive-3695e8`: day 4 戊子 奎 through day 10 甲午 参.
3. Fragment `getarchive-80190e`: day 4 丙辰 箕 through day 11 癸亥 壁.
4. Fragment `getarchive-bfee76`: day 8 己巳 危 through day 15 丙子 畢.

These are partial visible readings from derivative thumbnails, not an approved diplomatic transcription. They are not yet assigned to a named month or mapped to an NYPL capture sequence. The CSV preserves only the known fragment span, not invented missing days.

The sexagenary sequence advances consistently within each recorded span. That checks internal sequence plausibility only. It does not independently prove:
- that every character was read correctly;
- that the fragment belongs to the 1861 calendar rather than another related page;
- which lunar month it represents;
- the Gregorian date mapping;
- the identity of the underlying NYPL capture.

## 6. Separate 1859 comparison item

NYPL also records a distinct 1859 pamphlet:
https://old-digitalcollections.nypl.org/items/6d7dbc3d-d525-0082-e040-e00a18063a5e

Title: *Tai ping tian guo ji wei jiu nian hui shi ti*; B-number `b18004717`; UUID `853d8940-004e-0130-8ef3-58d385a7bc34`; shelf locator `*OVQ 09-87`; physical description 2 leaves, 24 cm.

This is not the 1861 calendar. Its catalogue layout description must not be projected onto the target 1861 item.

## 7. Current transcription status

No complete month or year transcription is approved. No daily date mapping is approved. The four CSV rows are fragment-level provisional records only.

## 8. Next verification tasks

1. Obtain NYPL capture inventory and stable capture UUIDs through an authorized route.
2. Retrieve a lawful high-resolution image and preserve exact bytes, checksum, dimensions, and metadata.
3. Map each image to original page/leaf and determine month/page role.
4. Re-read the four provisional fragments against the high-resolution image.
5. Produce a diplomatic transcription with line/column locations and uncertainty markers.
6. Independently establish the 1861 calendar's date mapping and month boundaries.
7. Cross-check day-cycle sequences against an independent calculation.
8. Add only verified cases to the historical BaZi validation fixtures.

## 9. Source list

- NYPL official 1861 item record — PRIMARY-CATALOGUE-VERIFIED.
- NYPL metadata URL-structure documentation — institutional technical documentation.
- NYPL legacy Repo API and Collections API documentation — institutional API documentation.
- GetArchive/PICRYL derivative item records — DERIVATIVE-MIRROR.
- NYPL 1859 comparison pamphlet — separate catalogue witness, not the target calendar.
