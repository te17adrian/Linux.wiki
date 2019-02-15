## man

Mandatory or optional arguments to long options are also mandatory or optional for any corresponding short options.

## kill

Kill is a shellbuiltin for two reasons: it allows job ids to be used instead of process ids, and allows processes to be killed if the limit on processes that you can create is reached.

Options:

* -s sig: SIG is a signal name

* -n sig: SIG is a signal number

* -l: List the signal names; if arguments follow 'l' they are assumed to be signal numbers for which names should be listed

* -L: Synonym for -l

## top 

Task manager like program for monitoring programs.

## shutdown

Shut down the system

Options:

* -H: Halts shutdown

* -P: Power off instantaneously

* -r: Reboots

* -h: Same as -P

* -k: Don't shutdown only send warnings

* --no-wall: Don't send any messages

* -c: Cancel pending shutdown 

## apt-get

Command for for retrieval of packages and information from sources for installation. 

Options:

* update: Retrieve update packages

* upgrade: Install update packages

* install: Install new packages

* remove: Remove packages

* purge: Purges packages and config files 