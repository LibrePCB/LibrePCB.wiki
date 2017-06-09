LibrePCB currently uses XML as file format.

Many people have asked about other file formats, like JSON. We're open to change, if another format is clearly superior.

# Goals

- The file format should work nicely with version control (so no binary formats)
- The file format should be stable (so parsing it and writing it again should result in the same file)
- Ideally: There should be a canonical version of that file format, so that different generators will generate identical files