Welcome to the himmelblau wiki!

# Installing Himmelblau

Currently Himmelblau is only packaged for openSUSE Tumbleweed.

On openSUSE Tumbleweed, add the testing repo:

```shell
sudo zypper ar -e https://mirrorcache-us.opensuse.org/repositories/network:/samba:/TESTING/openSUSE_Factory/network:samba:TESTING.repo
```

Refresh the repos, and install himmelblau:

```shell
sudo zypper ref && sudo zypper in himmelblau
```