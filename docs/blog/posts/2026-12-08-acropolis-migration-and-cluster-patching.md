---
date: 2026-12-08
categories:
- Maintenance
---

# Acropolis Migration and Cluster Patching

On Tuesday, December 15th from 9:00AM CT to 5:00PM CT, the Acropolis cluster will complete its migration to new hardware and receive important security updates, including reboots of the login nodes and the scheduler. Logins will be unavailable during this window, and at the end of it the new system will take over the name acropolis.uchicago.edu.

<!-- more -->

This applies to every user, whichever login node you normally use (Acropolis, Athens, or Cronus). Any open session will be disconnected when the login nodes restart. Running jobs are not expected to be affected.

However, please save your work, and avoid starting long interactive sessions or jobs that cannot be restarted shortly before the window begins.

When the work is complete, Acropolis users can connect to acropolis.uchicago.edu as usual. You may see an SSH host-key warning the first time you connect afterward, which is expected.

To prepare, please log in to sscs-acropolis2.ssd.uchicago.edu now and try your workflow on the new system. The new cluster uses Slurm in place of PBS, so existing PBS submit scripts must be converted. Example Slurm batch scripts and connection details are located here on our user documentation site, docs.ssd.uchicago.edu. Two-factor authentication is mandatory. Your data are not affected or moved by this change.

The new cluster runs on Hewlett Packard Enterprise direct-liquid-cooled hardware, with 20 CPU nodes (512 GB of memory each), two L40S GPU nodes, and one H100 GPU node for faculty-led projects. Faculty research storage begins with a 4 TB quota.

If you have any questions or need assistance planning around the maintenance window, please contact us at ssc-server-support@lists.uchicago.edu.

Thank you,

Social Sciences Computing Services Team
