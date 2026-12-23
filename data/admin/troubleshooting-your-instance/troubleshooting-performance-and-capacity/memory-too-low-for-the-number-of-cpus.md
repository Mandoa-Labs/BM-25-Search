# Memory too low for the number of CPUs

If your GitHub Enterprise Server instance has too little memory for its number of CPUs, services can run out of memory, causing performance problems or outages.

## Symptoms

* Services are stopped because the instance ran out of memory.
* Performance problems or outages because workers are saturated.
* If GitHub Actions is enabled, MSSQL fails to start or to process large transaction logs.

## Causes

GitHub Enterprise Server assigns workers to services based on total memory and CPUs. With too little memory for the number of CPUs, it provisions more workers than the memory can support.

When you increase CPU resources, GitHub recommends adding at least 6.5 GB of memory for each vCPU (up to 16 vCPUs) that you provision for the instance. When you use more than 16 vCPUs, you don't need to add 6.5 GB of memory for each vCPU, but you should monitor your instance to ensure it has enough memory.

## Confirming the problem

1. SSH into the administrative shell. For more information, see [Accessing the administrative shell (SSH)](/en/enterprise-server@3.23/admin/administering-your-instance/administering-your-instance-from-the-command-line/accessing-the-administrative-shell-ssh).

2. Check the number of CPUs and the amount of memory in the hardware line of the output.

   ```shell
   ghe-motd
   ```

   The memory figure is rounded down. For exact figures, check the virtual machine in your hypervisor or cloud provider.

3. If the instance has 16 CPUs or fewer and less than 6.5 GB of memory for each CPU, it's affected. With more than 16 CPUs, check memory usage instead. For more information, see [Troubleshooting resource allocation problems](/en/enterprise-server@3.23/admin/monitoring-and-managing-your-instance/monitoring-your-instance/troubleshooting-resource-allocation-problems#high-memory-usage).

## Resolving the problem

Add memory, or remove CPUs if the instance will still meet the [minimum recommended requirements](/en/enterprise-server@3.23/admin/installing-your-enterprise-server/setting-up-a-github-enterprise-server-instance/installing-github-enterprise-server-on-vmware#minimum-recommended-requirements).

> [!WARNING]
> You can't change CPU or memory while the instance is running. Powering it off makes it unavailable to your users, so schedule a maintenance window and enable maintenance mode first.

1. Follow the steps for your platform in [Increasing CPU or memory resources](/en/enterprise-server@3.23/admin/monitoring-and-managing-your-instance/updating-the-virtual-machine-and-physical-resources/increasing-cpu-or-memory-resources). The same steps apply if you're removing CPUs.
2. After the instance restarts, run `ghe-motd` again to confirm the new figures.

## Preventing recurrence

When you add CPUs, add 6.5 GB of memory for each one, up to 16 CPUs. Beyond 16, monitor memory usage instead. For more information, see [Recommended alert thresholds](/en/enterprise-server@3.23/admin/monitoring-and-managing-your-instance/monitoring-your-instance/recommended-alert-thresholds#monitoring-memory-usage).

## Contacting GitHub Support

If these steps do not resolve the problem, or you are unsure about any of them, contact GitHub Support rather than continuing. For more information, see [Creating a support ticket](/en/enterprise-server@3.23/support/contacting-github-support/creating-a-support-ticket).

If you have already opened a ticket, attaching a support bundle helps GitHub Support diagnose the problem faster. For more information, see [Providing data to GitHub Support](/en/enterprise-server@3.23/support/contacting-github-support/providing-data-to-github-support).

## Further reading

* [Troubleshooting resource allocation problems](/en/enterprise-server@3.23/admin/monitoring-and-managing-your-instance/monitoring-your-instance/troubleshooting-resource-allocation-problems)
* [Setting up a GitHub Enterprise Server instance](/en/enterprise-server@3.23/admin/installing-your-enterprise-server/setting-up-a-github-enterprise-server-instance)