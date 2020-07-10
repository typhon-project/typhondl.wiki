*The following section describes the usage of the TyphonDL toolset. It is
assumed that the user has already downloaded and installed the various tools
and plugins needed and created a TyphonML model*

For a full description see [D3.5](https://github.com/typhon-project/internal-material/blob/master/WP3/D3.5/TYPHON_D3.5_OptimizedHybridPolystoreVMAssemblyTools_v1.1.docx)

A TyphonDL model can be created with the help of the [TyphonDL Creation Wizard](#typhondl-creation-wizard) from the ML model. The wizard uses the previously defined (default or use-case specific) [Templates](#templates) and creates a TyphonDL model file and additional model files for every database that can be edited with the [textual editor](#typhondl-editor). When the DL model is ready, the [TyphonDL Script Generator](#typhondl-script-generation) can be used to generate technology dependent deployment scripts.

### Templates
The TyphonDL plugin comes with a set of default `DB` and `DBType` templates, that can be viewed, imported, exported and edited in _Eclipse → Window → Preferences → TyphonDL → Templates_ (see Figure 1). Here, additional templates can be added, or company specific `DB` settings can be defined and used for creating a new Polystore deployment.
![](https://github.com/typhon-project/typhondl/blob/master/documentation/wiki/templates.png)

### TyphonDL Creation Wizard
To create a TyphonDL model from a TyphonML model the TyphonDL Wizard has to be started by selecting the given ML model (.xmi file) and selecting Create TyphonDL model in the Typhon context menu. 
On the first page of the wizard (see Figure 2) the name for the TyphonDL model has to be entered and a deployment technology such as Docker Compose, or Kubernetes has to be chosen from a dropdown menu. The selected technology will be included in the model in the form of `Clustertype` which is used when defining a `Cluster`.

The Analytics component (see [D5.5](https://github.com/typhon-project/internal-material/tree/master/WP5/D5.5)) can be activated and deployment scripts can be created to either run it alongside the other Polystore components, or to run it on a different machine. An already running Analytics component can also be added to the model by giving its URI. For the UI to be reachable by the API, the API URI (consisting of host and port) has to be given to the Wizard. If Swarm Mode or Kubernetes is used, it is possible to scale the stateless parts of the Polystore, i.e. the API and the QL server.

![](https://github.com/typhon-project/typhondl/blob/master/documentation/wiki/wizard1.png)

If the Analytics component is to be generated, an optional page (see Figure 3) appears after the first one. Here, the Analytics component can be configured.

![](https://github.com/typhon-project/typhondl/blob/master/documentation/wiki/wizard2.png)

TyphonML provides an XMI representation of the ML model that is parsed by the TyphonDL Wizard and that filters out the databases to be deployed by TyphonDL. For each database the second page of the wizard (see Figure 4) provides the possibility to choose one of the following options: 
1.	Use a pre-existing `DB` model file  if a file with the name _<databasename>.tdl_ exists in the project folder.
2.	Create a new `DB` model object by choosing a template from the drop down menu. 
3.	Use an existing externally running database. A `DB` model object with the flag external, an `URI` and the `DBType` of the selected template is created. 
4.	If Kubernetes is chosen on the first page, the option to use a Helm Chart  is added. Here, one of the templates already containing a `HelmList` should be chosen, their names all start with “Helm”. Otherwise a new default `HelmList` using bitnami  as Helm Repo is created.
In each of the above cases, the resulting `DB` model object is cached in the Creation Wizard for further configuration on the next pages.

![](https://github.com/typhon-project/typhondl/blob/master/documentation/wiki/wizard3.png)

### TyphonDL Editor
### TyphonDL Script Generation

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
a hostname, so the Key** `hostname` **must not be altered.**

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
database RelationalDatabase : mysql {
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
