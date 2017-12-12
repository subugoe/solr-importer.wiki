The web UI has several functions to prepare and start the import:

* It displays information about the configured Git repository.
* It displays information about the two configured Solr servers.
* It displays the last log output.
* It allows the user to input one or several (comma-separated) mail addresses. The next log output will be sent there.
* It allows the user to restore the Solr index from the last import (only for the live server).
* It allows the user to start the import (into one of the two Solr servers).

While the import process is executing, the current log messages are displayed. In this stage, the user can cancel the import process.
