## Backup:
The backup feature saves:
* reports
* findings
* templated findings
* users
* attachments

Backup is done from GUI and CLI as well (you can script/crontab/etc)
### GUI:
![backup_gui](https://raw.githubusercontent.com/dedins/Serpico-NG/master/docs/images/backup_gui.png)

### CLI:
`ruby scripts/global_backup.rb -d <destination_dir>`

The backup file is a zip containing the sqlite database (.bak) and attachments.

## Restore:
Restore process is done only from CLI

`ruby scripts/global_restore.rb -f <backup_file>`

**WARNING** This will destroy your current database!

