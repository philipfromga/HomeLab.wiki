# Installing Microk8s from my Ansible playbook

<pre lang=bash>philiprodgers@Philips-M2-MacBook-Pro ansible % ansible-playbook -i labservers --extra-vars 'ansible_become_pass=$mypassword' install_microk8s.yml

PLAY [all] ************************************************************************************************************************************

TASK [Gathering Facts] ************************************************************************************************************************
ok: [mini1]
ok: [mini3]
ok: [mini2]

TASK [Snap install MicroK8s.] *****************************************************************************************************************
[DEPRECATION WARNING]: The DependencyMixin is being deprecated. Modules should use community.general.plugins.module_utils.deps instead. This
feature will be removed from community.general in version 9.0.0. Deprecation warnings can be disabled by setting deprecation_warnings=False in
 ansible.cfg.
changed: [mini1]
changed: [mini2]
changed: [mini3]

TASK [Add user to microk8s group] *************************************************************************************************************
changed: [mini1]
changed: [mini3]
changed: [mini2]

TASK [Make kube directory] ********************************************************************************************************************
changed: [mini1]
changed: [mini2]
changed: [mini3]

PLAY RECAP ************************************************************************************************************************************
mini1                      : ok=4    changed=3    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
mini2                      : ok=4    changed=3    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
mini3                      : ok=4    changed=3    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0

philiprodgers@Philips-M2-MacBook-Pro ansible %</pre>