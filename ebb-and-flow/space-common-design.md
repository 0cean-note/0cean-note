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
- For public documents, the basic style is that explanations for human readers are written in Japanese, while the spec handed to an AI is written in English.
- The Japanese originals are kept by the author alone and are not published. What is published is the English version and the Japanese explanation (the README).

## Data handling

- A record keeps only the range the owner actually stated, and items the owner did not state stay unset.
- Missing information, such as a time or a value, is never invented by guessing.
- A failed fetch is recorded as a failure, and it is never confused with there having been no information.
- External information is cached inside the space at fetch time, and opening the page never fetches it again.
- Duplicates on a re-fetch are detected by a defined key set and merged into one record.
- No information that identifies an individual is included, in shared documents or in the display.

## Display rules

- The main content sits at the top so what the owner wants to see is seen first, and management displays sit at the bottom.
- Explanatory text is kept to a minimum, and no usage hints or spec notes are placed on screen.
- Sections are separated by spacing rather than divider lines, and spacing stays compact overall.
- A space that has an update row fixes a single row at the bottom of the screen, with the last updated time and an update button.
- The update button is a pill filled with the accent color and bold, and it shows an updating label while pressed.
- A note summarizing what an update did is not shown on screen.

## Images

- An image is attached only when one was actually confirmed on the source page.
- An image is never displayed by hotlinking an external URL, and it is stored inside the space after being fetched.
- When no image can be confirmed, no substitute image is used, and the image frame itself is not rendered.
- A fetched image is checked for completeness, and a broken image is not stored.

## How specs are written and referenced

- The chapter structure of an individual spec follows the space spec template.
- Shared rules live in this document and in each area's definition documents, and an individual spec does not repeat them.
- An individual spec names the documents it references by both a relative link and a file name when they live in the same repository, and by the document's URL and file name when they live in another repository.
- The top of an individual spec carries a list of the documents to be read as a set with it.
- Immediately after that list, the spec carries one sentence stating that all referenced documents are retrieved and read in full before implementation begins.
- When publishing, the spec and the documents it references are placed together in one folder or repository, or split across repositories that reference each other, so that the whole set can be followed from a README that lists the set. That README also states that the referenced documents are read as part of the set.
- When sharing with a person, the URL of the folder or repository that carries the set list is handed over, rather than the URL of a single file.
- A reference URL into another repository is fixed once the repository name and the placement are decided, even before anything is uploaded. References are written in advance so that everything is ready together, and publishing is then done in one short stretch.
- Within one file, punctuation style is kept consistent.

## Prerequisites

- Retrieve and read all referenced design documents in full before implementation.
- If any required document cannot be retrieved, stop implementation and report which document is missing.
- Do not infer or invent the contents of unavailable documents.
- In case of conflicting requirements, apply the more specific design specification.
