## SEAL: SEAndroid Analytics Library for live device analysis

SEAL is a SEAndroid live device analysis tool. It can perform policy analysis on Android devices (real or emulated) connected through ADB.
Devices must be rooted or running a debug build. Running the tool on a non-rooted production device will yield incomplete results.
```
usage: seal [-h] [--adb ADB] [--device <DEVICE>]
               {polinfo,files,processes} ...

positional arguments:
  {polinfo,files,processes}
                        sub-command help
    polinfo             Show policy info from device
    files               List all files on the device
    processes           List all processes on the device

optional arguments:
  -h, --help            show this help message and exit
  --adb ADB             Path to your local root adb if not in your $PATH
  --device <DEVICE>     Specify a device to work with
```

The tool offers functionality through a set of subcommands. The current ones are:

* [polinfo](#polinfo) - view policy statistics from a connected device
* [files](#files) - list files on the device, optionally filtering to show only files a specific process has access to
* [processes](#processes) - list processes on the device, optionally filtering to show only processes that have access to a specific file/path

A graphical frontend to the SEALv1 tool is available as [SEALX](sealx). An equivalent graphical tool for SEALv2 is in the works.

## polinfo
The `polinfo` tool shows policy statistics (like `seinfo --stats` from [SEtools](https://github.com/TresysTechnology/setools3/wiki#secmds)), from a connected device or a provided policy file.
```
usage: seal polinfo [-h] [--policy <FILE>]

optional arguments:
  -h, --help       show this help message and exit
  --policy <FILE>  Show policy info from <FILE>
```

## files
The `files` tool lists files on a connected device. Its main purpose is to list files that a given process can access.

```
usage: seal files [-h] [-Z] [--process <PROCESS>] [--pid <PID>]
                     [--permissions] [-o OUT]

optional arguments:
  -h, --help           show this help message and exit
  -Z, --context        print the context of each file
  --process <PROCESS>  List files that process named <PROCESS> can access
  --pid <PID>          List files that process with PID <PID> can access
  --permissions        Print SELinux permissions for every file
  -o OUT, --out OUT    Write the file list to a file

```

## processes
The `processes` tool lists processes on a connected device. Its main purpose is to list processes that can access a given file/path.
```
usage: seal processes [-h] [-Z] [--file <FILE>] [--path <PATH>]
                         [--permissions] [-o OUT]

optional arguments:
  -h, --help         show this help message and exit
  -Z, --context      print the context of each process
  --file <FILE>      List processes that can access file <FILE>
  --path <PATH>      List processes that can access files under path <PATH>
  --permissions      Print SELinux permissions by each process on each file it
                     has access to
  -o OUT, --out OUT  Write the process list to a file
```
