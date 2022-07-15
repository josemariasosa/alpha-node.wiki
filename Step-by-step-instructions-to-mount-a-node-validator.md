# Near Stake Wars

Welcome to the step-by-step instructions to mount a Near node validator for the [**Stake Wars event**](https://near.org/stakewars/).

## 1. Set up a Virtual Machine

From all the alternatives in the market to host a server, I decided to use [Contabo](https://contabo.com/en/), a German 🇩🇪 Cloud VPS and Bare Metal server provider.

These are the current (2022-Jul-15) options for VPS:

![image](https://user-images.githubusercontent.com/39598219/179272887-8b060f86-e610-4a1d-8fe7-889110e7d02c.png)

I selected the most popular, CLOUD VPS M, and I paid for 3 months in advance a total of approximately: $50 USD. I'll list the specifications of my VM:

```
6 vCPU Cores
16 GB RAM
600 GB SSD
Ubuntu 20
```

# 2. Setting up a User

In order to login to a remote server for the first time I used `ssh`:

```sh
ssh root@your_server_ip_address
```

It is a good practice not to use the `root` user for all of the tasks in the server, so I created the `alpha` user following these steps:

```sh
adduser alpha
usermod -aG sudo alpha
```

Then I logged out, and logged back in using the `alpha` user.

```sh
ssh alpha@your_server_ip_address
```

All looks great now! For a full tutorial check [this article](https://www.digitalocean.com/community/tutorials/how-to-create-a-new-sudo-enabled-user-on-ubuntu-20-04-quickstart).

Before moving forward, I recommend to update the user's `~/.bashrc` file to personalize the terminal. I like to see whenever I'm in a git repository the branch I'm in, to avoid pushing any undesirable changes.

![image](https://user-images.githubusercontent.com/39598219/179275077-71162d00-3044-451a-bd71-9b97df894788.png)

If you want to see my configurations check my [**bash profile**](https://github.com/josemariasosa/jomtools/blob/master/bash/template/bash_profile_with_git.sh).


