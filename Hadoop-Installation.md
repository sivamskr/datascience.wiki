
Install Java
Install Hadoop
Start daemon services (StartAll.sh)  - Name Node and Data Node
  - every time you start Name Node
    it will read fsimage and edits and applies fsimage to edits. Now this is updated and fsimage is freshly created and the old one is truncated. [Only when name node start]

