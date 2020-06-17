Here are some things to consider in designing a SWORDv3-compliant implementation.


## In-progress deposits

Deposits are considered complete as soon as they are updated without an `In-Progress: true` header.


## Dereferencing and unpacking during an in-progress deposit

It's probably best to avoid dereferencing or unpacking any files until the deposit is marked complete, to avoid race conditions with subsequent dereferencing, unpacking or deletion actions.

Consider:

1. A user uploads a large SimpleZip archive, containing a file `README.txt`
1. A user uploads a second SimpleZip archive, also containing the file `README.txt`
1. The two archives are unpacked asynchronously, with the second `README.txt` unpacked first
1. Before the first archive has finished being unpacked, the user deletes the original archive file

In this case, do we 

- delete all files with names that would have been unpacked
- note that `README.txt` came from an archive that was uploaded later, and leave it in place
- leave all the unpacked files in place

As the resulting behaviour might not be obvious to the user, an implementation might wish to unpack at the end.