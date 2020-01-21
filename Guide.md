*The following section describes the usage of the TyphonDL toolset. It is
assumed that user has already downloaded and installed the various tools
and plugins needed and created a TyphonML model*

At this point, the class design has finished and the Typhon DL model can
be created. To do so, right click on the generated .xmi (or .tmlx) file
and select **TyphonDL -\> Create TyphonDL Model** (see Figure 1).

![](https://github.com/typhon-project/typhondl/blob/master/documentation/wiki/1.png)

**Figure 1** Creating TDL file

A Wizard opens (see Figure 2) and prompts the user to enter a name for
the Typhon DL file, to choose a technology (either Docker Compose or
Kubernetes with Docker containers[1]), to decide if the Typhon Data
Analytics component will be included and to enter the access point to
the Typhon API. Default for Docker Compose is *localhost:8080.* For
Kubernetes the IP address of the cluster (when using minikube it can be
obtained after starting the local minikube cluster by \$minikube ip) has
to be entered and the given port (30061) has to be used. On the second
page of the wizard, a panel for each database (taken from the previously
created ML model) is displayed. Here the actual database management
system (e.g. MariaDB or MySQL) can be chosen or the path to a previously
defined TyphonDL database model can be given by checking the **Use
existing file** checkbox and entering the path. If the Typhon Data
Analytics component is used, there is a third page to configure the
Kafka and Zookeeper.

![](https://github.com/typhon-project/typhondl/blob/master/documentation/wiki/2.png) ![](https://github.com/typhon-project/typhondl/blob/master/documentation/wiki/3.png)

**Figure 2** TDL file options

Click **Finish** and .tdl files are generated. There is a main model
file named TestDL.tdl (see Listing 1) for the purposes of this guide in
which the containers are defined. If additional container options are
needed (e.g. restart) they can be added as Key-Value Pairs or Lists to
the model inside **container** (e.g. restart = always;). In the current
version, every keyword entered inside **container** is either checked
against the [Compose file version 3 reference](https://docs.docker.com/compose/compose-file/) or [Kubernetes API Reference Docs Deployment v1 apps](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.16/\#deployment-v1-apps), so only valid keywords can be
used. **Note: at the moment the Typhon API needs the containers to have
a hostname, so the Key** hostname **must not be altered.**

```
import Test.tmlx
import DocumentDatabase.tdl
import RelationalDatabase.tdl
import dbTypes.tdl
containertype Docker
clustertype DockerCompose
platformtype localhost
platform platformName : localhost {
	cluster clusterName : DockerCompose {
		application Polystore {
			container DocumentDatabase : Docker {
				deploys DocumentDatabase
				ports {
					target = 27017 ;
					published = 27018 ;
				}
				hostname = localhost ;
			}
			container RelationalDatabase : Docker {
				deploys RelationalDatabase
				ports {
					target = 3306 ;
					published = 3306 ;
				}
				hostname = localhost ;
			}
		}
	}
}
```
**Listing 1** The generated TestDL.tdl, this is the main model file.

Additionally there is a model file for the definition of the DBMS
(**dbtype**, see Listing 2) in which the default image is given. Per
default, TyphonDL uses the latest official image from
<https://hub.docker.com/>.

```
dbtype mongo {
	default image = mongo:latest ;
}
dbtype mysql {
	default image = mysql:latest ;
}
```
**Listing 2** The generated template for dbTypes.tdl

Furthermore, there is a model file for each database (see Listing 3 and
Listing 4). Here specific database configurations like the environment
can be given. If needed, enter the information required in the various
files, e.g. image names, ports, usernames etc.

```
database DocumentDatabase : mongo {
	environment {
		MONGO_INITDB_ROOT_USERNAME = admin ;
		MONGO_INITDB_ROOT_PASSWORD = admin ;
	}
}
```
**Listing 3** The generated template for DocumentDatabase.tdl

```
**database** RelationalDatabase : mysql {
	environment {
		MYSQL_ROOT_PASSWORD = example ;
	}
}
```
**Listing 4** The generated template for RelationalDatabase.tdl

The last step is the creation of the deployment scripts based on the
TyphonDL model. Right click on the main Model file (TestDL.tdl) and
Select **Typhon DL -\> Generate Deployment Scripts**.

![](https://github.com/typhon-project/typhondl/blob/master/documentation/wiki/4.png)

**Figure 3** Sample Project files after model XMI file generation

This action will add a folder containing a **TestDL.xmi** and a
docker-compose.yaml or poylstore.yaml (for Kubernetes) for each
**application** (compare with Figure 3).

[1]: Only very basic functions of Kubernetes are supported so far.
