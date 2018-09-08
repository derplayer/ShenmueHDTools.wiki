There are many hardcoded filenames inside the executable itself.

## Disk Filenames
The disk filenames (and parts of some filenames) are hardcoded inside the executable an get build (appended) to create the full filenames. Because this is tedious work to extract those parts and build them together, we use the real disk images and extract all filenames from these. With these filenames we can then create all the hashes and search for all the existing ones inside the disk TAD file.