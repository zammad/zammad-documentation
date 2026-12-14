Scheduler
=========

.. note::

   The admin interface calls this feature **Scheduler**, the REST API path is
   ``/jobs``. Every endpoint requires ``admin.scheduler``.

   A scheduler runs the actions of its ``perform`` on the objects that match
   its ``condition``, at the times in its ``timeplan``. There is no GraphQL
   query or mutation for schedulers, so the REST API is the only way to
   manage one from outside. See the
   :admin-docs:`scheduler admin documentation
   </manage/scheduler.html>` for the interface side of this feature.

List
----

Required permission: ``admin.scheduler``

``GET``-Request sent: ``/api/v1/jobs``

Response:

.. code-block:: json
   :force:

   # HTTP-Code 200 Ok

   [
      {
         "id": 6,
         "name": "Tag stale open tickets",
         "timeplan": {
            "days": {
               "Mon": true,
               "Tue": true,
               "Wed": true,
               "Thu": true,
               "Fri": true
            },
            "hours": {"7": true},
            "minutes": {"0": true}
         },
         "object": "Ticket",
         "condition": {
            "ticket.state_id": {"operator": "is", "value": [2]}
         },
         "perform": {
            "ticket.tags": {"operator": "add", "value": "review"}
         },
         "disable_notification": true,
         "last_run_at": null,
         "next_run_at": "2026-12-10T06:00:00.000Z",
         "running": false,
         "processed": 0,
         "matching": 36,
         "pid": null,
         "localization": null,
         "timezone": null,
         "note": "Tags open tickets for review every weekday morning.",
         "active": true,
         "updated_by_id": 3,
         "created_by_id": 3,
         "created_at": "2026-12-09T12:48:10.230Z",
         "updated_at": "2026-12-09T12:48:10.230Z"
      }
   ]

Show
----

Required permission: ``admin.scheduler``

``GET``-Request sent: ``/api/v1/jobs/{id}``

Response is a single record, same shape as an entry of the List response.
These fields are written by Zammad while the scheduler runs:

``last_run_at``
   When the scheduler ran for the last time.

``next_run_at``
   The next time the ``timeplan`` matches, ``null`` while the scheduler is
   inactive or its timeplan is invalid.

``running``
   ``true`` while a run is in progress. A run that has been marked for more
   than a day is treated as stuck.

``processed``
   How many objects the last run picked up, at most 2000 per run.

``matching``
   How many objects match the ``condition`` at the last save of the record.

Create
------

Required permission: ``admin.scheduler``

``POST``-Request sent: ``/api/v1/jobs``

.. code-block:: json

   {
      "name": "Tag stale open tickets",
      "timeplan": {
         "days": {"Mon": true, "Tue": true, "Wed": true, "Thu": true, "Fri": true},
         "hours": {"7": true},
         "minutes": {"0": true}
      },
      "object": "Ticket",
      "condition": {
         "ticket.state_id": {"operator": "is", "value": [2]}
      },
      "perform": {
         "ticket.tags": {"operator": "add", "value": "review"}
      },
      "note": "Tags open tickets for review every weekday morning.",
      "active": true
   }

``object``
   Takes ``Ticket``, ``User`` or ``Organization`` and decides which objects
   the ``condition`` selects and which fields the ``perform`` may change.

``timeplan``
   One map per unit, ``days`` with the short day names, ``hours`` from ``0``
   to ``23`` and ``minutes`` from ``0`` to ``50`` in steps of ten. A slot
   counts as ``false`` when the map does not name it, so
   ``{"hours": {"7": true}}`` runs at 7 in the morning and at no other hour.
   All three keys are required, a timeplan without one of them never matches
   and ``next_run_at`` stays ``null``. The times are read in the default
   timezone of the instance.

``condition`` and ``perform``
   Use the shapes of a :doc:`trigger </api/trigger>`, see
   :ref:`Perform Actions <perform_actions>`. For a ticket scheduler the keys
   start with ``ticket.``. With ``User`` or ``Organization`` as the object
   they start with ``user.`` or ``organization.``. The notification and
   article actions only work on tickets.

