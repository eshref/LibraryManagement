# Persist the Book Catalog in SQLite

The first Book Catalog deployment stores its data in an on-disk SQLite file. A single application instance can reopen that file after restart without operating a separate database server. The deployment needs a writable, persistent location for the file and a backup before application upgrades.
