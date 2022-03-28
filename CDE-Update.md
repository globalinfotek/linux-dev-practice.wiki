The Common Development Environment (CDE) will be periodically updated throughout the life of this project.  Maybe the `Vagrantfile` was updated.  Maybe more commands were added to the `provision.sh`.  Maybe a new task was added to the Ansible playbook.  Regardless of how, you will likely need to purposefully update your own copy of the CDE.  Here's how.




Short version (AKA Update Existing CDE):

    git checkout LIDE-002
    git pull
    vagrant up --provision

-or-

Long version (AKA From Scratch):

    vagrant destroy (Use this command with care)
    git checkout LIDE-002
    git pull
    vagrant up
