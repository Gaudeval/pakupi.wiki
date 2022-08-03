## Add user to the cluster

New users should be added on the Controller, such they are recognised by all workers. After adding a user, remember to rebuild NIS maps, either manually or by running the NIS setup script again.

As an alternative, the `util-adduser.yaml` playbook performs those steps for you. You have to specify the `pakupi_user` and `pakupi_password` variables:
```
ansible-playbook -i inventory.ini util-adduser.yaml  -e "pakupi_user=USER pakupi_password=PASSWORD"
```