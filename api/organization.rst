Organization
============

Ticket Sharing
--------------

Every organization carries a ticket sharing mode that decides which of its
users can see and update the tickets of the other members. It applies to
primary and secondary members alike.

``sharing_mode``
   One of ``none``, ``per_role``, ``per_member`` or ``everyone``. An
   organization created without ``shared`` or ``sharing_mode`` starts with
   ``none``.

``sharing_role_ids``
   The role IDs selected under ``per_role``. Only active roles with
   ``ticket.customer`` can be added. An empty list is allowed and grants
   nothing.

``sharing_member_ids``
   The user IDs selected under ``per_member``. Only primary or secondary
   members of the organization can be added. An empty list is allowed and
   grants nothing.

``shared``
   A compatibility flag derived from the mode: ``false`` for ``none`` and
   ``true`` for every other mode. Writing ``false`` sets ``none`` and writing
   ``true`` sets ``everyone``, either of them dropping a selection. When a
   request carries both ``sharing_mode`` and ``shared``, ``sharing_mode``
   decides. A selection that belongs to another mode is dropped, and changing
   the mode discards the other mode's selection.

``sharing_roles``
   With ``expand=true``, the names of the selected roles. The plain payload
   carries the IDs but not the names.

``shared``, ``sharing_mode``, ``sharing_role_ids``, ``sharing_member_ids`` and
``sharing_roles`` are returned only to users with the ``admin.organization``
permission. Agents without it and customers receive none of them, ``shared``
included. A customer receives only ``id``, ``name`` and ``active``, and only
for an organization they belong to. A ``GET`` request for any other
organization answers ``403``.

A change of the mode, of the flag or of a selection answers ``403`` and writes
nothing for a user without the permission. Values that equal the stored ones
are ignored, so a client that sends back what it read keeps working, for
example ``shared: true`` on ``per_role`` or ``per_member``. A selection that is
not a list of IDs and an unknown member answer ``422``; selections by name are
ignored.

List
----

Required permission: ``ticket.agent`` **or** ``admin.organization``

.. note::

   Technically, customers can only see their own organization
   if applicable.

``GET``-Request sent: ``/api/v1/organizations``

Response:

.. code-block:: json
   :force:

   # HTTP-Code 200 Ok

   [
      {
         "id": 1,
         "name": "Zammad Foundation",
         "shared": true,
         "sharing_mode": "everyone",
         "sharing_role_ids": [],
         "sharing_member_ids": [],
         "domain": "",
         "domain_assignment": false,
         "active": true,
         "note": "",
         "updated_by_id": 1,
         "created_by_id": 1,
         "created_at": "2023-07-26T08:44:39.608Z",
         "updated_at": "2023-08-04T12:02:00.018Z",
         "vip": false,
         "member_ids": [
            2
         ],
         "secondary_member_ids": []
      },
      {
         "name": "Chrispresso Inc.",
         "shared": true,
         "sharing_mode": "everyone",
         "sharing_role_ids": [],
         "sharing_member_ids": [],
         "domain": "",
         "domain_assignment": false,
         "active": true,
         "note": "Manufacturer of individual coffee products.",
         "vip": false,
         "updated_by_id": 3,
         "id": 2,
         "created_by_id": 1,
         "created_at": "2023-07-26T08:44:48.617Z",
         "updated_at": "2023-08-04T12:01:44.370Z",
         "member_ids": [
            3,
            5,
            4
         ],
         "secondary_member_ids": []
      },
      {
         "name": "Awesome Customer Inc.",
         "shared": true,
         "sharing_mode": "everyone",
         "sharing_role_ids": [],
         "sharing_member_ids": [],
         "domain": "",
         "domain_assignment": false,
         "active": true,
         "note": "Global distributor of communication and security products, electrical and electronic wire &amp; cable.",
         "vip": true,
         "updated_by_id": 3,
         "id": 3,
         "created_by_id": 1,
         "created_at": "2023-07-26T08:44:48.632Z",
         "updated_at": "2023-08-04T12:54:30.974Z",
         "member_ids": [
            8,
            7,
            6
         ],
         "secondary_member_ids": []
      },
      {
         "id": 4,
         "name": "Good Customer Inc.",
         "shared": true,
         "sharing_mode": "everyone",
         "sharing_role_ids": [],
         "sharing_member_ids": [],
         "domain": "",
         "domain_assignment": false,
         "active": true,
         "note": "Search the world's information, including webpages, images, videos and more. Good Customer has many special features to help you find exactly what you're looking for.",
         "updated_by_id": 1,
         "created_by_id": 1,
         "created_at": "2023-07-26T08:44:48.645Z",
         "updated_at": "2023-07-26T08:44:48.645Z",
         "member_ids": [
            9
         ],
         "secondary_member_ids": []
      }
   ]

