## Deploying Yummy Recipes React App with Docker and Kubernetes through CircleCI
The necessity of applications being able to run in an easily scalable and highly available fashion is without a doubt one of the key performance indices that any app worth it's salt considers. In this regard, containerising applications and having them deployed on container orchestration engines like the Google Kubernetes Engine is growing exponentially: and with good reason. 💯 

This Wiki forms part of a set of documentation for a demo on how one can deploy application through the containers to a Kubernetes cluster on GKE. 

This wiki will follow a Q/A approach as a "vain" attempt to be interesting.

***

### You are using a custom CI image... How? Why?
As you go through the `.circleci/config.yml` file, you will notice that I am using a custom CI image. This is with the intention of bootstrapping it with all the necessary tools that will be required during the CI/CD pipeline process. 

The application I am deploying is a simple React frontend application that consumes a [Python-Flask REST api](https://github.com/indungu/yummy-rest) for the Yummy Recipes project. That said, the application requires `Node version 8.9+` and in as much as CicrleCI provides CI images for building Node based applications, I needed access to some more tools like `gcloud` CLI to facilitate easy deployment to GKE.

You can see the actual image definition of the Dockerfile I used to build this image on [this gist](https://gist.github.com/indungu/3eb8371fc7f4ef5d41e6cc97ef07aa03).

To build your own copy of the CI image run

    docker build -t <your_dockerhub_username>/<image_name>:<your_tag_of_choice> .

You can run the command below to check the integrity of the created image. Well we are the pessimistic type and we did not want to leave anything to chance as far as the integrity of our image is concerned.

    docker inspect <your_dockerhub_username>/<image_name>:<your_tag_of_choice> 

This dumps some json content to standard output. You want to check the `containerConfig` and the `Config` sections ensuring the `WorkingDir` value is the same for both. The other key point of interest should be the `Cmd` sub-section whose value should be an array. The `containerConfig` `Cmd` array will have `"CMD [\"yarn\" \"run\" \"start\"]"` as the last element of the array while the `config` `Cmd` array will just be the entries in the `CMD` section of the `Dockerfile`. If this is the case then the image did build successfully and the container will launch properly.

Once you have verified that the image is OK, push it to your docker-hub account

    docker push <your_dockerhub_username>/<image_name>:<your_tag_of_choice>

Ensure you have logged in to your docker hub account though by running

    docker login --username=<your_dockerhub_username>

***

### Okay, I get the custom image thing, but what's the deal with all the scripts in the .cirlceci folder?
You're an observant one, aren't you? Okay we'll deal with each of them one by one and then crown it with the `config.yml` file. How's that? Cool, yea?

Awesome, so where do we start?

***

### Hmmm, this base.sh script sounds like base upon all the rest are set, mind starting there?
The pleasure is all mine, plus I wouldn't really find a better place to start. The purpose of this script is quite straight forward. `Lines [1-39]` are primarily boiler plate code for declaring the interpreter we would like (the `shebang` on `line 1`) and then colours we want to display various form of outputs (`lines 2-7`) followed appropriately named messaging functions.

The first four functions `[display_info, warning, error, success]` are just for formatting the strings that are passed to them by applying the set colour to the message preceded by this thingie `====>` in the same colour.

The next set of functions are too primarily messaging/reporting functions but they implement some logic that you can have fun researching on, for the first two at-least `[is_success_or_fail, is_success]`. _But why?_ You may ask. Well, spoiler alert, they are not used too much in the consecutive scripts.

I will explain the last function in passing though just to keep the mystery alive. The `require` function basically scans the execution environment ensuring the environment variable named exists and has a value assigned to it else it exist execution until the required specific variable is provided.

Lines `[40-41]` create the variables `SERVICE_KEY_PATH` and `IMAGE_TAG`. The first is the path where the google service account file will be created and the latter is the last 6 characters of the commit ID to tag every image created during the deployment phase.

The following lines first ensure the required variables exist in the execution environment and sets the cluster namespace. These are required by the `setup_k8s.sh` script.

***

### They are? How and/or why are they needed by the setup_k8s.sh script?
Well they are first imported into the context of the script on line 4 along with all our other functions.
The script has 3 functions each of which are imported and run in the context of the last script; `deploy.sh`. So there maybe some variables used therein whose origin you'll understand when we go thought the deploy script. Okay?

First of, some context, remember me talking about the bootstrapping of my custom image, if you went throught the [Dockerfile](https://gist.github.com/indungu/3eb8371fc7f4ef5d41e6cc97ef07aa03) I used you will notice I added some tools like `Docker`, `kubectl`, `rok8s` and `gcloud`. Keep that in mind as we go through this and the last script.

There are only three functions in this script two of which are basically creating files used by `rok8s` and `kubectl` to lint the deployment files and finally to create the pods and services on the cluster.

> Ow, yea, the cluster was already created on GKE. You can follow the guide on how setup and access a cluster on the Google Cloud Platform GKE [here](https://cloud.google.com/kubernetes-engine/docs/how-to/creating-a-cluster). On creating your cluster you can follow through and add the `CLUSTER_NAME` and the `COMPUTE_ZONE` to the CircleCI environment variables in the project settings section.

The first command `createDeploymentConfigFile` creates a `yummy.deployment.config` which is required by the rok8s lint to lint the `deployment.yml` and `service.yml` files.

The second command `createDeploymentFiles` creates the `deploy/`  folder and then the `yummy-react.deployment.yml` and `yummy-react.service.yml` files to be deployed to cluster. 

> Note the variables used in the files `$VARIABLE_NAME`, some of these are provided in the environment variables in the execution environment or in the execution context which as mentioned above is the `deploy.sh` script

The final function `setClusterContext` sets the cluster context to be used by `kubectl` through a series of gcloud commands. The first sets the Gcloud Project Id then the compute zone where the cluster is and finally the cluster name.

***

### Okay... Makes sense. So how does the deployment happen?
The `deploy.sh` is where all this other script come together to achieve something awesome. It's the Tony Stark of the scripts if the were the Avengers, or the equivalent in the DC-verse. 

In line 4 the `setup_k8s.sh`'s contents are added to the execution context which in turn adds the `base.sh`'s contents.

The functions therein are equally quite straight forward. The first `createAndActivateServiceKeyFile` creates the Google Service Account Key file by decoding the base64 encode `SERVICE_KEY` variable and stores it in the `SERVICE_KEY_PATH` we declared in `base.sh`. It then activates the service account essentially granting us the permissions we need to access our cluster and other Gcloud resources all within the permission level the service account has on the project.

The `buildTagAndPushDockerImage` first ensures all the necessary environment variables exist. It then creates the variable `IMAGE_NAME` and `TAGGED_NAME` where the first is the name of the image without the commit derived `IMAGE_TAG` from the base script and the latter is the name of the image with the tag.

Once the tagged image name is created, the application image is built with the tag assigned to it using the -t parameter. When the image build is successful, a success message is output.

The next section then authorises the docker client to connect to the private Google Container Repository for the project. It does this and outputs  the appropriate value (whether successful or failed) through the `is_success_or_fail` command.

If the authorisation fails, the script exits with a corresponding error message else it proceeds displaying the appropriate output. The last part of the function which thus occurs only after a successful login pushes the tagged image to GCR.

The `buildLintAndDeployK8sConfiguration` invokes the functions from the `setup_k8s.sh` thus creating the deployment files and the deployment configuration file. With the deployment configuration file, `rok8s` through the `k8s-lint` command confirms the deployment and service YAML files are properly linted to the k8s standards and displays a success message if that is the case.

The last section of the function informs us of which tagged image is being deployed and to which environment/namespace. It then sets the cluster context and runs a `kubectl apply -R -f deploy/` which deploys the deployments and services to the cluster. On a successful deployment, the deployed image is announced to be successfully deployed.

The `main` function is what now calls all the above functions but notice how it is not called at the bottom of the script. To find out where it is called from we'd have to put the _"icing on the cake"_ or _"the cherry atop the ice cream"_ ~~okay enough we the food reference before we all notice how hungry we are~~: the `config.yml`.

***

#### Yay! Ice Cream! But first, awesome as the scripts may be, how will we get CirceCI to bring it all together? How is our CI/CD pipeline going to look like?
How is it going to looks like? Hmmm... Why don't I show you first.

![CI-CD-Pipeline](https://user-images.githubusercontent.com/30072633/44935943-69a7fe00-ad7b-11e8-9ea5-03c64f88e5b1.png)

Beautiful isn't she? The `config.yml` file is the crown jewel of this container based CI/CD pipeline. It is written in Version 2.0 and implements a workflows model with repeated functions separated into referenced multiple times in the job definitions and then we have jobs which run multiple steps, achieving a particular goal in the CI/CD pipeline and then those jobs are finally linked into a workflow with some jobs depending on previous job success/fail.

I'll just graze through the file really fast just highlighting the key aspects. Fast the tasks:
1. The `defaults` task pulls the custom docker image from my public docker hub repo and sets the working directory as the `yummy-react` folder in the user `circleci`'s home directory.
2. The `install_npm_packages` basically runs the `yarn install` command to install npm packages.
3. The `attach_workspace` command makes the working directory of the image the workspace for all the other tasks or jobs.
4. The `persist_to_workspace` ensures that all the new files/artefacts created during the running of the steps in the job. This mean when the job is done running, all the created files will persist as the workspace folder and as remain available to the subsequent jobs.

The `jobs` are the life of this pipeline. Their functionality can be outlined as follows:
* The `checkout_code`: Runs the `default` task the follows through with the following steps
  * `checkout`: This gets the current code changes from SCM (GitHub) repo on the commit that triggered the CI/CD pipeline.
  * `attach_workspace` attaches to workspace folder
  * `restore_cache` checks the cache for dependency changes if there are one it restores the cached dependecies and skips the `install_npm_packages` step.
  * `install_npm_packages` install the apps dependency packages
  * `save_cache` saves the app's dependencies to the cache
  * `persist_to_workspace` ensures the source code remains in the workspace for use by the next job

* The `test` job basically runs the `defaults` task and then attaches the workspace, it then runs the installation of packages task. It finally runs the tests and creates a test coverage report that is dumped to the console.

* The `check_vulnerabilities` job basically runs the integrity check for the application packages to ensure they meet the specifications specified in the `yarn.lock` file.

* The `build` job sets up remote docker which is offered by CircleCI, attaches the workspace and installs the npm packages.

> So far, that is the continuous integration bit of the pipeline. No to the CD

* The `deploy` job handles the continuous delivery of the code that has passed CI to the kubenetes by attaching the workspace and finally _drum roll please_ running the `deploy.sh`'s `main` function which summons the _"Avengers"_ and our code is almost instantaneously live on out cluster and accessible by just typing http://app.yummy-react.indungu.ml into your browser of choice.

***

### Whoa!! Mind === Blown ! That's something... Just, in conclusion, mind walking me through how the containerisation process happened?
I believe in some sense I have already when I as explaining the `deploy.sh` script. Not to play psychic but I had a feeling you'd want a more grounded point by point outline of how containers have been used to package and deploy this simple web app on Kubernetes Engine.

Well, if you find yourself in such a position just head on over to the [YUMMYREACTGKE.md](https://github.com/indungu/yummy-react/blob/develop/YUMMYREACTGKE.md)

That's all folks.