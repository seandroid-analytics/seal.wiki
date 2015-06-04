## SEALX

SEALX is the graphical frontend to the [SEAL](home) SEAndroid live device analysis tool. It offers the same functionality, with added file searching.

The `Files` tab allows the user to filter files on the device by process that can access them; files can also be further filtered by searching.
Left clicking on a file shows additional file information in the right-most text box, including process permissions if filtering by a process.
Right clicking on a file brings up a menu that allows the user to copy selected text, or find all processes that can access the selected file.

[![sealx-files](img/sealx-files.png "Files") ](img/sealx-files.png "Files")

The `Processes` tab allows the user to filter processes on the device by file (or path) that they can access. If the filter string is a file, the text box will show a list of processes that can access it. If the filter string is a path, the text box will show - for every file or directory under that path - a list of processes that can access it.
Right clicking on a process brings up a menu that allows the user to copy selected text, or find all files that the selected process can access.

[![sealx-processes](img/sealx-processes.png "Processes") ](img/sealx-processes.png "Processes")
