# My self-hosted infrastructure on Scaleway

Why I run so many servers on a European cloud instead of paying for hosted services.

## The idea

I wanted to stop depending on paid services and host everything myself. I run my own servers on [Scaleway](https://www.scaleway.com/), a European cloud provider, so that I have the control I need.

## Why self-host

- **Control:** I decide what runs, how it is configured and when it changes.
- **Fewer paid services:** I replace subscriptions with software I operate.
- **European cloud:** my servers are with a European provider.
- **One job per server:** each service has its own instance.

## The servers

All are Scaleway Instances in PAR 1 (Paris, France).

### Files, photos and music

| Server | Instance type | What it does |
|---|---|---|
| `nextcloud` | PLAY2-MICRO | File sync and sharing |
| `immich` | PLAY2-MICRO | Photo and video library |
| `navidrome` | PLAY2-NANO | Streaming my own music collection |

### Business and Windows

| Server | Instance type | What it does |
|---|---|---|
| `dc01` | POP2-2C-8G-WIN | Windows domain controller |
| `sql` | POP2-8C-32G-WIN | SQL database server |
| `businesscentral` | POP2-2C-8G-WIN | Microsoft Dynamics 365 Business Central (ERP) |

### Management, security and monitoring

| Server | Instance type | What it does |
|---|---|---|
| `ansible` | PLAY2-PICO | Automating server configuration |
| `endpointcentral` | POP2-4C-16G-WIN | Device management and patching (ManageEngine Endpoint Central) |
| `wazuh` | PLAY2-MICRO | Security monitoring |
| `pulse` | PLAY2-NANO | Infrastructure monitoring |

## Monitoring

I added monitoring to my servers so I can keep an eye on all of them and stay in control.

## Backup and disaster recovery

I built backup and disaster recovery around an S3 bucket in [Scaleway Object Storage](https://www.scaleway.com/en/object-storage/), so that copies of data live outside the servers themselves.

```
Linux servers  -->  cron (every 2 hours)            -->  Scaleway S3 bucket
sql            -->  Task Scheduler (every 2 hours)  -->  Scaleway S3 bucket
```

| Servers | How they are backed up | Restore tested |
|---|---|---|
| Linux | Cron job every 2 hours | Yes |
| `sql` | PowerShell script: full backup of every database with checksums, uploaded with `rclone` every 2 hours | Not yet |
| `dc01`, `businesscentral`, `endpointcentral` | Not backed up yet | No |

The upload to the bucket copies files and never syncs, so removing a local backup on `sql` does not remove it from the bucket.

### What a full recovery needs on the Linux servers

| Server | What has to be recoverable |
|---|---|
| `nextcloud` | User files, database and configuration |
| `immich` | Photo and video library and its database |
| `navidrome` | Music files, database and configuration |
| `wazuh` | Configuration, rules, agent keys and any alert history worth keeping |
| `ansible` | Playbooks, inventory and vault files (vault password stored separately) |
| `pulse` | Configuration and history |

### Next steps

- Test a restore of the `sql` backups from the bucket.
- Add backups for the remaining Windows servers:

| Server | What needs to be backed up |
|---|---|
| `dc01` | System state, including Active Directory |
| `businesscentral` | Server configuration, customisations and licence (check which server holds its database) |
| `endpointcentral` | Product backup, including its database |

## The trade-off

Self-hosting moves the work to me. Servers still cost money, some of this software is commercially licensed, and these jobs are now mine:

- Security updates and access control
- Backups, and testing that they restore
- Responding when something goes down
- Watching the monthly bill

## A note on secrets

This repo explains the setup. It should never contain passwords, API keys, private SSH keys or server IP addresses.
