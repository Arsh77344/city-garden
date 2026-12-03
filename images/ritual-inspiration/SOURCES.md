# Image sources

Every non-original image used on this site is recorded here: what it shows, where it
came from, and under what licence. `tools/add-stock.py` appends to this file and will
not add an image without a source URL.

Why this file exists: an image on a commercial site whose licence nobody can produce is
a liability, and the claim lands on the business rather than on whoever added it.

## The rules these entries follow

- **Licence must permit commercial use.** Pexels, Unsplash and Pixabay all do, with no
  attribution required. Credit the photographer here anyway — it costs nothing and it
  is how provenance stays traceable.
- **Never imply endorsement.** A stock photograph cannot appear in a logo or a
  trademark, and cannot be presented as a City Garden client, event or endorsement.
- **Alt text describes what the image shows**, never "at City Garden". A family that
  books on the strength of a photograph and arrives to find it was stock has a
  legitimate complaint, and it is the kind of thing people notice.
- **Prefer images without identifiable faces.** Free stock licences do not guarantee a
  model release, and a recognisable person used to advertise a business is a separate
  and larger problem. Hands, details, decor, wide shots and empty settings are safer
  and usually better for a blog header anyway.
- **Never a child's face.**

---

## Unresolved: the original eleven

These arrived in the initial commit (v12) with no licence, attribution or record of
origin, and are currently live in the Celebrations section of the home page.

`birthday-party-decoration`, `engagement-ring-exchange`, `haldi-floral-celebration`,
`haldi-flower-petals`, `mehendi-hands-celebration`, `wedding-ceremony-sparklers`,
`wedding-signing-detail`

**Status:** source unknown. Needs either provenance from whoever built v12, or
replacement with licensed images or venue photographs. Until then the exposure is real
but small — these are widely-syndicated-looking stock, not obviously agency work.

---

## Recorded images

### `blog-budget`
- **Shows:** A hand with red bangles and henna holding another hand as marigold petals and grains fall onto it
- **Source:** https://www.pexels.com/photo/12163288/
- **Platform:** pexels
- **Photographer:** Camera Treasure
- **Licence:** Pexels License -- commercial use permitted, no attribution required
- **Added:** 2026-11-21

### `blog-guests`
- **Shows:** Guests dancing at an Indian wedding reception, under marigold strings, drapes and chandeliers
- **Source:** Not established. Supplied by the site owner; the page it came from is unknown.
- **Platform:** none - not from Pexels, Unsplash or Pixabay
- **Photographer:** unknown
- **Licence:** **UNVERIFIED.** No licence is on record for this image and none could be
  produced at the time it was added. It was added on the owner's instruction, knowingly,
  after the exposure was set out. It also carries several identifiable faces, which the
  rules above advise against, and it may be AI-generated - that has not been confirmed
  either way.
- **Action:** replace with a licensed stock image or a venue photograph when one exists.
  `tools/make-card-image.py --slug blog-guests --kicker "Planning" --line "Who actually\ncomes" --theme parch`
  regenerates the brand card this replaced.
- **Added:** 2026-12-03
