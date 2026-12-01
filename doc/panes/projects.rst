.. _project-explorer:
.. _panes-projects:

########
Projects
########

Spyder allows you to associate a given directory with a **Project**, which automatically saves and restores the files you have open in the :ref:`panes-editor` from the last time you opened that project.
With the :guilabel:`Projects` pane, you can browse all your project's files, regardless of your current working directory or :ref:`panes-files` location.

.. image:: /images/projects/projects-main.webp
   :alt: Spyder showing Project Explorer and projects menu

In addition, your project's root folder is used to set your working directory, and automatically added to the ``PYTHONPATH``, so you can easily import and work with any modules and packages you create inside of it.

.. note::

   Projects are completely optional and not imposed on users.
   All of Spyder's functionality (code completion, session saving, File Explorer, working directory, etc) is available without creating a project.



.. _panes-projects-creating:

==================
Creating a Project
==================

To create a project, click the :guilabel:`New Project` entry in the :guilabel:`Projects` menu, choose whether you'd like to associate a project with an existing directory or make a new one, and enter the project's directory name (if a new directory) and path.

.. video:: /images/projects/projects-new.webm
   :loop:
   :alt: Spyder showing opening a new project



.. _panes-projects-using:

=======================
Using the Projects Pane
=======================

Once a project is opened, the :guilabel:`Project` pane is shown, presenting a tree view of the current project's files and directories.
It allows you to perform all the same :ref:`operations <panes-files-operations>` as Spyder's :ref:`panes-files` pane.

.. image:: /images/projects/projects-standard.webp
   :alt: Spyder Project Explorer, displaying a directory tree of project files



.. _vcs-section:
.. _panes-projects-vcs:

============================
Working with version control
============================

The :guilabel:`Project` pane has basic integration with the `Git <Git_>`__ distributed version control system, just like :ref:`in the Files pane <panes-files-vcs>`.
You can commit or browse a file, directory or the entire repository via the respective commands in the context menu.

.. _Git: https://git-scm.com/

To use this functionality, the project must be located in a Git repository and the ``git`` and ``gitk`` commands must be on the system path.

.. video:: /images/projects/projects-git.webm
   :loop:
   :alt: Spyder showing Git integration in the Project pane



.. _panes-projects-related:

=============
Related panes
=============

* :ref:`panes-editor`
* :ref:`panes-files`
