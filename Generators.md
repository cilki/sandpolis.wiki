# Table of Contents
1. [Installation Artifacts](#1-installation-artifacts)
	1.1. [Installers](#1-1-installers)
	1.2. [Downloaders](#1-2-downloaders)
	1.3. [Tokens](#1-3-tokens)
2. [Generators](#2-generators)
	2.1.[Generator Queue](#2-1-generator-queue)
	2.2.[Generator Configs](#2-2-generator-configs)

Sandpolis is compatible with many different platforms and therefore needs to have a flexible approach to client installation. A `Generator` is a routine which produces some installation artifact according to a supplied configuration (`GenConfig`). This installation artifact is then used to install the Sandpolis client on a remote system.

#### 1 Installation Artifacts
At minimum, installation artifacts contain configuration and settings for the client. Usually, installation artifacts will also contain the actual client code and be runnable on the remote system.

###### 1.1 Installers
An installer contains the full client codebase and is runnable on the remote system. Upon execution, the installer sets up the base directory according to its configuration and executes the client. If the target directory already contains an installation, the old installation is overwritten.  In an automated upgrade scenario, this operation poses no risk to data stored in the old client's database because this data would have been already flushed to the server. A manual upgrade could destroy data cached in the client database and is therefore not recommended.

Advantages
- Simple
- Does not require Internet access during installation

Disadvantages
- File size is large
- File transfer may be inconvenient

Examples
- Runnable Jar files (.jar, .war, .ear)
- Windows portable executables (.exe, .msi)
- Scripts (.sh, .rb, .py, .bat, ...)

###### 1.2 Downloaders
Downloaders are similar to installers except dependencies must be downloaded upon execution. This can drastically reduce the size of the resulting installation artifact. Remote dependencies must be located in a Maven repository and not downloaded from the Sandpolis server.

Advantages
- Smaller file size

Disadvantages
- Requires Internet access during installation
- File transfer may be inconvenient

Examples
- Runnable Jar files (.jar, .war, .ear)
- Windows portable executables (.exe, .msi)
- Scripts (.sh, .rb, .py, .bat, ...)
	
###### 1.3 Tokens
A token is an artifact which only contains the client configuration and cannot be executed by itself. When provided to a generic installer, the token allows the client to be installed on the remote system.

Advantages
- No files are transferred

Disadvantages
- More user interaction is required

Examples
- Barcodes for use on Android, IOS, etc...

#### 2 Generators
All installation artifacts are first generated on the server using a generator and then transferred to the requesting viewer (or client in the case of an automated upgrade). 

####### 2.1 Generator Queue
Since performing a generation is an infrequent task, the server maintains a simple queue of requests (generation configs) and fufills them serially. If the queue becomes full, incoming requests are dropped.

####### 2.2 Generator Configs
A `GenConfig` specifies what type of generator should process it, any necessary options for that generator, and where to direct the resulting installation artifact. `GenConfigs` are implicitly created on the viewer from the graphical interface.
