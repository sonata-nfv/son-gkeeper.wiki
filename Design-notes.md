This and connected pages summarise some of the design notes of [SONATA's Gatekeeper](https://github.com/sonata-nfv/son-gkeeper).

# Download package file

From [sonata-nfv/son-catalogue-repos#157](https://github.com/sonata-nfv/son-catalogue-repos/issues/157):
> Package files (son-packages) are currently identified by the a uuid (same way as descriptors are). This uuid is now included in the package descriptor meta-data when it is stored in the catalogue. It takes a new field called "son_package_uuid". Thus, every stored package descriptor now is linked to its stored package file.
>
>Regarding son-packages metadata, it includes the filename, but not necessarily using the trio name+vendor+version. Is the sender (in this case the GK) who defines the filename of the file when filling the HTTP headers of the submission, as shown below:
>
>headers[HTTP_CONTENT_DISPOSITION] = "attachment; filename=<filename>"
>
>So, if the file is 'named tc.sonata.1.0.son', then its metadata filename will be called that way. The Catalogues stores the filename internally in a field called "grid_fs_name" (due to the gridFS lib).
>Here is an example of the metadata for sonata-demo.son file (used in integration tests)
>
>[{"created_at":"2017-02-16T13:04:46.048+00:00","grid_fs_id":"58a5a36eaf8bef220b000000","grid_fs_name":"sonata-demo.son","md5":"9c8a66d5caa756bbb5d2ed4c56e27214","updated_at":"2017-02-16T13:04:46.048+00:00","uuid":"6dc04296-ea9b-4113-bf4b-8e9d2d42c9b3"}]
>
>The son-packages API does not support yet queries based on filename (it does for "grid_fs_name"). This will be addressed soon.
