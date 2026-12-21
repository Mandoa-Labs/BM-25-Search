# Slow performance from processes waiting on I/O

When processes on your GitHub Enterprise Server instance are stuck waiting for input and output (I/O) from storage or the network, users experience poor performance.

## Symptoms

Users experience poor performance, and processes on your GitHub Enterprise Server instance are regularly in the `D` state.

## Causes

The `D` state is uninterruptible sleep, usually while a process waits for disk or network I/O. If processes are regularly in this state, the most common cause is storage that is slow or at capacity. A slow network between the instance and its storage, such as a storage area network (SAN) or network-attached cloud volumes, can also cause it.

## Confirming the problem

1. SSH into the administrative shell. For more information, see [Accessing the administrative shell (SSH)](/en/enterprise-server@3.23/admin/administering-your-instance/administering-your-instance-from-the-command-line/accessing-the-administrative-shell-ssh).

2. List the processes in the `D` state.

   ```shell
   pgrep -a -r D
   ```

   Each line is a process in the `D` state, with its process ID and command line. If the command prints nothing, no processes are waiting.

   ```text
   5700 git: pack-objects  octo-org/octo-repo  [192.0.2.20 over babeld-ssh]  clone: get_object_list
   ```

3. Run the command a few more times over several minutes. A process that appears once and then clears is normal. Processes that appear regularly point to slow I/O.

4. Check whether the disks are saturated, using the disk graphs in the monitor dashboards and your storage provider's metrics. For the steps, see [Disk not saturated](/en/enterprise-server@3.23/admin/upgrading-your-instance/preparing-to-upgrade/check-system-capacity-before-upgrading#disk-not-saturated). If the disks are not saturated, the delay is more likely in the network between the instance and its storage.

## Resolving the problem

With the team that manages your hypervisor, storage, network, or cloud provider, find where the slow I/O comes from, then fix it there.

* If the storage is slow or saturated, improve its throughput. We recommend a high-performance SSD with high input/output operations per second (IOPS) and low latency. For more information, see the hardware considerations for your platform in [Setting up a GitHub Enterprise Server instance](/en/enterprise-server@3.23/admin/installing-your-enterprise-server/setting-up-a-github-enterprise-server-instance).
* If the network to the storage is slow, fix the network path between the instance and its storage.

Until you can, reduce the workloads generating the most I/O. The command lines from `pgrep` show which workloads these are. For Git operations, such as `git: pack-objects` for clones and fetches, see [Analyzing Git traffic on your GitHub Enterprise Server instance](/en/enterprise-server@3.23/admin/monitoring-and-managing-your-instance/monitoring-your-instance/analyze-git-traffic).

## Contacting GitHub Support

If these steps do not resolve the problem, or you are unsure about any of them, contact GitHub Support rather than continuing. For more information, see [Creating a support ticket](/en/enterprise-server@3.23/support/contacting-github-support/creating-a-support-ticket).

If you have already opened a ticket, attaching a support bundle helps GitHub Support diagnose the problem faster. For more information, see [Providing data to GitHub Support](/en/enterprise-server@3.23/support/contacting-github-support/providing-data-to-github-support).

## Further reading

* [Troubleshooting resource allocation problems](/en/enterprise-server@3.23/admin/monitoring-and-managing-your-instance/monitoring-your-instance/troubleshooting-resource-allocation-problems)