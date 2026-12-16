Macro
=====

.. note::

   A macro is a named set of changes that an agent applies to a ticket in one
   step, for example to close a ticket and tag it at the same time.

   ``admin.macro`` is required for every endpoint except List and Show, which
   ``ticket.agent`` may call as well. An agent only receives the macros that
   are active and available in the groups they work in. See the
   :admin-docs:`macro admin documentation </manage/macros.html>` for the
   interface side of this feature.

List
----

Required permission: ``admin.macro`` or ``ticket.agent``

``GET``-Request sent: ``/api/v1/macros``

Response:

.. code-block:: json
   :force:

   # HTTP-Code 200 Ok

   [
      {
         "id": 1,
         "name": "Close and tag as spam",
         "perform": {
            "ticket.state_id": {"value": 4},
            "ticket.tags": {"operator": "add", "value": "spam"},
            "ticket.owner_id": {
               "pre_condition": "current_user.id",
               "value": ""
            }
         },
         "active": true,
         "ux_flow_next_up": "next_task",
         "note": "example macro",
         "updated_by_id": 1,
         "created_by_id": 1,
         "created_at": "2026-12-09T12:39:46.573Z",
         "updated_at": "2026-12-09T12:39:46.573Z",
         "group_ids": []
      }
   ]

.. note::

   An agent gets only active macros that either have no group or are assigned
   to a group the agent may change or create tickets in. An admin gets every
   macro, inactive ones included.

Show
----

Required permission: ``admin.macro`` or ``ticket.agent``

``GET``-Request sent: ``/api/v1/macros/{id}``

Response is a single record, same shape as an entry of the List response. An
agent gets ``404`` for an inactive macro and for a macro outside their groups,
because the lookup only covers the macros the List endpoint returns.

Create
------

Required permission: ``admin.macro``

``POST``-Request sent: ``/api/v1/macros``

.. code-block:: json

   {
      "name": "Close and tag as spam",
      "perform": {
         "ticket.state_id": {"value": 4},
         "ticket.tags": {"operator": "add", "value": "spam"}
      },
      "ux_flow_next_up": "next_task",
      "note": "Closes the ticket and tags it as spam.",
      "active": true,
      "group_ids": [1]
   }

``perform``
   Takes the action map described in :ref:`Perform Actions <perform_actions>`.
   A macro always acts on a ticket, so attribute updates start with
   ``ticket.`` and the other actions keep their own keys.

``group_ids``
   Limits the macro to these groups, an empty list makes it available in
   every group.

``ux_flow_next_up``
   Decides what the agent interface opens after the macro ran and takes
   ``none``, ``next_task``, ``next_task_on_close`` or ``next_from_overview``.

``note``
   Free text, limited to 250 characters.

Response:

.. code-block:: json
   :force:

   # HTTP-Code 201 Created

   {
      "id": 3,
      "name": "Close and tag as spam",
      "perform": {
         "ticket.state_id": {"value": 4},
         "ticket.tags": {"operator": "add", "value": "spam"}
      },
      "active": true,
      "ux_flow_next_up": "next_task",
      "note": "Closes the ticket and tags it as spam.",
      "updated_by_id": 3,
      "created_by_id": 3,
      "created_at": "2026-12-09T12:39:46.573Z",
      "updated_at": "2026-12-09T12:39:46.548Z",
      "group_ids": [
         1
      ]
   }

Update
------

Required permission: ``admin.macro``

``PUT``-Request sent: ``/api/v1/macros/{id}``

Same payload shape as Create. A partial payload updates only the fields it
names, so ``{"active": false}`` deactivates a macro. ``perform`` is replaced
as a whole, an action that is missing from the payload is removed from the
macro. The response is the updated record, same shape as the Create
response.

Delete
------

Required permission: ``admin.macro``

.. danger:: **This is a permanent removal**

   Please note that removing macros cannot be undone.

``DELETE``-Request sent: ``/api/v1/macros/{id}``

Response:

.. code-block:: json
   :force:

   # HTTP-Code 200 Ok

   {}

Search
------

Required permission: ``admin.macro``

``GET``-Request sent: ``/api/v1/macros/search?query=spam``

Response:

.. code-block:: json
   :force:

   # HTTP-Code 200 Ok

   [
      {
         "id": 1,
         "name": "Close and tag as spam",
         "perform": {
            "ticket.state_id": {"value": 4},
            "ticket.tags": {"operator": "add", "value": "spam"}
         },
         "active": true,
         "ux_flow_next_up": "next_task",
         "note": "example macro"
      }
   ]

A ``POST`` to the same endpoint takes the query in the body, the remaining
options for search requests are described in the
:doc:`introduction </api/intro>`. Search answers with the full records, the
example above is shortened to the fields a search is typically used for.

Apply a Macro to a Ticket
-------------------------

Required permission: ``ticket.agent`` with update access to the ticket's
group, which Zammad checks on the ticket. An agent without it is refused with
``403``, or with ``422`` on a closed ticket. For the customer of the ticket or
a customer who holds a ticket sharing grant in the ticket's organization the
request still answers, but the update is limited to the fields a customer may
change and the macro is skipped.

A macro has its own endpoints for the record, but none for running it.
Zammad runs a macro as part of a ticket update, so the ticket change and the
macro actions happen in one request.

``PUT``-Request sent: ``/api/v1/tickets/{id}``

.. code-block:: json

   {
      "macro.id": 1,
      "macro.perform_changes": [
         "ticket.state_id",
         "ticket.tags",
         "ticket.owner_id"
      ]
   }

Both parameters are required. ``macro.perform_changes`` lists the actions
Zammad runs after it saved the ticket. At least one listed key has to exist in
the macro's ``perform``: a key the macro does not carry is ignored, and a list
without a single matching key is answered with ``500`` and ``The given macro
contains no valid actions, stopping!``, which also rolls back the ticket
change of the same request. To run a whole macro, name every key of its
``perform``. The agent interface sends a shorter list because it applies the
field changes itself before it submits, so only the actions that need the
saved ticket remain.

The macro itself has to be active, and the ticket's group has to be one of its
``group_ids`` unless the macro has no groups. A macro that fails either check
is skipped together with the ticket update of the same request: the request
answers ``200`` with the unchanged ticket and creates no article. Check
``active`` and ``group_ids`` before you name a macro. The agent interface lists
the active macros of the groups the agent may change or create tickets in, a
wider list that does not look at the ticket's group.

A request that carries only ``macro.id`` or only ``macro.perform_changes``
still updates the ticket and skips the macro without an error. The rest of the
payload and the response are described on the :doc:`ticket page
</api/ticket>`.
