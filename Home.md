Welcome to the HooRex wiki!

HooRex extracts and presents dependency information available from a SlackBuilds.org ("slackbuilds") file system tree i.e. a local clone of [git://slackbuilds.org/slackbuilds.git](git://slackbuilds.org/slackbuilds.git) 

The name _HooRex_ is a corruption of the question _who requires?_ Running the hoorex executable with a package name as an argument aims to show who requires that package. Thus, running:

    _hoorex speex_ 
will return the names of packages in the repository which list the package _speex_ as a direct dependency i.e. it appears in their respective .info files.