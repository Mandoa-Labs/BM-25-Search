# Git operations delayed by Git rate limiting

If Git rate limiting is enabled on your GitHub Enterprise Server instance, pushes and pulls can be delayed without telling your users why. Unless GitHub recommended it, disable it.

## Symptoms

Git pushes and pulls are slow or appear stuck. Note that users will **not** see a message saying a limit applies.

## Causes

Git rate limiting is enabled. It limits concurrent Git operations for each repository network and user ID. Users can't see these limits, and Git operations are rarely the main cause of high CPU or memory use, so the limits delay work without fixing the underlying problem.

## Confirming the problem

1. SSH into your GitHub Enterprise Server instance. If your instance comprises multiple nodes, for example if high availability or geo-replication are configured, SSH into the primary node. If you use a cluster, you can SSH into any node. Replace HOSTNAME with the hostname for your instance, or the hostname or IP address of a node. For more information, see [Accessing the administrative shell (SSH)](/en/enterprise-server@3.23/admin/administering-your-instance/administering-your-instance-from-the-command-line/accessing-the-administrative-shell-ssh).

   ```shell copy
   ssh -p 122 admin@HOSTNAME
   ```
2. Check whether Git rate limiting is enabled.

   ```shell
   ghe-config governor.quotas-enabled
   ```

   If the output is `true`, Git rate limiting is enabled.

## Resolving the problem

If GitHub Support recommended Git rate limiting for your instance, contact them before you disable it.

1. Enable maintenance mode. For more information, see [Enabling and scheduling maintenance mode](/en/enterprise-server@3.23/admin/administering-your-instance/configuring-maintenance-mode/enabling-and-scheduling-maintenance-mode).

   > [!WARNING]
   > Don't skip this step. A configuration run disrupts services, and maintenance mode lets your users know the instance is unavailable.

2. In the administrative shell, disable Git rate limiting.

   ```shell
   ghe-config governor.quotas-enabled false
   ```

3. To apply the configuration, run the following command.

   > [!NOTE]
   > During a configuration run, services on your GitHub Enterprise Server instance may restart, which can cause brief downtime for users.

   ```shell copy
   ghe-config-apply
   ```

4. Wait for the configuration run to complete.

5. Disable maintenance mode.

You can also deselect **Enable Git Rate Limiting** in the Management Console. For more information, see [Configuring rate limits](/en/enterprise-server@3.23/admin/configuring-settings/configuring-user-applications-for-your-enterprise/configuring-rate-limits#enabling-rate-limits-for-git).

## Contacting GitHub Support

If Git operations are still slow after you disable Git rate limiting, or you are unsure about any of these steps, contact GitHub Support. For more information, see [Creating a support ticket](/en/enterprise-server@3.23/support/contacting-github-support/creating-a-support-ticket).

If you have already opened a ticket, attaching a support bundle helps GitHub Support diagnose the problem faster. For more information, see [Providing data to GitHub Support](/en/enterprise-server@3.23/support/contacting-github-support/providing-data-to-github-support).