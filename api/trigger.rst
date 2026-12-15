Trigger
=======

.. note::

   Triggers can run a ``notification.webhook`` action that references a
   :doc:`Webhook </api/webhook>` by id
   (``{"notification.webhook": {"webhook_id": <id>}}``) instead of, or
   alongside, ``notification.email``, create the webhook first, then
   point the trigger's perform action at its ``id``.

List
----

Required permission: ``admin.trigger``

``GET``-Request sent: ``/api/v1/triggers``

Response:

.. code-block:: json
   :force:

   # HTTP-Code 200 Ok

   [
      {
         "id": 2,
         "name": "auto reply (on follow-up of tickets)",
         "condition": {
            "ticket.action": {"operator": "is", "value": "update"},
            "article.sender_id": {"operator": "is", "value": 2},
            "article.type_id": {"operator": "is", "value": [1, 5, 11]}
         },
         "perform": {
            "notification.email": {
               "body": "<div>Your follow-up for <b>(#{config.ticket_hook}#{ticket.number})</b> has been received and will be reviewed by our support staff.</div>\n<br/>\n<div>To provide additional information, please reply to this email or click on the following link:\n<a href=\"#{config.http_type}://#{config.fqdn}/#ticket/zoom/#{ticket.id}\">#{config.http_type}://#{config.fqdn}/#ticket/zoom/#{ticket.id}</a>\n</div>\n<br/>\n<div>Your #{config.product_name} Team</div>\n<br/>\n<div><i><a href=\"https://zammad.com\">Zammad</a>, your customer support system</i></div>",
               "recipient": "article_last_sender",
               "subject": "Thanks for your follow-up (#{ticket.title})"
            }
         },
         "disable_notification": true,
         "localization": null,
         "timezone": null,
         "note": null,
         "activator": "action",
         "execution_condition_mode": "selective",
         "active": false,
         "updated_by_id": 1,
         "created_by_id": 1,
         "created_at": "2026-09-07T06:40:27.193Z",
         "updated_at": "2026-09-07T06:40:27.193Z"
      }
   ]

.. note::

   ``recipient: "article_last_sender"`` emails whoever wrote the
   triggering article. In this example that is always the customer,
   because the condition requires ``article.sender_id`` to be ``2``
   (Customer). If an agent wrote the article, the agent would receive the
   email instead. Use ``recipient: "ticket_customer"`` (see Create below)
   to always target the customer regardless of who performed the action.

Show
----

Required permission: ``admin.trigger``

``GET``-Request sent: ``/api/v1/triggers/{id}``

Response:

.. code-block:: json
   :force:

   # HTTP-Code 200 Ok

   {
      "id": 4,
      "name": "Notify customer on auto-close",
      "condition": {
         "operator": "AND",
         "conditions": [
            {"name": "ticket.state_id", "operator": "is", "value": [4]}
         ]
      },
      "perform": {
         "notification.email": {
            "recipient": "ticket_customer",
            "subject": "Your ticket #{ticket.number} has been closed",
            "body": "<div>Your ticket <b>#{ticket.number}</b> has been closed. Thank you for contacting us.</div>"
         }
      },
      "disable_notification": false,
      "localization": null,
      "timezone": null,
      "note": "Sends a confirmation email when a ticket is closed.",
      "activator": "action",
      "execution_condition_mode": "selective",
      "active": true,
      "updated_by_id": 3,
      "created_by_id": 3,
      "created_at": "2026-09-24T12:31:52.822Z",
      "updated_at": "2026-09-24T12:31:52.822Z"
   }

Create
------

Required permission: ``admin.trigger``

``POST``-Request sent: ``/api/v1/triggers``

.. code-block:: json

   {
      "name": "Notify customer on auto-close",
      "condition": {
         "operator": "AND",
         "conditions": [
            {"name": "ticket.state_id", "operator": "is", "value": [4]}
         ]
      },
      "perform": {
         "notification.email": {
            "recipient": "ticket_customer",
            "subject": "Your ticket #{ticket.number} has been closed",
            "body": "<div>Your ticket <b>#{ticket.number}</b> has been closed. Thank you for contacting us.</div>"
         }
      },
      "disable_notification": false,
      "activator": "action",
      "execution_condition_mode": "selective",
      "active": true,
      "note": "Sends a confirmation email when a ticket is closed."
   }

.. note::

   ``condition`` accepts two shapes: a flat object keyed by field name
   (as shown in the List example above, matching Zammad's stock
   triggers) and the explicit
   ``{"operator": "AND", "conditions": [...]}`` form used above.

