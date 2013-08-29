Files that need to be stored in OpenEyes should make use of the ProtectedFile model. The has a controller for viewing, and helper functions for creation and storage. 

    // create a protected file to write
    $protectedfile = ProtectedFile::createForWriting("testfile.txt");
    file_put_contents($protectedfile->getPath(), "Sample file content\n");
    $protectedfile->save()

    // create a protected file by copying a file from the local filesytem
    $copied_pf = ProtectedFile::createFromFile("/file/to/path/test.txt");
    // file will be copied in beforeSave method of the model
    $copied_pf->save();

    // generate a link to download the file
    echo $copied_pf->getDownloadURL();

    //image file thumbnails
    if ($protectedfile->hasThumbnail()) {
        echo '<img src="' . $protectedfile->getThumbnail("80x40") . '" width="80" height="40" />';
    }
