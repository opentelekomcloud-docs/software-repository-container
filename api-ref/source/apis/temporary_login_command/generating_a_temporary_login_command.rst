:original_name: swr_02_0052.html

.. _swr_02_0052:

Generating a Temporary Login Command
====================================

Function
--------

Generate a temporary login command using the value of **X-Swr-Dockerlogin** in the response header and the value of **host** (the key of the **auths** object) in the response body.

Constraints
-----------

None

URI
---

POST /v2/manage/utils/secret

.. table:: **Table 1** Query parameters

   +------------------+-----------+---------+--------------------------------------------------------------------------------------------------------------+
   | Parameter        | Mandatory | Type    | Description                                                                                                  |
   +==================+===========+=========+==============================================================================================================+
   | projectname      | No        | String  | Project name. The default value is the region name, for example, the value of **regionID**.                  |
   +------------------+-----------+---------+--------------------------------------------------------------------------------------------------------------+
   | duration_seconds | No        | Integer | Validity period of the temporary login credential, in seconds. The value ranges from 15 minutes to 24 hours. |
   +------------------+-----------+---------+--------------------------------------------------------------------------------------------------------------+

Request Parameters
------------------

.. table:: **Table 2** Request header parameters

   +-----------------+-----------------+-----------------+---------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter       | Mandatory       | Type            | Description                                                                                                                                             |
   +=================+=================+=================+=========================================================================================================================================================+
   | Content-Type    | Yes             | String          | Message body type (format). The value can be:                                                                                                           |
   |                 |                 |                 |                                                                                                                                                         |
   |                 |                 |                 | -  **application/json;charset=utf-8**                                                                                                                   |
   |                 |                 |                 | -  **application/json**                                                                                                                                 |
   +-----------------+-----------------+-----------------+---------------------------------------------------------------------------------------------------------------------------------------------------------+
   | X-Auth-Token    | Yes             | String          | User token.                                                                                                                                             |
   |                 |                 |                 |                                                                                                                                                         |
   |                 |                 |                 | You can obtain the token by calling the IAM API used to obtain a user token. The value of **X-Subject-Token** in the response header is the user token. |
   +-----------------+-----------------+-----------------+---------------------------------------------------------------------------------------------------------------------------------------------------------+

Response Parameters
-------------------

**Status code: 200**

.. table:: **Table 3** Response header parameters

   +-------------------+--------+-------------------------------------------------------------------------------------------------------------------+
   | Parameter         | Type   | Description                                                                                                       |
   +===================+========+===================================================================================================================+
   | X-Swr-Dockerlogin | String | A **docker login** command, for example, **docker login -u regionID@OWFPUKBXI -p 6f0779072863d1ae3ccef921b7f33**. |
   +-------------------+--------+-------------------------------------------------------------------------------------------------------------------+
   | X-Swr-Expireat    | String | Credential expiration time, for example, 2025-11-01T12:18:44.382000Z.                                             |
   +-------------------+--------+-------------------------------------------------------------------------------------------------------------------+

.. table:: **Table 4** Response body parameters

   +-----------+--------------------------------------------------------------------------------------------------------------------------+-----------------------------+
   | Parameter | Type                                                                                                                     | Description                 |
   +===========+==========================================================================================================================+=============================+
   | auths     | Map<String,\ :ref:`AuthInfo <swr_02_0052__en-us_topic_0000002657171807_en-us_topic_0000002657001709_response_authinfo>`> | Authentication information. |
   +-----------+--------------------------------------------------------------------------------------------------------------------------+-----------------------------+

.. _swr_02_0052__en-us_topic_0000002657171807_en-us_topic_0000002657001709_response_authinfo:

.. table:: **Table 5** AuthInfo

   ========= ====== ==========================================
   Parameter Type   Description
   ========= ====== ==========================================
   auth      String Base64-encoded authentication information.
   ========= ====== ==========================================

Example Request
---------------

.. code-block:: text

   POST https://{endpoint}/v2/manage/utils/secret

Example Response
----------------

**Status code: 200**

Creation succeeded.

.. code-block::

   {
     "auths" : {
       "swr.xxx" : {
         "auth" : "Y24tbm9ydGg******hhMTgzMGVmN2RhZjJm"
       }
     }
   }

Status Codes
------------

=========== ======================
Status Code Description
=========== ======================
200         Creation succeeded.
400         Request error.
401         Authentication failed.
500         Internal error.
=========== ======================

Error Codes
-----------

See :ref:`Error Codes <errorcode>`.
