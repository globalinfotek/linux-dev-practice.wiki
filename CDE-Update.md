# CDE Updates

## When to update

The Common Development Environment (CDE) will be periodically updated throughout the life of this project.  Maybe the `Vagrantfile` was updated.  Maybe more commands were added to the `provision.sh`.  Maybe a new task was added to the Ansible playbook.  Regardless of how, you will likely need to purposefully update your own copy of the CDE.  Here's how.

## How to update

Choose one of the following options based on your need.

### Easy

If your CDE is already running: `vagrant provision`

### Short

If your CDE is halted: `vagrant up --provision`

### Long version

**WARNING:** The `destroy` command will delete your CDE and you will lose any work or changes not saved in the repo directory.

```
vagrant destroy
vagrant up
```
