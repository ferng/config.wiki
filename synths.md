General notes about synths

# EA1

## backup
1. Get interface name `amidi -l`
2. Listen for sysex dump `amidi -p hw:3,0,0 -t 10 -r electribe.syx`
3. Trigger sysex dump from EA1: 
* Select midi dump
* Select All
* Press Play

## restore
1. Get interface name `amidi -l`
2. Listen for sysex upload on EA1: 
* Select midi dump
* Select All
3. Trigger sysex upload `amidi -p hw:3,0,0 -s electribe.syx`
