:original_name: swr_01_0006.html

.. _swr_01_0006:

Container Engine Basics
=======================

A container engine is an open-source engine which allows you to create a lightweight, portable, and self-sufficient container for any application.

A container engine is one of the most important Kubernetes components. It is used to manage the lifecycle of images and containers. You can use it to create lightweight, portable, and self-sufficient containers for any application easily.

SWR supports two types of container engines: Docker and containerd. This section uses Docker as an example to describe how to install a container engine and use it to create an image file.

Installing Docker
-----------------

Before installing Docker, get a basic understanding of what Docker is and how it works. For more information, see `Docker Documentation <https://docs.docker.com>`__.

Docker supports major operating systems. Choose a Docker version that best suits your environment. For details, see https://docs.docker.com/engine/install/.

.. note::

   -  You can use SWR to store container images. You are advised to download Docker 18.06 or later.
   -  Bind an elastic IP address first if your server runs in a private network as the installation requires Internet connection.

On a device running Linux, run the following commands to quickly install Docker:

.. code-block::

   curl -fsSL get.docker.com -o get-docker.sh
   sh get-docker.sh
   sudo systemctl daemon-reload
   sudo systemctl restart docker

Building a Container Image
--------------------------

This section walks you through the steps of using a Dockerfile to build a container image for a simple web application. Dockerfile is a text file that contains all the instructions a user can call on the command line to build an image. A container image is a stack consisting of multiple layers. Each instruction creates a layer.

When using a browser to access a containerized application built from a Nginx image, you will see the default Nginx welcome page. In this section, you will build a new image based on the Nginx image to change the welcome message to **Hello, SWR!**

#. Log in to the server running Docker as **root**.

#. Run the following commands to create an empty file named **Dockerfile**:

   .. code-block::

      mkdir mynginx
      cd mynginx
      touch Dockerfile

#. Edit Dockerfile.

   .. code-block::

      vim Dockerfile

   Add the following instructions to the Dockerfile:

   .. code-block::

      FROM nginx
      RUN echo '<h1>Hello,SWR!</h1>' > /usr/share/nginx/html/index.html

   In the preceding instructions:

   -  **FROM**: creates a layer from the base image. A valid Dockerfile must start with a **FROM** instruction. In this example, the **Nginx** image is used as the base image.
   -  **RUN**: executes a command to create a layer. One of its syntax forms is RUN <command>. In this example, the **echo** command is executed to display **Hello, SWR!**

   Save the changes and exit.

#. Run **docker build** [*option*] <*context path*> to build an image.

   .. code-block::

      docker build -t nginx:v1 .

   -  **-t nginx:v1**: specifies the image name and tag.
   -  **.**: indicates the path where the Dockerfile is located. All contents in this path are packed and sent to the Docker to build an image.

#. Run the following command to check the created image. The command output shows that the nginx image has been created with a tag of v1.

   .. code-block::

      docker images

Creating an Image Package
-------------------------

This section describes how to compress a container image into a .tar or .tar.gz package.

#. Log in to the server running Docker as **root**.

#. Run the following command to list images.

   .. code-block::

      docker images

   Check the name and tag of the image to be compressed.

#. Run the following command to compress the image into a package.

   .. code-block::

      docker save [OPTIONS] IMAGE [IMAGE...]

   -  *OPTIONS*: Set it to **--output** or **-o** to export the image to a file.
   -  The output file must be in .tar or .tar.gz format.

   .. note::

      The **docker save** command generates only TAR archive files. It does not automatically perform gzip compression even if the file name ends with .tar.gz. To generate a .tar.gz archive, pipe the output to the **gzip** command.

   a. Generate a .tar file (uncompressed).

      Example:

      .. code-block::

         docker save nginx:latest > nginx.tar
         ls -sh nginx.tar
         108M nginx.tar

         docker save php:5-apache > php.tar
         ls -sh php.tar
         372M php.tar

         docker save --output nginx.tar nginx
         ls -sh nginx.tar
         108M nginx.tar

         docker save -o nginx-all.tar nginx
         docker save -o nginx-latest.tar nginx:latest

   b. Generate a .tar.gz file (gzip-compressed):

      .. code-block::

         docker save php:5-apache | gzip > php.tar.gz
         ls -sh php.tar.gz
         108M php.tar.gz

Importing an Image Archive
--------------------------

-  Using a Docker Client

   Use **docker load** to import an image archive as a local image.

   There are two methods:

   **docker load <** *Path/File name*\ **.tar**

   **docker load --input** *Path/File name*\ **.tar** or **docker load -i** *Path/File name*\ **.tar**

   Example:

   **docker load --input fedora.tar**

-  Using a containerd Client

   Use **ctr images import** to import an image archive as a containerd image.

   **ctr images import path/file-name\ .tar**

   Example:

   **ctr images import fedora.tar**
