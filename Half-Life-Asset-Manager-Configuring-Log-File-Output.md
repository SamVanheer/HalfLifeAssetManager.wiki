[[< Back to Half-Life Asset Manager|Half-Life-Asset-Manager]]

Half-Life Asset Manager can output log information to a file. To enable this, add the command line parameter `--log-to-file` to the command line.

Create a desktop shortcut to add this when launching the program directly.

Log output will be written to `Half-Life Asset Manager/bin/HLAM-Log.txt`. The file is cleared on startup.

### Configuring logging categories

Qt uses logging categories to filter log output. To control which categories are enabled, create a file called `qtlogging.ini` in `Half-Life Asset Manager/bin` and add the following:
```
[Rules]
```

Now add logging rules below this section, for example:
```
[Rules]
qt.qpa.gl=true
```

This will enable the logging category for OpenGL.