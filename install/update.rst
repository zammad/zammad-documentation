Updating Zammad
===============

.. include:: /install/includes/hosted-services.rst

Before updating Zammad, we strongly recommend to take a look at our
`release notes`_. You can find information about features and fixes as well as
technical remarks and breaking changes.

Be aware that you **should not** skip major Zammad versions while updating.
That means, for example, your upgrade path from version 2.4 to 5.1 (assuming
this is the current stable) would be:
``2.4`` → ``3.0`` → ``4.0`` → ``5.0`` → ``latest stable (5.1)``

If you don't have time for updating all the time, please consider
using `Zammad hosting`_ for your and your customers' safety.

.. _release notes: https://zammad.com/en/releases
.. _Zammad hosting: https://zammad.com/en/pricing

.. hint:: This page describes how to update Zammad only. In case you want to
   update your host operating system too, have a look at
   :doc:`host-upgrade-repo-migration`.

.. tabs::

   .. tab:: Package Installation

      Step 1: Ensure dependencies
         Before proceeding, double-check that your system environment matches
         :doc:`Zammad's requirements </prerequisites/software>`.

      Step 2: Stop Zammad
         .. code-block:: console

            $ sudo systemctl stop zammad

      Step 3: Backup Zammad
         See :doc:`/appendix/backup-and-restore/index` for more information.

      Step 4: Update Zammad
         .. note::
            If you update your complete system and there are updates for Zammad
            **and** your database server, this could lead to errors because your
            database may not be online again when Zammad is updated.

            In such a case, you might want to exclude Zammad from updating
            temporarily as you can see in the commands below.

         .. tabs::

            .. tab:: Ubuntu / Debian

               Update package index:

               .. code-block:: console

                  $ sudo apt update

               Disable updates for Zammad:

               .. code-block:: console

                  $ sudo apt-mark hold zammad

               Update all packages except Zammad:

               .. code-block:: console

                  $ sudo apt upgrade

               Re-enable updates for Zammad:

               .. code-block:: console

                  $ sudo apt-mark unhold zammad

               Update Zammad:

               .. code-block:: console

                  $ sudo apt upgrade

            .. tab:: OpenSUSE / SLES

               Update package index:

               .. code-block:: console

                  $ sudo zypper refresh

               Disable updates for Zammad:

               .. code-block:: console

                  $ sudo zypper addlock zammad

               Update all packages except Zammad:

               .. code-block:: console

                  $ sudo zypper update

               Re-enable updates for Zammad:

               .. code-block:: console

                  $ sudo zypper removelock zammad

               Update Zammad:

               .. code-block:: console

                  $ sudo zypper update


            .. tab:: CentOS / RHEL

               Update all packages except Zammad:

               .. code-block:: console

                  $ sudo dnf upgrade --exclude zammad

               Update Zammad:

               .. code-block:: console

                  $ sudo dnf upgrade

            The package comes with maintenance scripts that will run regular
            tasks during updates for you. However, you should **always** have
            a look at the outputs these helper scripts generate. Ignoring said
            output may lead to incomplete updates that may corrupt data or
            lead to issues.

      Step 5: Additional steps
         Check release notes
            If not already done, check our `release notes`_ if extra steps are
            necessary and perform them, if applicable.

         Updating Elasticsearch
            Updating Elasticsearch may be relevant, too. Make sure to have a
            supported version of Elasticsearch installed (see
            :ref:`software prerequisites <prerequisites_elasticsearch>` for
            supported versions).

            If you have to update Elasticsearch, please have a look at their
            `documentation <https://www.elastic.co/guide/en/elasticsearch/reference/current/setup-upgrade.html>`_
            and follow the instructions.

      Step 6: Rebuild Elasticsearch index (optional)
         Only needed if the release note tells you to rebuild the Elasticsearch
         index.

         Without specifying CPU cores:

         .. code-block:: console

            $ zammad run rake zammad:searchindex:rebuild

         With specifying the number of CPU cores to use (example: 8):

         .. code-block:: console

            $ zammad run rake zammad:searchindex:rebuild[8]

      Step 7: Log into Zammad
         Yes, that's it!

   .. tab:: Docker Installation

      .. hint::

         Docker Compose stack updates may require extra steps or introduce breaking changes. Always check the
         `Docker Compose release notes <https://github.com/zammad/zammad-docker-compose/releases>`_
         for updating instructions first.

      .. hint::

         If you want to update Zammad to a specific version, use the ``VERSION``
         environment variable
         (`example <https://github.com/zammad/zammad-docker-compose/blob/master/.env.dist>`_
         with further explanation) and specify the version number.

      Updating Docker Compose based Installations
         .. code-block:: console

            $ cd zammad-docker-compose

         .. code-block:: console

            $ git pull

         .. code-block:: console

            $ docker compose pull

         .. code-block:: console

            $ docker compose up -d

      Updating Graphical UI based Installations
         If you deployed the stack with a graphical Docker front end, pull
         the updated images before or during the redeployment. Redeploying
         alone keeps the images cached on the Docker host, so Zammad would
         run the old version. Which files the redeployment uses depends on
         how the stack was created:

         - **Deployed from a repository**: redeploy the stack from the same
           repository, so the front end fetches the updated files.
         - **Created from a pasted Compose recipe**: when a release changes
           the recipe, replace the Compose content with the current
           `docker-compose.yml
           <https://raw.githubusercontent.com/zammad/zammad-docker-compose/master/docker-compose.yml>`_
           before redeploying. Keep dependency versions compatible with the
           Zammad version you run: the recipe defaults track the latest
           release, so pin variables like ``ELASTICSEARCH_VERSION`` in your
           environment if you stay on an older ``VERSION``. Merge your own
           adjustments and scenario settings into the fresh recipe first, in
           the order described in the :ref:`Customizing the Zammad Stack
           <customizing-stack>` section, or they are lost with the replaced
           content.

      Rebuild Elasticsearch index (optional)
         Only needed if the release note tells you to rebuild the Elasticsearch
         index.

         .. Rebuild commands used in appendix/backup-and-restore/docker-compose-rst
         .. When changing, make sure to adjust the reference there as well

         Without specifying CPU cores:

         .. code-block:: console

            $ docker compose run --rm zammad-railsserver bundle exec rake zammad:searchindex:rebuild

         With specifying CPU cores to use (example: 8):

         .. code-block:: console

            $ docker compose run --rm zammad-railsserver bundle exec rake zammad:searchindex:rebuild[8]

         If you don't use the Docker Compose CLI, open a console on the
         running ``zammad-railsserver`` container in your Docker front end
         and run the same ``bundle exec`` commands there.
