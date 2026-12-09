Welcome to Aviso's documentation!
=================================

.. warning::

   **This documentation is for Aviso v1 (pyaviso), which is no longer
   maintained.** It is kept for reference only and will be archived soon. Aviso
   has been re-engineered and is now developed as two separate, actively
   maintained projects. Please migrate to them:

   * **Aviso client** —
     `documentation <https://sites.ecmwf.int/docs/aviso-client/main/>`_,
     `source code <https://github.com/ecmwf/aviso-client>`_
   * **Aviso server** —
     `documentation <https://sites.ecmwf.int/docs/aviso-server/main/>`_,
     `source code <https://github.com/ecmwf/aviso-server>`_

Aviso is a software developed by ECMWF that allows to notify  **time-critical events** across HPC and Cloud systems in order to enable workflows among multiple domains.

It allows users to:

* Define events that require notification
* Define triggers to be executed once a notification is received
* Send and receive notifications

This enables the creation of automatic workflows, timely triggered as events are notified.

See :ref:`overview` for more information.


.. toctree::
   :maxdepth: 1
   :caption: User Guide:

   guide/overview
   guide/getting_started
   guide/define_my_listener
   guide/python_api
   guide/examples
   guide/testing_my_listener
   guide/catch_up
   guide/make_your_event
   guide/running_service
   guide/aviso_ecmwf

.. toctree::
   :maxdepth: 1
   :caption: Reference:

   reference/configuration
   reference/triggers
   reference/notification_cli
   reference/python_api
   reference/config_manage

.. toctree::
   :maxdepth: 1
   :caption: Contributing:

   contributing/whats_new
   contributing/how_to
   contributing/aviso_client
   contributing/aviso_server
   


License 
-------

*Aviso* is available under the open source `Apache License`__. In applying this licence, ECMWF does not waive the privileges and immunities 
granted to it by virtue of its status as an intergovernmental organisation nor does it submit to any jurisdiction.

__ http://www.apache.org/licenses/LICENSE-2.0.html