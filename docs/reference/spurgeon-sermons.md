# Spurgeon Sermons

`GET https://bible.helloao.org/api/spurgeon-sermons.json`

The API returns the URLs of the collection.

```json
{
    "id": "spurgeon-sermons",
    "title": "Spurgeon Sermons",
    "catalogUrl": "https://audio.bible.helloao.org/api/c/spurgeon-sermons/index.json",
    "languagesUrl": "https://audio.bible.helloao.org/api/c/spurgeon-sermons/languages/index.json"
}
```

-   `catalogUrl` lists the original English transcripts and recordings.
-   `languagesUrl` lists the text in every available language, including a cleaned English edition.

Every `url`, `transcript`, and `metadata` value in the collection is relative to the file that contains it.

## Original English collection

1. Fetch `catalogUrl` to get the 63 numbered volumes followed by the supplement.
2. Resolve a volume's `url` against `catalogUrl` to fetch its sermon list.
3. Resolve a sermon's `transcript`, `audio.url`, and `audio.metadata` against that volume's URL. The transcript contains the source text blocks, and audio metadata includes paragraph timing where available.

A sermon with `audio: null` has only a transcript. Audio entries with `draft: true` are AI readings pending editorial review. The catalog includes source and license information. Each sermon retains its original attribution.

## Languages

Each language has the same layout, so one client can read all of them.

```
languages/index.json
languages/{language}/index.json
languages/{language}/{volume}/index.json
languages/{language}/{volume}/{sermon}/transcript.json
```

1. Fetch `languagesUrl`. Each entry has the `language` (an ISO 639-3 code, as in `available_translations.json`), its BCP 47 `tag`, `name`, `englishName`, text `direction`, `sermonCount`, `audioCount`, and `url`.
2. Fetch the language's `url` to get its volumes, then a volume's `url` to get its sermons. Only sermons that have text in that language are listed.
3. Fetch a sermon's `transcript`.

A sermon in a volume's list looks like this:

```json
{
    "id": "the-immutability-of-god",
    "number": 1,
    "title": "La inmutabilidad de Dios",
    "englishTitle": "The Immutability of God",
    "subtitle": null,
    "scripture": "Malaquías 3:6",
    "englishScripture": "Malachi 3:6",
    "preachedOn": "1855-01-07",
    "publicationYear": 1855,
    "method": "machine",
    "model": "Qwen/Qwen3-14B-AWQ",
    "outdated": false,
    "transcript": "the-immutability-of-god/transcript.json",
    "audio": null
}
```

Its transcript contains the text:

```json
{
    "schemaVersion": 1,
    "id": "the-immutability-of-god",
    "language": "spa",
    "title": "La inmutabilidad de Dios",
    "blocks": [
        {
            "id": "p7",
            "type": "paragraph",
            "role": "section",
            "number": 1,
            "text": "I. …"
        }
    ]
}
```

-   A block's `id` is the same in every language and in the paragraph timings of the English audio metadata, so translations can be shown side by side or follow the recording.
-   `role` is `front` (number, date, and place), `text` (the Scripture text), `section` (a numbered division, with its `number`), `body`, `exposition` (the heading of the printed exposition), or `back` (hymns and readings).
-   `method` is `edited` for the English edition and `machine` for AI translations, which name their `model` and may contain mistakes. `outdated: true` means the English was corrected after the translation was made.
-   `audio` is `null` until a recording exists in that language. It has the same fields as in the original collection.

The original English text is in the public domain. Translations are dedicated to the public domain under CC0.

The collection is served from the audio host. Use a server-side client to fetch JSON when a browser's cross-origin policy blocks direct access.
