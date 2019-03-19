The `.dokreplayx` format is a binary file format for storing replay data as one file.

| Field Name    | Length          | Description
| ------------- | --------------: | -----------
| Layout Length |         (LE) 4B | The length of the layout field in bytes
| Patch Length  |         (LE) 4B | The length of the patch field in bytes
| Reserved      |         (NA) 8B | Reserved
| Layout        | [Layout Length] | The UTF-8 encoded layout data
| Patch         |  [Patch Length] | The UTF-8 encoded patch data