In this example, closing a ticket results in the ticket's customer
receiving a confirmation email, because ``recipient:
"ticket_customer"`` always resolves to the customer regardless of who
performed the closing action.

Response:

.. code-block:: json
   :force:

   # HTTP-Code 201 Created

   {
      "id": 4,
      "name": "Notify customer on auto-close",
      "condition": {
         "operator": "AND",
         "conditions": [
            {"name": "ticket.state_id", "operator": "is", "value": [4]}
         ]
      },
      "perform": {
         "notification.email": {
            "recipient": "ticket_customer",
            "subject": "Your ticket #{ticket.number} has been closed",
            "body": "<div>Your ticket <b>#{ticket.number}</b> has been closed. Thank you for contacting us.</div>"
         }
      },
      "disable_notification": false,
      "localization": null,
      "timezone": null,
      "note": "Sends a confirmation email when a ticket is closed.",
      "activator": "action",
      "execution_condition_mode": "selective",
      "active": true,
      "updated_by_id": 3,
      "created_by_id": 3,
      "created_at": "2026-09-24T12:31:52.822Z",
      "updated_at": "2026-09-24T12:31:52.822Z"
   }

Update
------

Required permission: ``admin.trigger``

``PUT``-Request sent: ``/api/v1/triggers/{id}``

Same payload shape as Create above. Response is the updated record, same
shape as Show/Create with ``updated_at`` refreshed.

.. note::

   A partial payload works too, e.g. ``{"active": false}`` to toggle
   just that field. To update a trigger by name, look up its ``id`` via
   ``GET /api/v1/triggers`` first, then send the ``PUT`` request to
   ``/api/v1/triggers/{id}``.

Delete
------

Required permission: ``admin.trigger``

.. danger:: **This is a permanent removal**

   Please note that removing triggers cannot be undone.

``DELETE``-Request sent: ``/api/v1/triggers/{id}``

Response:

.. code-block:: json
   :force:

   # HTTP-Code 200 Ok

   {}

.. _perform_actions:

Perform Actions
---------------

``perform`` maps an action to the fields it changes. Each key names the
action, each value holds the parameters of that action. Most keys update a
``ticket.`` field, the others are actions with parameters of their own.

Attribute updates use ``ticket.<attribute>``, where attribute is the name of
a ticket field. ``value`` carries the new value, and for a field that
references another object Zammad accepts the id or the name, for a user the
login or email address. Two optional keys change how ``value`` is
written.

.. code-block:: json

   {
      "ticket.state_id": {"value": 4},
      "ticket.state": {"value": "closed"},
      "ticket.tags": {"operator": "add", "value": "spam"}
   }

``operator``
   Used by ``ticket.tags`` and takes ``add``, ``remove`` or ``replace``. On a
   ``date`` or ``datetime`` attribute it takes ``relative`` instead: ``range``
   names the unit (``minute``, ``hour``, ``day``, ``week``, ``month``,
   ``year``) and ``value`` the number of units, counted from the time of the
   change. ``{"operator": "relative", "range": "day", "value": 3}`` sets
   ``ticket.pending_time`` to three days from now, a negative ``value`` counts
   backward.

``pre_condition``
   Used by fields that reference a user. ``current_user.id`` writes the user
   who caused the change, which is the agent for a manually applied macro and
   the author of the ticket change for a trigger. ``specific`` writes the
   user from ``value``. ``not_set`` writes the system user (id 1). On
   ``ticket.unsubscribe`` it removes every subscription of the ticket
   instead. A scheduler has no acting user, so ``current_user.id`` does not
   apply there, use ``specific`` or ``not_set`` instead.

``article.note``
   Adds an internal article and requires ``subject``, ``body`` and
   ``internal``.

``notification.email``
   Sends an email and requires ``recipient``, ``subject`` and ``body``.

``notification.sms``
   Sends an SMS and requires ``recipient`` and ``body``.

``notification.webhook``
   Calls a :doc:`webhook </api/webhook>` by its id and requires
   ``webhook_id``.

``ai.ai_agent``
   Runs an AI agent and requires ``ai_agent_id``.

``checklist.add_from_template``
   Adds the checklist of a template and requires ``checklist_template_id``.

``ticket.action``
   Runs an action on the ticket itself. ``{"value": "delete"}`` deletes the
   ticket, ``{"value": "data_privacy_deletion_task"}`` schedules it for
   deletion by a data privacy task.

Zammad checks the required parameters when the record is saved. A missing one
is answered with ``422`` and a message that names the action and the key. A
deleted ticket stops the remaining actions of the same ``perform``.
