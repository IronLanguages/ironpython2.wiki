# Feature Symbols

Feature Symbols (named FEATURE_{feature name}, all caps) are compilation symbols that are defined if the target platform supports a particular feature. The symbols are defined in Solutions\Common.proj file, which is included by all .csproj files that contribute to IronRuby, IronPython and the DLR build.

The following symbols are currently used:
### FEATURE_ASSEMBLY_RESOLVE
### FEATURE_BASIC_CONSOLE
### FEATURE_CODEDOM
### FEATURE_COM
### FEATURE_CONFIGURATION
### FEATURE_CORE_DLR
### FEATURE_CRYPTOGRAPHY
### FEATURE_CUSTOM_TYPE_DESCRIPTOR
### FEATURE_DBNULL
### FEATURE_ENCODING
### FEATURE_FILESYSTEM
### FEATURE_FULL_CONSOLE
### FEATURE_METADATA_READER
### FEATURE_NUMERICS
### FEATURE_PDBEMIT
### FEATURE_PROCESS
### FEATURE_REFEMIT
### FEATURE_REMOTING
### FEATURE_SERIALIZATION
### FEATURE_STACK_TRACE
### FEATURE_SYNC_SOCKETS
### FEATURE_TASKS
### FEATURE_THREAD
### FEATURE_TYPE_EQUIVALENCE
### FEATURE_TYPECONVERTER
### FEATURE_WPF