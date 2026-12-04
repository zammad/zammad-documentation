Install with Docker
===================

.. include:: /install/includes/hosted-services.rst

Zammad can be deployed using Docker Compose, either from the command line or
from any graphical Docker front end that can create Compose stacks on a
standalone Docker host. Docker Swarm is not supported.

.. hint::

   We document the Zammad application and its Compose stack, not the
   surrounding Docker tooling. If you choose to run Zammad via Docker,
   support is only provided for the Zammad application.

Prerequisites
-------------

- Make sure your Docker Compose setup matches the
  `requirements <https://github.com/zammad/zammad-docker-compose#requirements>`_
  you can find in the README of Zammad's Docker Compose repository.
- Make sure to have at least 4 GB of RAM to run the containers.
- Adjust your host's settings to run Elasticsearch properly:

  .. code-block:: console

     $ sudo sysctl -w vm.max_map_count=262144

Deployment
----------

With Docker Compose
^^^^^^^^^^^^^^^^^^^

Step 1: Clone the GitHub Repo
   .. code-block:: console

      $ git clone https://github.com/zammad/zammad-docker-compose.git

   Make sure to run ``git pull`` frequently to fetch updates.
   Alternatively, you can download the files from
   `the releases page <https://github.com/zammad/zammad-docker-compose/releases>`_.

Step 2: Adjust Environment as Needed
   In some cases, our default environment is not what a Docker Compose user is
   looking for. You can customize the stack using pre-defined scenarios and
   adjust environment variables. Jump to the
   :ref:`customization section <customizing-stack>` below to find more
   information.

Step 3: Start the stack
   .. code-block:: console

      $ cd zammad-docker-compose

   .. code-block:: console

      $ docker compose up -d

   Optional: Use an additional ``.yml`` file to use a pre-defined scenario.
   Read on in the :ref:`Customizing the Zammad Stack <customizing-stack>`
   section.

   After the stack is ready, you can access Zammad via the configured Docker
   host and port, e.g. ``http://localhost:8080/``.

With a Graphical UI
^^^^^^^^^^^^^^^^^^^

Stack-capable Docker front ends (web UIs that create Compose stacks) deploy
Zammad with the same values a repository build uses:

- **Repository**: ``https://github.com/zammad/zammad-docker-compose``
- **Reference / branch**: ``master``
- **Compose path**: ``docker-compose.yml``

If your front end supports it and you'd rather add a Compose recipe than
build from a repository, copy the default from `docker-compose.yml
<https://raw.githubusercontent.com/zammad/zammad-docker-compose/master/docker-compose.yml>`_.

Give the stack a name of your choice and deploy it. The first deployment may
take a while until the Docker images are fetched. After the stack is ready,
you can access Zammad via the configured Docker host and port,
e.g. ``http://localhost:8080/``.

For the clicks that are specific to your front end, see its own
documentation.

Exposing the Stack via HTTPS
----------------------------

To publish a Zammad stack on the internet, it needs to be secured via the HTTPS
protocol. To achieve that without modifying the Zammad stack, you can:

- Use a reverse proxy like Nginx Proxy Manager (NPM). It has a GUI that provides
  an easy `Let's Encrypt <https://letsencrypt.org/>`_ integration.
- Use a cloudflare tunnel, which provides SSL termination.

Both scenarios are covered in the
:doc:`Docker Compose scenarios section <docker-compose/docker-compose-scenarios>`.

Single sign-on with Kerberos uses the same reverse proxy, see
:doc:`/appendix/single-sign-on`.

.. _customizing-stack:

Customizing the Zammad Stack
----------------------------

The Zammad Docker Compose stack is ready to run with its default settings. You
can adapt it to your environment by loading predefined scenario files, adjusting
environment variables and adding files specific to your instance.

See the :doc:`Docker Compose scenarios section
<docker-compose/docker-compose-scenarios>` for supported use cases and detailed
instructions on loading scenario files. To change individual settings, use the
:doc:`Docker-specific environment variables
</appendix/environment-variables>`.

If you deployed the stack with Docker Compose by cloning the repository, use
its ``local/`` directory for files that belong only to your instance. See
:ref:`customize the stack locally <customize-stack-locally>` for details.

.. toctree::
   :hidden:
   :maxdepth: 1

   /install/docker-compose/docker-compose-scenarios


.. _docker-run-commands:

How to Run Commands in the Stack
--------------------------------

Execute commands in your Docker stack by calling ``rails`` or ``rake`` via one
of the following methods by using ``bundle exec``.

Directly execute a specific command:

.. code-block:: console

   $ docker compose run --rm zammad-railsserver bundle exec rails r '...your rails command here...'

Run the interactive Rails console to manually enter Rails commands:

.. code-block:: console

   $ docker compose run --rm zammad-railsserver bundle exec rails c

Via ``docker compose exec``:

.. code-block:: console

   $ docker compose exec zammad-railsserver bundle exec rails r '...your rails command here...'

If you need to retrieve information from the Rails server, you can place
for example ``pp`` (pretty print) in front of your Rails command. This
leads to an output in your terminal.

If you don't use the Docker Compose CLI, open a console on the running
``zammad-railsserver`` container in your Docker front end and run the same
``bundle exec`` commands there.

Backup & Restore
----------------

Because the backup and restore procedure is different than for the package
installation, we created a dedicated
:doc:`/appendix/backup-and-restore/docker-compose` page for that.

.. _software-bill-of-materials:

Software Bill of Materials
--------------------------

The Zammad image from 7.4 on carries a
:doc:`Software Bill of Materials </appendix/software-bill-of-materials>`,
which you can read out of the image without running it.
