# Command Logging and Progress
- [Introduction](#introduction)
- [GAM Configuration](gam.cfg)
- [Command Logging](#command-logging)
- [Command Progress](#command-progress)

## Introduction
Starting with version 6.07.00, GAM can log its commands to a file.

## Command Logging
The following keywords in `gam.cfg` control logging of GAM commands.
```
cmdlog
        Path to GAM Log file
        Default: ''
cmdlog_max_backups
        Maximum number of backup log files
        Default: 5
        Range: 1 - 10
cmdlog_max_kilo_bytes
        Maximum kilobytes per log file
        Default: 1000
        Range: 100 - 10000
```

If `cmdlog` specifies a relative file path, it is appended to `config_dir` in the current section if defined or `config_dir` in DEFAULT.
This makes it easy to have distinct log files when you have multiple clients/tenants defined in `gam.cfg`

You use the `cmdlog_max_kilo_bytes` and `cmdlog_max_backups` values to cause the log file to rollover at a predetermined size.
When the log file is nearly `cmdlog_max_kilo_bytes` in length, it is closed and a new log file is silently opened for output.
The system will save old log files by appending `.N`, to the filename. For example, with a `cmdlog_max_backups` of 5 and a base log file name of gam.log, you would get gam.log, gam.log.1, gam.log.2, up to gam.log.5.
The log file being written to is always gam.log. When this log file is filled, it is closed and renamed to gam.log.1, and if files gam.log.1, gam.log.2, etc. exist, then they are renamed to gam.log.2, gam.log.3 etc. respectively.

Commands are logged at completion with a timestamp, return code and the command line
```
2021-08-01T08:40:30.777-07:00,0,/Users/admin/bin/gamadv-xtd3/gam info domain
```

Commands that generate sub-commands, `gam batch|tbatch|csv|loop`, log the initial command with a return code of `*`,
the sub-command lines and the initial command with a numeric return code.
```
$ gam redirect stdout usernames.csv multiprocess redirect stderr stdout csv users.csv  gam info user ~primaryEmail fields name quick
2021-08-01T10:39:53.422-07:00,0/5,Using 5 processes...
$ more /Library/Application\ Support/GAM/RDS.org/GamCommandLog.txt 
2021-08-01T10:39:53.376-07:00,*,/Users/admin/nin/gamadv-xtd3/gam redirect stdout usernames.csv multiprocess redirect stderr stdout csv users.csv showcmds false gam info user ~primaryEmail fields name quick
2021-08-01T10:39:54.073-07:00,0,gam info user testuser3@domain.com fields name quick
2021-08-01T10:39:54.134-07:00,56,gam info user testuser2x@domain.com fields name quick
2021-08-01T10:39:54.140-07:00,0,gam info user testuser5@domain.com fields name quick
2021-08-01T10:39:54.202-07:00,0,gam info user testuser4@domain.com fields name quick
2021-08-01T10:39:54.289-07:00,0,gam info user testuser1@domain.com fields name quick
2021-08-01T10:39:54.440-07:00,0,/Users/admin/Documents/GoogleApps/GAM3/gam.py redirect stdout usernames.csv multiprocess redirect stderr stdout csv users.csv showcmds false gam info user ~primaryEmail fields name quick```
```

## Command Progress
Added the following keyword to `gam.cfg` to display sub-commands to stderr when executing `gam batch|tbatch|csv|loop`.
The commands are displayed when initiated/completed so you can monitor GAM's progress.
```
show_commands
	Display commands to stderr when executing `gam batch|tbatch|csv|loop`.
	Default: False
```
This value will be used when not overridden by the `showcmds [<Boolean>]` command line option; see [Bulk Processing](Bulk-Processing).

Sub-commands are displayed at initiation with a timestamp, index/total, 0 and the sub-command line.

Sub-commands are displayed at completion with a timestamp, index/total, return code and the sub-command line.

```
$ gam redirect stdout usernames.csv multiprocess redirect stderr stdout csv users.csv gam info user ~primaryEmail fields name quick
2021-08-01T10:35:25.784-07:00,0/5,Using 5 processes...
2021-08-01T10:35:25.810-07:00,Start,1/5,0,gam info user testuser1@domain.com fields name quick
2021-08-01T10:35:25.810-07:00,Start,4/5,0,gam info user testuser4@domain.com fields name quick
2021-08-01T10:35:25.810-07:00,Start,3/5,0,gam info user testuser3@domain.com fields name quick
2021-08-01T10:35:25.813-07:00,Start,2/5,0,gam info user testuser2x@domain.com fields name quick
2021-08-01T10:35:25.813-07:00,Start,5/5,0,gam info user testuser5@domain.com fields name quick
2021-08-01T10:35:26.452-07:00,End,1/5,0,gam info user testuser1@domain.com fields name quick
2021-08-01T10:35:26.505-07:00,End,4/5,0,gam info user testuser4@domain.com fields name quick
2021-08-01T10:35:26.549-07:00,End,2/5,56,gam info user testuser2x@domain.com fields name quick
2021-08-01T10:35:26.578-07:00,End,3/5,0,gam info user testuser3@domain.com fields name quick
2021-08-01T10:35:26.624-07:00,End,5/5,0,gam info user testuser5@domain.com fields name quick
2021-08-01T10:35:26.790-07:00,0/5,Complete
```

