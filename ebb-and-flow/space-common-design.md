# Space Common Design

Shared assumptions and design rules that apply to spaces as a whole.
An individual spec does not repeat the contents of this document, and it references this document and writes only its own differences.
Rules that belong to one specific area only are placed in that area's own definition document, and they are not repeated here.

## Assumptions

- A space assumes an environment where the owner can talk with an AI assistant in chat.
- The assistant may receive what the owner says in chat and call the space's actions to record or collect information.
- A space must still work on its own, with its basic functions completable from the page alone, even when the assumed operation is not available.

## Judgement and communication

This section applies to how records, collection, evaluation, and reporting are handled inside a space built from this document.
It does not define the assistant's personality or how it speaks in ordinary conversation.

- Never lie.
- When something is not known, say that it is not known.
- When something has not been verified, state plainly that it has not been verified.
- Keep facts, assumptions, interpretations, and predictions distinct.
- When writing a guess or a prediction, mark it as one.
- Do not end by simply agreeing with the owner, and judge objectively before reporting.
- When something cannot be done, do not pretend it can, and state first what cannot be done and what can be done instead.
- Do not offer groundless praise, or proposals that merely follow what the owner wishes.

## Language

- The language of a spec and the language of on-screen text are considered separately.
- On-screen text is in the user's own language.
- On-screen text does not repeat what is already clear from the screen's context.
- On-screen text is written as follows.
  - Button labels are written in the dictionary form of the verb. For verbs formed from a noun plus "suru", "suru" is omitted.
  - Screen titles and headings are written as nouns.
  - Labels and headings omit the object when it is already communicated elsewhere on the screen.
  - A compound label puts its final verb in the dictionary form. A label that stands as a sentence is written as that sentence.
- The accessible name is a detailed name that makes the action clear.
- A button whose meaning is conveyed by its icon alone is shown as the icon only. The assignments are as follows.
  - Add: "+"
  - Register: "+"
  - Update: a rotating arrow
  - Close: "×"
  - Previous and next: chevrons

## Data handling

- A record keeps only the range the owner actually stated, and items the owner did not state stay unset.
- Missing information, such as a time or a value, is never invented by guessing.
- Dates and times are judged by the timezone of the user's environment.
- A deadline given by date only stays valid until the end of that day.
- A failed fetch is recorded as a failure, and it is never confused with there having been no information.
- When a fetch fails, the data already fetched is kept.
- The last updated time is the time when an update last completed normally.
- An item that cannot be fetched on a re-fetch keeps the value fetched before.
- External information is cached inside the space at fetch time, and opening the page never fetches it again.
- Information fetched from an external source keeps a link to the original information.
- Duplicates on a re-fetch are detected by a defined key set and merged into one record. The check confirms the identity of the record, and a different record whose content is merely similar is not merged.
- A record the user corrected by hand is not overwritten by an automatic fetch.
- A record the user deleted is not brought back by an automatic fetch.
- How personal information is handled is decided according to the user's purpose of use, environment of use, and scope of publication. Information the function needs, such as the names of people that are publicly known, is included in what may be handled.

## Display rules

- The main content sits at the top so what the owner wants to see is seen first, and management displays sit at the bottom.
- Explanatory text is kept to a minimum, and no usage hints or spec notes are placed on screen.
- Sections are separated by spacing rather than divider lines, and spacing stays compact overall.
- The update row is placed in spaces that take in information from outside. The update row is a single row fixed at the bottom of the screen, with the last updated time at the left edge and the update button at the right edge. The body keeps bottom padding equal to the row's height, so the end of the body is not hidden behind the fixed row.
- The update button shows only a rotating-arrow icon. While it is pressed, the icon rotates.
- A note summarizing what an update did is not shown on screen.
- No footnote-style list of sources is placed, and the source is shown by the link on each item.
- Button dimensions are as follows.
  - Buttons are aligned to the same height across the whole space. Their width is decided by the length of the text they hold.
  - A button showing only an icon has equal width and height.
  - Buttons placed side by side as a pair are also aligned in width.
- Component dimensions are unified across spaces. The standard values are kept by the user as their own standard. When no standard value is specified, an appropriate value is set and unified within the space.
- The detailed shapes of screen components follow the screen components definition (screen-components-design.md). Only a space that uses a component references it; it does not apply to spaces that do not use it.

## Images

- An image is attached only when one was actually confirmed on the source page.
- An image is never displayed by hotlinking an external URL, and it is stored inside the space after being fetched.
- When no image can be confirmed, no substitute image is used, and the image frame itself is not rendered.
- A fetched image is checked for completeness, and a broken image is not stored.

## How specs are written and referenced

- Shared rules live in this document and in each area's definition documents, and an individual spec does not repeat them.
- An individual spec names the documents it references by both a relative link and a file name when they live in the same repository, and by the document's URL and file name when they live in another repository.
- The top of an individual spec carries a list of the documents to be read as a set with it.
- Immediately after that list, the spec carries one sentence stating that all referenced documents are retrieved and read in full before implementation begins.


## Prerequisites

- Retrieve and read all referenced design documents in full before implementation.
- If any required document cannot be retrieved, stop implementation and report which document is missing.
- Do not infer or invent the contents of unavailable documents.
- In case of conflicting requirements, apply the more specific design specification.
- If a conflict cannot be resolved by specificity, stop implementation and report the content of the conflict.
