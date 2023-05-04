
#!/bin/bash

#### Etablissement des variables
getdisknaa=`ls /vmfs/devices/disks/naa*`
getsectors=`partedUtil getptbl $getdisknaa | tail +2 | cut -d" " -f4`
DSsectors=`expr $getsectors - 10000`

#### On definit la definition du datastore

partedUtil setptbl $getdisknaa gpt "1 2048 $DSsectors AA31E02A400F11DB9590000C2911D1B8 0"

#### Formatage du datastore
chain=":1"
partdisknaa=$getdisknaa$chain


vmkfstools --createfs vmfs6 --blocksize 1m -S DATASTORE-VM $partdisknaa