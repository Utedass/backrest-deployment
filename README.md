# Saker att åstadkomma

1. Hosta backrest som del i docker compose
1. På något vis exponera backrest-interfacet på nätverket
1. Gör backup
1. Starta från blankt och återställa från backup
1. Skriv steg-för-steg-instruktion för allt

## Backrest setup from scratch

Clone this repo.

Make sure to bind the volumes that you'd like to keep backed up into `/userdata/subdir`. This could be local files or other named docker volumes.

Configure a reverse proxy to access this through the docker network named `backup_network` on port 9898. Optionally expose 9898 using a port directive in the docker compose file, which will then be unencrypted:

```
...
    networks:
      - backup_network
    ports:
      - 9898:9898
```

Start backrest:

```
docker compose up -d
```

Access the backrest web gui, either through your reverse-proxy or exposed port. If using your exposed port, and your local computer, you would access http://localhost:9898

Firstly configure the login options and instance naming. The instance name can be whatever, but it cannot be changed later.

Then add a local repository for saving backups locally. You only need to specify a repo name, URI and password. The URI should be under the `/repos/` path to be accessible from the host system.
![Fields to fill in](figures/local-file-repo.png)

It is super important that you remember or store the password somewhere safe. Without it you backup will be encrypted with NO WAY of retrieving the data from it.

Then you can add backup plans. The first backup plan you should consider is backing up this Backrest instance's configuration. So that you can easily come online in the future. You should backup `/config` and `/root/.config/rclone`. You may exclude the config backup files. Set the backup schedule and retention policy as you like, or use the default values.
![alt text](figures/backup-plan-backrest-config.png)

It could, I guess, also be wise to backup your docker-compose.yml after you have added all your volumes needing backups.

Make a backup directly, and preferrably anytime you alter the backrest config:
![Button to click](figures/backup-plan-backup-now.png)

Then you can add additional folders to be backed up in the same way.
![Backup plan CRM system](figures/backup-plan-crm-system.png)

## Adding advanced remote repositories

It is a bit wonky to add remotes that relies on the rclone utility.

To invoke the rclone utility, belonging to the backrest instance, run for example: `docker exec -it backrest rclone config`

You might need to run another rclone thingy locally to be able to authorize for some services, since there is no web browser or network access for this inside this docker compose project.

For example, authentication for google drive from your local computer might look like this:

```
docker run -p 53682:53682 rclone/rclone authorize "drive" "msl85k90X2ZvbGRlcl9mOk725kKoeDJCcmVCSVJReUdfOUk5LVEzTGotWHJpd2NTX0Z2XyIsInNjb3BlIjoiZHJpdmUifQ"
```

Then to add this repository in the Web UI you specify the URI such as `rclone:my-gdrive:a-folder-on-my-google-drive`.
![Setting up rclone remote repo](figures/rclone-remote-repo.png)

## Backrest, setup from old config

Follow the instructions of how to setup from scratch until you have named the instance but before adding any repository.

Then, copy your old repository into the `repos` folder probably on your host. After you have copied it there, add the repo in the web UI according to the step in setup from scratch, making sure the `Repository URI` points to the copied repository. You need to specify the same password as when the repo was created, to be able to decrypt the data.

When you have done this, you should be able to access and restore from the repo.

Sadly, it is only possible to restore to an empty directory. So my suggestion is that you restore the backed up config to `/config/restore` or something along those lines. Then shut down the backrest instance, replace the config to the correct paths, and run it again.
![Restore button](figures/restore-button.png)

You need to double-click the restore button.
![Restore path](figures/restore-path.png)

Then shut down the instance with `docker compose down`.
You should now be able to arrange the config as intended.
![Overwrite config](figures/overwrite-config.png)

## Backrest, restore data

Restoration can sadly only be performed to empty folders. Thus, you cannot directly overwrite existing config in the services you have backed up.

It might work well if you, on a blank system, start this docker compose project first. So that all docker volumes and folders are empty. Then you can just restore the files to their original paths, before you start the original services.

Also, I am not sure as to how the permissions will be preserved.

Well, at least you have the files, good luck!