``disable_notification``
   ``true`` by default. It silences the change notifications Zammad sends for
   the tickets the scheduler changes, not the actions of the ``perform``:
   ``notification.email``, ``notification.sms`` and ``notification.webhook``
   run and send even with ``true``.

``localization`` and ``timezone``
   Take ``system`` or a concrete locale and timezone for the notifications
   the scheduler sends.

``note``
   Free text, limited to 250 characters.

Response:

.. code-block:: json
   :force:

   # HTTP-Code 201 Created

   {
      "id": 6,
      "name": "Tag stale open tickets",
      "timeplan": {
         "days": {
            "Mon": true,
            "Tue": true,
            "Wed": true,
            "Thu": true,
            "Fri": true
         },
         "hours": {"7": true},
         "minutes": {"0": true}
      },
      "object": "Ticket",
      "condition": {
         "ticket.state_id": {"operator": "is", "value": [2]}
      },
      "perform": {
         "ticket.tags": {"operator": "add", "value": "review"}
      },
      "disable_notification": true,
      "last_run_at": null,
      "next_run_at": "2026-12-10T06:00:00.000Z",
      "running": false,
      "processed": 0,
      "matching": 36,
      "pid": null,
      "localization": null,
      "timezone": null,
      "note": "Tags open tickets for review every weekday morning.",
      "active": true,
      "updated_by_id": 3,
      "created_by_id": 3,
      "created_at": "2026-12-09T12:48:10.230Z",
      "updated_at": "2026-12-09T12:48:10.230Z"
   }

Update
------

Required permission: ``admin.scheduler``

``PUT``-Request sent: ``/api/v1/jobs/{id}``

Same payload shape as Create. A partial payload updates only the fields it
names, so ``{"active": false}`` stops the scheduler without deleting it.
``timeplan`` and ``perform`` are replaced as a whole, a map or action that is
missing from the payload is removed. Zammad recalculates ``next_run_at`` and
``matching`` on every save, and the response is the updated record, same
shape as the Create response.

Delete
------

Required permission: ``admin.scheduler``

.. danger:: **This is a permanent removal**

   Please note that removing schedulers cannot be undone.

``DELETE``-Request sent: ``/api/v1/jobs/{id}``

Response:

.. code-block:: json
   :force:

   # HTTP-Code 200 Ok

   {}

Search
------

Required permission: ``admin.scheduler``

``GET``-Request sent: ``/api/v1/jobs/search?query=stale``

Response:

.. code-block:: json
   :force:

   # HTTP-Code 200 Ok

   [
      {
         "id": 6,
         "name": "Tag stale open tickets",
         "object": "Ticket",
         "active": true,
         "next_run_at": "2026-12-10T06:00:00.000Z"
      }
   ]

A ``POST`` to the same endpoint takes the query in the body, the remaining
options for search requests are described in the
:doc:`introduction </api/intro>`. Search answers with the full records, the
example above is shortened to the fields a search is typically used for.

Run Now
-------

Required permission: ``admin.scheduler``

``POST``-Request sent: ``/api/v1/jobs/{id}/run``

The scheduler starts in the background, independent of its ``timeplan``. The
answer is ``202`` with an empty object:

.. code-block:: json
   :force:

   # HTTP-Code 202 Accepted

   {}

Zammad refuses the request while the scheduler is still running. The answer
is ``422`` and names the reason:

.. code-block:: json
   :force:

   # HTTP-Code 422 Unprocessable Content

   {
      "error": "This scheduler is already running.",
      "error_human": "This scheduler is already running.",
      "unprocessable_content": null
   }

A run sets ``running``, ``last_run_at`` and ``processed`` when it starts and
clears ``running`` again when it ends. An inactive scheduler can be run this
way, the ``active`` flag only controls the runs that the ``timeplan``
triggers.
