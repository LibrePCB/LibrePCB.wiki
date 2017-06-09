LibrePCB currently uses XML as file format.

Many people have asked about other file formats, like JSON. We're open to change, if another format is clearly superior.

# Goals

- 1: The format MUST work nicely with version control (so no binary formats)
- 2: The format SHOULD be simple
- 3: There SHOULD be a canonical version of that file format, so that different generators will generate identical files
- 4: Libraries for this format SHOULD be available for various languages and systems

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

## YAML

YAML is a superset of JSON. It is quite flexible, but that might make it less well-suited for a storage format (as opposed to a configuration format).

Goals:

- 1: Yes
- 2: Differing opinions. Definitely less simple than JSON.
- 3: No
- 4: Yes

## S-Expressions

A format could be based on s-expressions as structure.

For an example, see the new KiCAD [`.kicad_mod` format](https://github.com/coredump-ch/particle.pretty/blob/master/photon_p1.kicad_mod).

- 1: Yes
- 2: Yes
- 3: [Yes](https://en.wikipedia.org/wiki/Canonical_S-expressions), but looks ugly
- 4: No, but trivial to implement

## Custom format

That would be the most flexible options, but we'd have to write our own parser (with potential for bugs and security issues). Also, no support from other languages, no syntax higlighting, etc.

- 1: Yes
- 2: Can be made simple
- 3: Can be designed that way
- 4: No, would have to be implemented