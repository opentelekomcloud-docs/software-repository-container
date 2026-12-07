:original_name: swr_02_0043.html

.. _swr_02_0043:

Canceling Organization Permissions
==================================

Function
--------

Cancel the organization operation permissions of certain users.

Constraints
-----------

None

URI
---

DELETE /v2/manage/namespaces/{namespace}/access

.. table:: **Table 1** Path parameter

   +-----------+-----------+--------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter | Mandatory | Type   | Description                                                                                                                                                                                                                                                                                                                                   |
   +===========+===========+========+===============================================================================================================================================================================================================================================================================================================================================+
   | namespace | Yes       | String | Organization name. Enter 1 to 64 characters, starting with a lowercase letter and ending with a lowercase letter or digit. Only lowercase letters, digits, periods (.), underscores (_), and hyphens (-) are allowed. Periods, underscores, and hyphens cannot be placed next to each other. At most two consecutive underscores are allowed. |
   +-----------+-----------+--------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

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
   |                 |                 |                 |                                                                                                                                                         |
   |                 |                 |                 | Default value: **application/json**                                                                                                                     |
   +-----------------+-----------------+-----------------+---------------------------------------------------------------------------------------------------------------------------------------------------------+
   | X-Auth-Token    | Yes             | String          | User token.                                                                                                                                             |
   |                 |                 |                 |                                                                                                                                                         |
   |                 |                 |                 | You can obtain the token by calling the IAM API used to obtain a user token. The value of **X-Subject-Token** in the response header is the user token. |
   +-----------------+-----------------+-----------------+---------------------------------------------------------------------------------------------------------------------------------------------------------+

.. table:: **Table 3** Request body parameter

   +-----------+-----------+------------------+----------------------------------------------------------------------------------+
   | Parameter | Mandatory | Type             | Description                                                                      |
   +===========+===========+==================+==================================================================================+
   | [items]   | Yes       | Array of strings | ID list of users whose permissions need to be deleted. Obtain the list from IAM. |
   +-----------+-----------+------------------+----------------------------------------------------------------------------------+

Response Parameters
-------------------

None

Example Request
---------------

.. code-block:: text

   DELETE https://{endpoint}/v2/manage/namespaces/{namespace}/access

   [ "fb3f175c1fd146ab8cdae3272be6107b" ]

Example Response
----------------

None

Status Codes
------------

=========== ===============================
Status Code Description
=========== ===============================
204         Deletion succeeded.
400         Request error.
401         Authentication failed.
404         The organization was not found.
500         Internal error.
=========== ===============================

Error Codes
-----------

For details, see :ref:`Error Codes <errorcode>`.
