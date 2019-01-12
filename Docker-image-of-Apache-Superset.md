A couple of days back, I wrote the [post](https://medium.com/@abhioncbr/apache-superset-in-the-production-environment-92e914102cc5) about how to run [Apache Superset](https://superset.incubator.apache.org/) in the production environment for serving hundreds or thousands of users. Superset community members and users appreciated the post for which I am thankful to them, however over the Superset [Slack](apache-superset.slack.com) and [Gitter](https://gitter.im/airbnb/superset) channels; many users asked various questions on setting Superset as a [Docker](https://www.docker.com/) container and how to use/run it. In this post, I am trying to explore more about docker image of a Superset, and I am hoping that after reading the post you will acquire a conceptual understanding of setting Superset as a Docker container and benefits of it.

## container, image  <img src="http://clipartmag.com/images/animation-question-mark-45.gif" width="20" height="20" />
First, let's quickly understand what exactly terms `container` and `image` means and how it is related to Docker.
* As per [wikipedia](https://en.wikipedia.org/wiki/Container), any structure which holds product for storage, packaging, and shipping is a `container`. Same applies for the container in a software world.
> A container is a standard unit of software that packages up the code and all its dependencies, so the application runs quickly and reliably from one computing environment to another. 
* Now, let's look what an `image` means. 
> A container image is a lightweight, standalone, executable package of software that includes everything needed to run an application: code, run-time, system tools, system libraries, and settings.
* Finally, relationship with Docker. 
> Container images become containers at runtime and in the case of Docker containers - images become containers when they run on **Docker Engine**. Available for both Linux and Windows-based applications, containerized software will always run the same, regardless of the infrastructure.

There are many other container runtime environments but Docker among them is the most popular one. 

## Back to Superset Docker image
There are multiple active repositories and images of Superset are available. Below is the list of some of them 
* 
*
*