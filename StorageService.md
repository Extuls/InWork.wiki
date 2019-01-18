StorageService acts as a gate to data stores for this service's internals. StorageService should be utilized by both the internal parts of the script and plugins to ensure low data store usage. When the service and all plugins follow this rule, the script guarantees a maximum of `(1*numberOfPlayersInServer) + 1` SetAsync calls per minute.

## API

### Functions

