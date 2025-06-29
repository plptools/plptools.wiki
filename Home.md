plptools is a set of libraries and utilities for enabling Unix systems to communicate with EPOC PDAs such as the Psion 5mx, Psion Revo and Geofox via the PDA's serial link. plptools will also work with some infrared adapters.

plptools provides a daemon, `ncpd`, which maintains a system-wide connection to your Psion, and a number of CLI tools which provide targeted functionality:

- `plpftp`—a FTP-like frontend with some extensions.
- `plpfuse`—a file system that makes the Psion's file systems available on the host.
- `plpprintd`—a print server for printing via the host.
- `sisinstall`—a SIS package installer.

plptools is packaged in Ubuntu and Debian and can be built for a number of different systems and architectures. Check out [[Builds]] for detailed instructions.