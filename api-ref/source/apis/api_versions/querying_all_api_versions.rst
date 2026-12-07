:original_name: swr_02_0080.html

.. _swr_02_0080:

Querying All API Versions
=========================

Function
--------

Query all API versions.

Constraints
-----------

None

URI
---

GET /

Request Parameters
------------------

.. table:: **Table 1** Request header parameters

   +-----------------+-----------------+-----------------+-----------------------------------------------+
   | Parameter       | Mandatory       | Type            | Description                                   |
   +=================+=================+=================+===============================================+
   | Content-Type    | Yes             | String          | Message body type (format). The value can be: |
   |                 |                 |                 |                                               |
   |                 |                 |                 | -  **application/json;charset=utf-8**         |
   |                 |                 |                 | -  **application/json**                       |
   |                 |                 |                 |                                               |
   |                 |                 |                 | Default value: **application/json**           |
   +-----------------+-----------------+-----------------+-----------------------------------------------+

Response Parameters
-------------------

**Status code: 200**

.. table:: **Table 2** Response body parameter

   +-----------+----------------------------------------------------------------------------------------------------------+-----------------------+
   | Parameter | Type                                                                                                     | Description           |
   +===========+==========================================================================================================+=======================+
   | versions  | Array of :ref:`VersionDetail <swr_02_0080__en-us_topic_0000001231313911_response_versiondetail>` objects | List of all versions. |
   +-----------+----------------------------------------------------------------------------------------------------------+-----------------------+

.. _swr_02_0080__en-us_topic_0000001231313911_response_versiondetail:

.. table:: **Table 3** VersionDetail

   +-----------------------+------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------+
   | Parameter             | Type                                                                         | Description                                                                                   |
   +=======================+==============================================================================+===============================================================================================+
   | id                    | String                                                                       | Version ID.                                                                                   |
   +-----------------------+------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------+
   | links                 | :ref:`Link <swr_02_0080__en-us_topic_0000001231313911_response_link>` object | API URL.                                                                                      |
   +-----------------------+------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------+
   | version               | String                                                                       | Maximum microversion. If microversions are not supported, the value is empty.                 |
   +-----------------------+------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------+
   | status                | String                                                                       | Version status. The value can be:                                                             |
   |                       |                                                                              |                                                                                               |
   |                       |                                                                              | -  **CURRENT**: The version is the primary version.                                           |
   |                       |                                                                              | -  **SUPPORTED**: The version is an earlier version, but it is still supported.               |
   |                       |                                                                              | -  **DEPRECATED**: The version is deprecated, which may be deleted later.                     |
   +-----------------------+------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------+
   | updated               | String                                                                       | Version release time in UTC. For example, the release time of v1 is **2014-06-28T12:20:21Z**. |
   +-----------------------+------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------+
   | min_version           | String                                                                       | Minimum microversion. If microversions are not supported, the value is empty.                 |
   +-----------------------+------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------+

.. _swr_02_0080__en-us_topic_0000001231313911_response_link:

.. table:: **Table 4** Link

   ========= ====== ============
   Parameter Type   Description
   ========= ====== ============
   href      String Link.
   rel       String Description.
   ========= ====== ============

Example Request
---------------

.. code-block:: text

   GET https://{endpoint}

Example Response
----------------

**Status code: 200**

Query succeeded.

.. code-block::

   {
     "versions" : [ {
       "id" : "v2",
       "links" : {
         "href" : "https://swr-api.xxxx.mycloud.com/v2/",
         "rel" : "self"
       },
       "min_version" : "2.0",
       "status" : "CURRENT",
       "updated" : "2020-07-09T00:00:00Z",
       "version" : "2.26"
     } ]
   }

Status Codes
------------

=========== ================
Status Code Description
=========== ================
200         Query succeeded.
500         Internal error.
=========== ================

Error Codes
-----------

For details, see :ref:`Error Codes <errorcode>`.
