# Migrating a Repository Instance with or without data

This article covers the migration of a repository instance to another location, e.g. accessible by a new port and/or hostname, or a migration due to changed RESTful endpoint URLs. Depending on the used data model, some points may or may not be relevant for you. In some cases, adapting additional, related services might be necessary, e.g. if entries are referring to resources stored in the repository instance which is to be migrated, but in that case, single steps of the workflow shown below might be also applicable to the other system. 

Before staring, it is recomended to stop the repository instance in order not to lose any changes happening during the migration process. However, stopping the repsitory is technically not required in any of the following steps.

1. Database Migration

- Create a Database Dump, e.g. to file database.sql

`pg_dump -U <database_user> -h localhost <database_name> > database.sql`

- Update affected entries of the DataResource metadata in the database dump. This may concern related and/or alternate identifiers referring to the repository itself. 
  
`sed s"#<protocol_old>://<hostname_old>:<port_old>/<path_old>#<protocol_new>://<hostname_new:<port_new>/<path_new>#g" database.sql > database_new.sql`

- Update affected entries of the ContentInformation metadata in the database dump. This concerns the storage locations of the data located in the repository if a data migration is also planned. For the value of <base_path_old> refer to the 'application.properties' configuration file and the property 'repo.basepath'.

`sed s"#<base_path_old>#<base_path_new>#g" database_new.sql > database_dump.sql`

- Create a new database, either on the same machine or on the migration target machine.

`createdb -U <database_user> -h localhost <database_name_new>`  

- Restore the modified database dump to the new database.

`psql -U <database_user> -h localhost -d <database_name_new> -f database_dump.sql`

- Copy the file data to the new location if data migration is also planned. If the new repository instance resides on the same machine a simple copy is enough, otherwise, secure copy or similar tools may be used to transfer the data.

`cp -R <old_base_path>/* <new_base_path>`

- Copy the actual repository installation equivalent to the copying of the data.

`cp -R <old_repository_path>/* <new_repository_path>`

- Update the database configuration in 'application.properties', e.g. 'spring.datasource.url'

- Update the repository base path in 'application.properties', e.g. 'repo.basepath'

- Update other configuration entries in 'application.properties' affected by the migration, e.g. 'repo.plugin.repositoryBaseUrl'

- Check messaging settings and change e.g. the queue name, if the new repository instance is running on the same machine in order not to receive message addressed to other instance.

- If running as a service, create a new service configuration and install the service. The way how to install the repository as service depends on your system. The example below assumes you are using systemd services.

`cp -R /etc/systemd/system/<old_service_name>.service /etc/systemd/system/<new_service_name>.service`

- Start the new repository instance.

`service <new_service_name> start`