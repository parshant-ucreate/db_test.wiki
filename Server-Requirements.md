## Server Requirements

 - 512 Mb RAM ( minimum )
 - [PHP](#php) ( >= 7.1.3  )
 - [PostgreSQL](#postgresql)
 - [Crontab](#crontab)
 - [pgBadger](#pgbadger)

## PHP

PHP (recursive acronym for PHP: Hypertext Preprocessor) is a widely-used open source general-purpose scripting language that is especially suited for web development and can be embedded into HTML.

Download it from the official PHP resource: [Click here](https://www.php.net)

## PostgreSQL

PostgreSQL is a powerful, open source object-relational database system with over 30 years of active development that has earned it a strong reputation for reliability, feature robustness, and performance.

There is a wealth of information to be found describing how to [install](https://www.postgresql.org/download/) and [use](https://www.postgresql.org/docs/manuals/) PostgreSQL through the [official documentation](https://www.postgresql.org/docs/10/index.html). The PostgreSQL community provides many helpful places to become familiar with the technology, discover how it works, and find career opportunities. 

## Crontab

Cron is a system daemon used to execute desired tasks (in the background) at designated times. 

A crontab file is a simple text file containing a list of commands meant to be run at specified times. It is edited using the crontab command. The commands in the crontab file (and their run times) are checked by the cron daemon, which executes them in the system background.

To install and setup crontab follow the following link.
 
https://help.ubuntu.com/community/CronHowto

After setup the crontab just add the following commands in crontab.
  >
    * * * * * /usr/bin/php7.3 {path to project directory}/artisan schedule:run 1>> /dev/null 2>&1
    * * * * * /usr/bin/pgbadger --prefix '%t [%p]: [%l-1] user=%u,db=%d,app=%a,client=%h ' /var/log/postgresql/postgresql-10-main.log  -o /var/www/html/ab.html >/dev/null 2>&1
  
## pgBadger

pgBadger is a PostgreSQL log analyzer built for speed with fully detailed reports and professional rendering. It outperforms any other PostgreSQL log analyzer. 

To install and setup pgBadger follow the following link.

http://pgbadger.darold.net/#download

After installing the pgbadger you have to make some changes in postgresql.conf file located at 
 >
    /etc/postgresql/{postgresql version}/main/ postgresql.conf

And search the keywords and replace with the following line:

 > 
    listen_addresses = '*'		# what IP address(es) to listen on;
    #wal_level = minimal			# minimal, archive, hot_standby, or logical
    #hot_standby = off			# "on" allows queries during recovery
    log_destination = 'stderr'		# Valid values are combinations of
    #logging_collector = on		# Enable capturing of stderr and csvlog
    #log_directory = 'pg_log'		# directory where log files are written,
    log_min_duration_statement = 0	# -1 is disabled, 0 logs all statements
    log_checkpoints = on
    log_connections = on 
    log_disconnections = on
    log_duration = off
    log_error_verbosity = default		# terse, default, or verbose messages
    log_hostname = on
    log_line_prefix = '%t [%p]: [%l-1] user=%u,db=%d,app=%a,client=%h '
    log_lock_waits = on			# log lock waits >= deadlock_timeout
    log_statement = 'all'			# none, ddl, mod, all
    log_temp_files = 0			# log temporary files equal or larger
    log_autovacuum_min_duration = 0	# -1 disables, 0 logs all actions and
    lc_messages = 'C'			# locale for system error message





 
