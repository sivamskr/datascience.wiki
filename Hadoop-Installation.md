
* Install Java
* Install Hadoop
* Start daemon services (StartAll.sh)  - Name Node and Data Node
  - every time you start Name Node
    it will read fsimage and edits and applies fsimage to edits. Now this is updated and fsimage is freshly created and the old one is truncated. [Only when name node start]

Secondary Name Node/Check point server:
This reads the edits and updates the fsimage periodically to switch as a Name Node quickly in case of Name Node failure.

Edge Node : Client access Name Node  through edge node

Client : machine with Hadoop software.


