

### Assumptions about the json object returned from the API

1. One `RetrieveEntry` has _at least one `HeadwordEntry`_
2. One `HeadwordEntry` has _at least one `LexicalEntry`_
3. Each `LexicalEntry` has one and only one 
    1. `LexicalCategory` (single object) (_must only one `LexicalCategory`_)
    2. `Entry` (array of length 1) (_must only one `Entry`_)
2. Each `Sense` if has `definitions` then _only one definition_

So far, _at least one `LexicalEntry`_ and _must only one `Entry`_ are used in the Display trait for `HeadwordEntry`.

### Examples of entries
- Two pronunciations for two lexical entries in one headword: `import`
- crossReferenceMarkers: `stele`
- Empty senses: `blubbery`, `monolatrist`
- Multiple pronunciations for the same lexical entry: `cuneiform`

### Possible mistakes in the dictionaries
#### en-us
- Audio files of entry `content`
- IPA spelling of entry `Sheetrock`