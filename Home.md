# Pi Down2BareMetal, Wiki.

This wiki will contain documentation related to the baremetal play projects, that each build on the last.

This project is just a simple way to get a base for an Operating System going, though could be used for other Bare Metal projects using the RPi Single Board Computers.

In the form presented the project exports a very simple API for use by applications, libraries, and drivers.  For each section I will first post some documentation on the wiki of how it works, then I will begin working on the section in question.

## API:

The Kernel/Exec API is accessed by SWI #n calls where n is the system call number.  This is just a quick list, more document on each will be added to other pages as this progresses.

The SWI's implemented in the kernel/Exec will be (subject to change):

SWI Number   | C Equilivent. 
-------|---------
SWI 0x040000 | struct Library OpenLibrary(char *name, ULONG ver);
SWI 0x040001 | void CloseLibrary(struct Library *lib);
SWI 0x040003 | void RemLibrary(struct Library *lib);
SWI 0x040004 | .
SWI 0x040005 | .
SWI 0x040006 | .
SWI 0x040007 | ULONG MakeFunctions(void *target, void *fns[], void *fnDisp);
SWI 0x040008 | .
...          | ...
SWI 0x04FF00 | ULONG AddSWIHandler(UBYTE Chunk, void (*Handler)(ULONG SwiNum, ...); //Must be library calling.
SWI 0x04FF00 | ULONG RemSWIHandler(UBYTE Chunk); //Must be same library calling as handler is in.

This list is a work in progress.

Higher level features are provided for by library calls.   I will add a list of available libraries and calls as they come into existence.