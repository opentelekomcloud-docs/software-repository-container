:original_name: swr_01_1001.html

.. _swr_01_1001:

Obtaining a Long-Term Valid containerd Pull/Push Command
========================================================

Scenario
--------

This section describes how to obtain a long-term containerd pull/push command. The command remains valid for the lifetime of the associated access key (AK) and expires immediately if the AK is deleted or disabled.

.. note::

   -  For security purposes, you are advised to obtain the commands in a development environment.

   -  Ensure that you have permissions to access the IAM service.

Procedure
---------

#. Obtain the programmatic access permission by referring to :ref:`1 <swr_01_1000__li122491614174210>`.

#. Obtain the resource space name, image repository address, AK, and login key by referring to :ref:`5 <swr_01_1000__li5768123671815>` to :ref:`6 <swr_01_1000__li132430753010>`.

#. Concatenate the obtained information to form a long-term valid containerd command.

   1. Image pull command

   .. code-block::

      ctr images pull --user [resource-space-name]@[AK]:[login-key] [image-repository-address]/{organization-name}/{image-name}:{tag}

   In the command, the resource space name and image repository address are obtained in :ref:`5 <swr_01_1000__li5768123671815>`, the AK in :ref:`2 <swr_01_1000__li1863783911295>`, and the login key in :ref:`6 <swr_01_1000__li132430753010>`.

   2. Image push command

   .. code-block::

      ctr images push --user [resource-space-name]@[AK]:[login-key] [image-repository-address]/{organization-name}/{image-name}:{tag}

   In the command, the resource space name and image repository address are obtained in :ref:`5 <swr_01_1000__li5768123671815>`, the AK in :ref:`2 <swr_01_1000__li1863783911295>`, and the login key in :ref:`6 <swr_01_1000__li132430753010>`.

   .. note::

      -  The login key is encrypted and cannot be decrypted to recover the original SK.
      -  The commands can be executed on other containerd clients to pull and push images.
