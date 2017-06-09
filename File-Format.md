LibrePCB currently uses XML as file format.

Many people have asked about other file formats, like JSON. We're open to change, if another format is clearly superior.

# Goals

- 1: The format should work nicely with version control (so no binary formats)
- 2: The format should be simple
- 3: Ideally: There should be a canonical version of that file format, so that different generators will generate identical files
- 4: Ideally: Libraries for this format should be available for various languages and systems

# Formats

## XML

Goals:

- 1: Yes
- 2: Not really
- 3: Yes, but not widely implemented? https://de.wikipedia.org/wiki/Canonical_XML
- 4: Yes

The format is ugly but widely used with many libraries available.

## JSON

Goals:

- 1: Yes
- 2: Yes
- 3: Not really
- 4: Yes