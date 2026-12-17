# Dr. Abdullah Dental Clinic, Al Olaya, Riyadh: unofficial website preview

A bilingual preview (English at `/`, Arabic at `/ar/`) for the dental clinic listed as
"Dental clinic medical consultant Dr. Abdullah" (عيادة أسنان د. عبدالله شام), Prince Abdulaziz Ibn
Musaid Ibn Jalawi Street, Al Olaya, Riyadh. Made for the clinic to review. It is not the clinic's
official site and it is not indexed (`noindex, nofollow, nocache` on both routes, plus `robots.txt`).

Built and checked on 17 December 2026.

## Facts and sources

| Fact on the page | Value used | Source |
| --- | --- | --- |
| Name | Dr. Abdullah / د. عبدالله, "Dental clinic" as the descriptor | The listing's own name field, which reads "Dental clinic medical consultant Dr. Abdullah عيادة أسنان د.عبدالله شام". The watermark on the clinic's own photographs reads "Dr ABDULLAH SHAM". The page uses the short form and keeps the full listing name here |
| Address | Suleiman bin Ali Al Sheikh, Prince Abdulaziz Ibn Musaid Ibn Jalawi Street, Al Olaya, Riyadh 11211 | Google listing address field, read 17 Dec 2026. Plus code MPR2+86, Al Olaya |
| Phone | +966 55 448 3895 | The listing's phone field. It is a mobile; there is no landline on the listing |
| WhatsApp | **No button.** No WhatsApp evidence of any kind on the listing: no wa.me link, no chat field. Phone-first, and the page says nothing about WhatsApp | Listing read 17 Dec 2026 |
| Hours | Twenty-four hours, every day of the week | The listing's hours panel, where all seven days read "نعمل على مدار 24 ساعة", read 17 Dec 2026 |
| Rating | 5.0 from 49 reviews | Google listing, 17 Dec 2026 |
| Review topics | الشكر 5, ثقة 4, انسان 4, عمله 3 (thanks, trust, a human being, his work) | The listing's own review-topic chips. Deliberately NOT used as a spine: 49 reviews is too thin for counts, so the page says what the words are and does not print the numbers |
| Photographs | The treatment room, a second room, and five before-and-after clinical pairs | **The clinic's own photographs**, published by it on its Google listing, each carrying its own "Dr ABDULLAH SHAM" watermark |
| Web presence | No website field on the listing. No site found by name-slug or exact-phone search | Listing read 17 Dec 2026 |

Google Maps place: https://www.google.com/maps/place/Dental+clinic+medical+consultant+Dr.+Abdullah+%D8%B9%D9%8A%D8%A7%D8%AF%D8%A9+%D8%A3%D8%B3%D9%86%D8%A7%D9%86+%D8%AF.%D8%B9%D8%A8%D8%AF%D8%A7%D9%84%D9%84%D9%87+%D8%B4%D8%A7%D9%85%E2%80%AD/data=!4m7!3m6!1s0x3e2f1dd215632879:0xf86f8186e0548b69!8m2!3d24.6908535!4d46.7005275!16s%2Fg%2F11fkrv2_g7

### The before-and-after section on this page is the clinic's, not ours

This is the only page in the set whose pairs are real. Every pair was published by the clinic on its
own Google listing and carries its own watermark, so the page reproduces them with the source named
and says plainly that they are clinical close-ups. Nothing was drawn or generated for this page, and
the shared illustration set is not used here at all.

### Review quote

Dr Dalia, a dentist and a Google Local Guide, a week ago: the opening of a longer review, quoted as
written in Arabic and marked on the page as an excerpt. Her full review is the most effusive on the
listing, which is why only the opening is used and the rest is described rather than quoted. The
English route carries a rendering labelled as a translation.

### The admission on the page

One plain statement in the body: the listing has no website field and names no treatments beyond the
photographs. Both are claims about the listing, which is what was read.

## Layout and build

    python3 build.py "/abdullah-dental-clinic" ~/work/build-abdullah

The page opens on a dark band, because the clinic's one unusual fact is that it never closes, and
that is the only page in this set that can carry a night hero honestly. Palette comes from its own
photographs: cold white treatment rooms, pale floor, the deep teal of the artwork on the wall. The
hours are a clock block rather than a seven-row table, since all seven days say the same thing.

Photographs in `photos/` are the clinic's own, from its listing, cropped. Fonts are self-hosted in
`fonts/`. The build wraps every Arabic-Indic numeral run in a nowrap span and fails if any bare run
reaches the page.
