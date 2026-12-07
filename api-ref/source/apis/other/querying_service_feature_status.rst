:original_name: swr_02_0122.html

.. _swr_02_0122:

Querying Service Feature Status
===============================

Function
--------

Query service feature status.

Constraints
-----------

None

URI
---

GET /v2/manage/projects/{project_id}/feature-gates

.. table:: **Table 1** Path parameters

   ========== ========= ====== ===========
   Parameter  Mandatory Type   Description
   ========== ========= ====== ===========
   project_id Yes       String Project ID.
   ========== ========= ====== ===========

Request Parameters
------------------

.. table:: **Table 2** Request header parameters

   +-----------------+-----------------+-----------------+---------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter       | Mandatory       | Type            | Description                                                                                                                                             |
   +=================+=================+=================+=========================================================================================================================================================+
   | X-Auth-Token    | Yes             | String          | User token.                                                                                                                                             |
   |                 |                 |                 |                                                                                                                                                         |
   |                 |                 |                 | You can obtain the token by calling the IAM API used to obtain a user token. The value of **X-Subject-Token** in the response header is the user token. |
   +-----------------+-----------------+-----------------+---------------------------------------------------------------------------------------------------------------------------------------------------------+

Response Parameters
-------------------

**Status code: 200**

.. table:: **Table 3** Response body parameters

   +----------------------------------+---------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter                        | Type    | Description                                                                                                                                                                                    |
   +==================================+=========+================================================================================================================================================================================================+
   | enable_experience                | Boolean | Whether the experience center is enabled.                                                                                                                                                      |
   +----------------------------------+---------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | enable_hss_service               | Boolean | Whether interconnection with HSS is enabled.                                                                                                                                                   |
   +----------------------------------+---------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | enable_image_scan                | Boolean | Whether image scanning is enabled.                                                                                                                                                             |
   +----------------------------------+---------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | enable_image_sync                | Boolean | Whether image replication is enabled.                                                                                                                                                          |
   +----------------------------------+---------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | enable_cci_service               | Boolean | Whether interconnection with CCI is enabled.                                                                                                                                                   |
   +----------------------------------+---------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | enable_image_label               | Boolean | Whether image tagging is enabled.                                                                                                                                                              |
   +----------------------------------+---------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | enable_pipeline                  | Boolean | Whether the pipeline service is enabled.                                                                                                                                                       |
   +----------------------------------+---------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | enable_authorization_token       | Boolean | Whether enhanced temporary login commands are supported. If the value is set to **true**, users can obtain enhanced login commands on the console.                                             |
   +----------------------------------+---------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | enable_resource                  | Boolean | Whether image resources are supported. If the value is set to **true**, the **Image Resources** tab is displayed on the console, where you can view the image center.                          |
   +----------------------------------+---------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | enable_list_v3                   | Boolean | Whether the list V3 APIs are supported.                                                                                                                                                        |
   +----------------------------------+---------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | enable_image_quota               | Boolean | Whether image quotas are enabled.                                                                                                                                                              |
   +----------------------------------+---------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | enable_cosign_signature          | Boolean | Whether the Cosign signature association can be displayed. If the value is set to **true**, the association between images and the Cosign signature is displayed on the console.               |
   +----------------------------------+---------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | enable_enterprise_edition_link   | Boolean | Whether the link to SWR Enterprise Edition is supported. If the value is set to **true**, the entry to SWR Enterprise Edition is displayed for cross-tenant or cross-region image replication. |
   +----------------------------------+---------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | enable_customize_validity_period | Boolean | Whether a custom image validity period can be specified. If this parameter is set to **true**, users can set a custom lifecycle retention policy for images.                                   |
   +----------------------------------+---------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | swr_util_download_url            | String  | Download address of the swr-utils client. This parameter is used to display the tool download entry on the frontend.                                                                           |
   +----------------------------------+---------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

Example Request
---------------

.. code-block:: text

   GET https://{endpoint}/v2/manage/projects/{project_id}/feature-gates

Example Response
----------------

**Status code: 200**

Service feature status queried.

.. code-block::

   {
     "enable_experience" : false,
     "enable_hss_service" : false,
     "enable_image_scan" : true,

     "enable_image_sync" : true,
     "enable_cci_service" : false,
     "enable_image_label" : false,
     "enable_pipeline" : false,
     "enable_authorization_token" : false,
     "enable_resource" : false,
     "enable_list_v3" : true,
     "enable_image_quota" : true,
     "enable_cosign_signature" : true,
     "enable_enterprise_edition_link" : false,
     "enable_customize_validity_period" : true,
     "swr_util_download_url" :  "https://swr.***.********.com/swr-utils/swr-linux-amd64"
   }

Status Codes
------------

=========== ===============================
Status Code Description
=========== ===============================
200         Service feature status queried.
400         Request error.
401         Authentication failed.
500         Internal error.
=========== ===============================

Error Codes
-----------

For details, see :ref:`Error Codes <errorcode>`.