Show
----

Required permission: ``ticket.agent`` **or** ``admin.organization``

.. note::

   Technically, any users in question can only see their own organization.

``GET``-Request sent: ``/api/v1/organizations/{id}``

Response:

.. code-block:: json
   :force:

   # HTTP-Code 200 Ok

   {
      "id": 2,
      "name": "Chrispresso Inc.",
      "shared": true,
      "sharing_mode": "everyone",
      "sharing_role_ids": [],
      "sharing_member_ids": [],
      "domain": "",
      "domain_assignment": false,
      "active": true,
      "note": "Manufacturer of individual coffee products.",
      "vip": false,
      "updated_by_id": 3,
      "created_by_id": 1,
      "created_at": "2023-07-26T08:44:48.617Z",
      "updated_at": "2023-08-04T12:01:44.370Z",
      "member_ids": [
         3,
         5,
         4
      ],
      "secondary_member_ids": []
   }

Create
------

Required permission: ``admin.organization``

``POST``-Request sent: ``/api/v1/organizations``

.. code-block:: json

   {
      "name": "Sample Corp.",
      "sharing_mode": "per_role",
      "sharing_role_ids": [3],
      "domain": "example.com",
      "domain_assignment": true,
      "active": true,
      "vip": true,
      "note": "Just a sample, aint that nice?",
      "members": [
         "olivia@example.com",
         "david@example.com"
      ]
   }


Response:

.. code-block:: json
   :force:

   # HTTP-Code 201 Created

   {
      "id": 5,
      "name": "Sample Corp.",
      "shared": true,
      "sharing_mode": "per_role",
      "sharing_role_ids": [3],
      "sharing_member_ids": [],
      "domain": "example.com",
      "domain_assignment": true,
      "active": true,
      "note": "Just a sample, aint that nice?",
      "updated_by_id": 3,
      "created_by_id": 3,
      "created_at": "2023-08-08T09:12:42.023Z",
      "updated_at": "2023-08-08T09:12:42.602Z",
      "vip": true,
      "member_ids": [
         10,
         11
      ],
      "secondary_member_ids": []
   }

Update
------

Required permission: ``admin.organization``

``PUT``-Request sent: ``/api/v1/organizations/{id}``

.. code-block:: json

   {
      "name": "Sample Corp.",
      "sharing_mode": "per_member",
      "sharing_member_ids": [10],
      "domain": "",
      "domain_assignment": false,
      "active": true,
      "note": "This was a triumph - I'm making a note here - H-U-G-E success!",
      "members": [
         "olivia@example.com",
         "david@example.com"
      ]
   }

Response:

.. code-block:: json
   :force:

   # HTTP-Code 200 Ok

   {
      "id": 5,
      "name": "Sample Corp.",
      "shared": true,
      "sharing_mode": "per_member",
      "sharing_role_ids": [],
      "sharing_member_ids": [10],
      "domain": "",
      "domain_assignment": false,
      "active": true,
      "note": "This was a triumph - I'm making a note here - H-U-G-E success!",
      "updated_by_id": 3,
      "created_by_id": 3,
      "created_at": "2023-08-08T09:12:42.023Z",
      "updated_at": "2023-08-08T09:16:58.922Z",
      "vip": true,
      "member_ids": [
         10,
         11
      ],
      "secondary_member_ids": []
   }

Delete
------

Required permission: ``admin.organization``

.. danger:: **⚠ This is a permanent removal**

   Please note that removing organizations cannot be undone.

   Removing organizations with references in e.g. activity streams or users
   is not possible via API - this will be indicated by
   ``"error": "Can't delete, object has references."``. This is *not* a bug.

   Consider using :admin-docs:`Data Privacy </system/data-privacy.html>` via UI
   for more control instead.

``DELETE``-Request sent: ``/api/v1/organizations/{id}``

Response:

.. code-block:: json
   :force:

   # HTTP-Code 200 Ok

   {}
