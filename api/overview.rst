Overview
========

.. note::

   An overview is a saved ticket list that the agent interface offers in its
   navigation bar.

   Every endpoint on this page, List and Show included, requires
   ``admin.overview``. The REST API administers overviews.

   For the tickets of an overview use ``GET /api/v1/ticket_overviews`` with
   ``view=<link of the overview>``. It answers the tickets of that overview and
   their assets for the current user, which is what the agent interface fetches
   for its navigation bar. Without ``view`` it answers name, link, priority and
   count of every overview. The endpoint applies the overview's conditions,
   ``current_user.id`` and out of office included, so a ticket search that
   rebuilds the condition returns different tickets.

List
----

Required permission: ``admin.overview``

``GET``-Request sent: ``/api/v1/overviews``

Response:

.. code-block:: json
   :force:

   # HTTP-Code 200 Ok

   [
      {
         "id": 1,
         "name": "My Assigned Tickets",
         "link": "my_assigned",
         "prio": 1000,
         "condition": {
            "ticket.state_id": {
               "operator": "is",
               "value": [1, 2, 3, 6]
            },
            "ticket.owner_id": {
               "operator": "is",
               "pre_condition": "current_user.id"
            }
         },
         "order": {
            "by": "created_at",
            "direction": "ASC"
         },
         "group_by": null,
         "group_direction": null,
         "organization_shared": false,
         "out_of_office": false,
         "view": {
            "d": ["title", "customer", "group", "created_at"],
            "s": ["title", "customer", "group", "created_at"],
            "m": ["number", "title", "customer", "group", "created_at"],
            "view_mode_default": "s"
         },
         "active": true,
         "updated_by_id": 1,
         "created_by_id": 1,
         "created_at": "2026-12-09T08:32:01.803Z",
         "updated_at": "2026-12-09T08:32:01.803Z",
         "role_ids": [2],
         "user_ids": []
      }
   ]

``organization_shared`` gates the overview on the requesting customer holding
a ticket sharing grant in one of their organizations. It no longer means that
the organization is shared with every member, and customers without a grant do
not see the overview.

Show
----

Required permission: ``admin.overview``

``GET``-Request sent: ``/api/v1/overviews/{id}``

Response is a single record, same shape as an entry of the List response.

Create
------

Required permission: ``admin.overview``

``POST``-Request sent: ``/api/v1/overviews``

.. code-block:: json

   {
      "name": "Open tickets of my group",
      "condition": {
         "ticket.state_id": {"operator": "is", "value": [1, 2]},
         "ticket.group_id": {"operator": "is", "value": [1]}
      },
      "order": {"by": "created_at", "direction": "DESC"},
      "group_by": "group",
      "view": {
         "d": ["title", "customer", "group", "created_at"],
         "s": ["title", "customer", "group", "created_at"],
         "m": ["number", "title", "customer", "group", "created_at"],
         "view_mode_default": "s"
      },
      "role_ids": [2],
      "active": true
   }

``condition``
   Takes the same selectors as a :doc:`report profile </api/report-profile>`.

``role_ids``
   Required, an overview needs at least one role.

``user_ids``
   Limits the overview to these users, an empty list leaves it open to
   everyone in the roles.

``order``
   ``by`` names a ticket attribute, ``direction`` takes ``ASC`` or ``DESC``.

``group_by``
   Names a ticket attribute to group the list by, ``group_direction`` takes
   the direction of the groups.

``view``
   Holds the columns of the ticket list in ``d``, ``s`` and ``m``, the list
   reads ``s``.

``link`` and ``prio``
   Are filled by Zammad when the payload does not carry them. ``link`` is
   derived from the name and is the path segment the interface opens the
   overview under, ``prio`` places the new overview after the existing ones.

Response:

.. code-block:: json
   :force:

   # HTTP-Code 201 Created

   {
      "id": 15,
      "name": "Open tickets of my group",
      "link": "open_tickets_of_my_group",
      "prio": 1201,
      "condition": {
         "ticket.state_id": {"operator": "is", "value": [1, 2]},
         "ticket.group_id": {"operator": "is", "value": [1]}
      },
      "order": {"by": "created_at", "direction": "DESC"},
      "group_by": "group",
      "group_direction": null,
      "organization_shared": false,
      "out_of_office": false,
      "view": {
         "d": ["title", "customer", "group", "created_at"],
         "s": ["title", "customer", "group", "created_at"],
         "m": ["number", "title", "customer", "group", "created_at"],
         "view_mode_default": "s"
      },
      "active": true,
      "updated_by_id": 3,
      "created_by_id": 3,
      "created_at": "2026-12-09T12:40:03.036Z",
      "updated_at": "2026-12-09T12:40:03.026Z",
      "role_ids": [2],
      "user_ids": []
   }

A condition that references a field which does not exist is answered with
``422`` and ``Invalid object selector conditions``, the same check that
applies to report profiles.

Update
------

Required permission: ``admin.overview``

``PUT``-Request sent: ``/api/v1/overviews/{id}``

Same payload shape as Create. A partial payload updates only the fields it
names. Sending a ``prio`` moves the overview and renumbers the others. The
response is the updated record, same shape as the Create response.

Delete
------

Required permission: ``admin.overview``

.. danger:: **This is a permanent removal**

   Please note that removing overviews cannot be undone.

``DELETE``-Request sent: ``/api/v1/overviews/{id}``

Response:

.. code-block:: json
   :force:

   # HTTP-Code 200 Ok

   {}

Search
------

Required permission: ``admin.overview``

``GET``-Request sent: ``/api/v1/overviews/search?query=assigned``

Response:

.. code-block:: json
   :force:

   # HTTP-Code 200 Ok

   [
      {
         "id": 1,
         "name": "My Assigned Tickets",
         "link": "my_assigned",
         "prio": 1000
      }
   ]

A ``POST`` to the same endpoint takes the query in the body, the remaining
options for search requests are described in the
:doc:`introduction </api/intro>`. Search answers with the full records, the
example above is shortened to the fields a search is typically used for.

Reorder
-------

Required permission: ``admin.overview``

The admin interface stores the order of the overviews through a separate
endpoint, a list of ``[id, prio]`` pairs that is answered with
``{"success": true}``.

``POST``-Request sent: ``/api/v1/overviews_prio``

.. code-block:: json

   {
      "prios": [[2, 1], [3, 2]]
   }
