#### Boost Properties


| Property | Description | Notes |
| --------  | ----------- |--- |
| boost_http_host | Host for app endpoint | |
| boost_http_port | HTTP port for app endpoint | |
| boost_http_securePort | HTTPS port for app endpoint | |
| boost_db_url | URL for database instance | (Use this or *boost_db_databaseName*, not both)|
| boost_db_user | Userid used for app connection to database | |
| boost_db_password | Password used for app connection to database | |
| boost_db_databaseName | Location of database instance | (Use this or *boost_db_url*, not both)|
| boost_db_* | Additional datasource properties (i.e. boost_db_maxPoolSize) | |
| libertyRuntimeVersion | The version of liberty you'd like to run with if you are not interested in using the latest version. | This is optional. Example: -DlibertyRuntimeVersion=19.0.0.9. By default the latest runtime version will be used | |