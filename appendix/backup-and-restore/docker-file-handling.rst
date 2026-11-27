File Handling Examples
======================

If you're not sure how to handle the backup files and how to create the
``restore`` directory in the Docker volume, you can find some examples below.

Restore Inside the Same Stack
-----------------------------

**Requires:** console access to the zammad-backup container.

If you want to restore a backup from the same stack, you just have to create
the directory and copy/move the files into it. The following example starts the
**zammad-backup** container and copies *all* .gz files from the backup directory
into the restore directory:

.. code-block:: console

   $ docker compose run --rm zammad-backup bash -c "mkdir /var/tmp/zammad/restore; cp /var/tmp/zammad/*.gz /var/tmp/zammad/restore -v"

Now start the stack to execute the restore process.

Restore from Another Installation
---------------------------------

**Requires:** console access to the host system and the zammad-backup container.

To **obtain** your backup files from another Docker Compose deployment, one way
is to copy it to the host system with ``docker compose cp``:

.. code-block:: console

   $ docker compose cp zammad-backup:/var/tmp/zammad/ /path/to/your/host/directory/

In case you are searching for your backup files from a package installation,
have a look at the :doc:`/appendix/backup-and-restore/index` section. You don't
need a full dump for restoring your backup.

To **restore** the backup, place your files in a folder called ``restore``
on the host system. This folder is mounted temporarily to ``/restore`` in
the backup container. The directory then gets copied to the actual directory:

.. code-block:: console

   $ docker compose run --rm -v /path/to/your/host/directory:/restore zammad-backup bash -c "cp -rv /restore /var/tmp/zammad/"

Now start the stack to execute the restore process.

Use a Web GUI
-------------

**Requires:** console access to the host system or access to a graphical
Docker front end that can deploy containers.

This can be useful if you deployed Zammad with a graphical Docker front end
and have limited access to the host system.

Our example uses the tool `filebrowser <https://filebrowser.org/>`_, but any
similar tool should work too. If you'd like to use such a tool permanently, make
sure to provide additional volumes for persistence (e.g. for their database).

.. hint:: The steps below cover the restore process by uploading files. To get
   your backup files in the same way from another stack, you can follow steps
   1-4 below and simply map the **zammad-backup** volume of your *old* stack.
   Then you can download the files, stop and remove the filebrowser container
   and redeploy it, following the steps below.

#. Deploy filebrowser

   Either run a one-off container from the console. It provides the volume of
   **zammad-backup** and a port under which you want to access the web UI:

   .. code-block:: console

      $ docker run --pull always -v <project>_zammad-backup:/srv -p 8089:80 filebrowser/filebrowser

   The volume is named after the Compose project of your stack, followed by
   ``_zammad-backup``, e.g. ``zammad-docker-compose_zammad-backup`` for a
   stack deployed from the cloned repository. ``--pull always`` gets you a
   current image, see step 3.

   Or deploy a container from your Docker front end with these settings:

   - Image: ``filebrowser/filebrowser``. Pull the image before deploying it,
     so an older cached image isn't reused.
   - Port mapping: a free host port mapped to port ``80`` in the container
   - Volume: map the ``zammad-backup`` volume of the target stack to ``/srv``
     in the container. It's the volume mounted at ``/var/tmp/zammad`` in that
     stack's ``zammad-backup`` container, not just any volume whose name
     contains ``zammad-backup``.
   - Name: any name that is not already in use

#. After the container is started, go to the web interface by using the IP
   address and the port you defined.
#. Log in as ``admin``. Current filebrowser versions generate a random admin
   password on first start and record it in the container log. Read it from
   the log, e.g. from the console:

   .. code-block:: console

      $ docker logs <container-name>

   In a graphical Docker front end, open the log of the filebrowser container
   there instead.
#. You should now see at least 2 .gz files including a timestamp.
#. The backup files are written by the root user of the ``zammad-backup``
   service, so filebrowser can't create folders in the volume yet. Grant write
   access to the volume root for the user filebrowser runs as (user ID
   ``1000``). While you prepare the restore the stack is stopped, so its
   containers can't be entered from a console. Run the command in a one-off
   container instead. From the Docker Compose CLI, in the stack's repository
   folder, with the project name from the volume in step 1:

   .. code-block:: console

      $ docker compose -p <project> run --rm --no-deps zammad-backup chown 1000:1000 /var/tmp/zammad

   ``--no-deps`` keeps the dependent services stopped. In a graphical Docker
   front end, deploy a throwaway container from an image that runs as root,
   e.g. ``alpine`` with the command ``chown 1000:1000 /var/tmp/zammad``, and
   map the target stack's ``zammad-backup`` volume to ``/var/tmp/zammad`` as
   the volume bullet in step 1 describes. Remove the container afterwards.

   If you want to keep the current owner of the directory, use ``setfacl -m
   u:1000:rwx /var/tmp/zammad`` instead of the ``chown``, from a throwaway
   container whose image provides ``setfacl``. Don't make the backup files
   themselves world-writable. Only their folder needs write access.
#. Create a **New folder** by using the button on the left side. Name it
   ``restore``.
#. Enter this folder and upload your backup files (on the top right corner with
   the up arrow). If the upload fails, it might be required to change the
   permissions of the files (e.g. readable for everyone).

Now start the stack to execute the restore process. After that, you can safely
delete the renamed folder and stop the filebrowser.
