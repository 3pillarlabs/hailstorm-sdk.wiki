Read this if your are looking to install the Hailstorm application suite on an EC2 instance.

This needs the additional Vagrant [vagrant-aws plugin](https://github.com/mitchellh/vagrant-aws). The Vagrant setup
uses the same credentials as created by the ``aws-cli`` tools. If you don't have that installed and configured, you'll
have to set it up first.

* Create a ``.aws`` directory in your home folder
```bash
$ mkdir ~/.aws
```

* Create a ``.aws/credentials`` file that has the format -

```
$ cat ~/.aws/credentials
[default]
aws_access_key_id = <YOUR ACCESS KEY ID>
aws_secret_access_key = <YOUR AWS SECRET ACCESS KEY>
```

Once this is setup, create a copy of ``vagrant-aws-sample.yml`` and name the copy as ``vagrant-aws.yml``. Fill the values that are not commented out, and optionally modify the defaults (such as ``region``) if needed.

```bash
vagrant up aws --provider aws
```

The setup is also aware of multiple profiles in the ``~/.aws/credentials`` file. Suppose you have an additional set
of credentials as -
```
$ cat ~/.aws/credentials
[alpha]
aws_access_key_id = <YOUR ACCESS KEY ID>
aws_secret_access_key = <YOUR AWS SECRET ACCESS KEY>
```

```bash
AWS_PROFILE=alpha vagrant up aws --provider aws
```

In order to SSH to your instance or perform any operation, you need to use the appropriate VM name ``aws``. This is
standard Vagrant usage and should be straightforward for any Vagrant user.
```bash
vagrant ssh aws
vagrant halt aws
```
