# Alambic replication behind because of an incorrect replica count

If ghe-repl-status reports that alambic replication is behind the primary, an environment variable that counts your replicas may be wrong.

## Symptoms

On a replica, `ghe-repl-status` reports alambic replication as `CRITICAL` and behind the primary, while other replication is in sync. Alambic stores files such as Git LFS objects, avatar images, and file attachments. For more information, see [Monitoring a high-availability configuration](/en/enterprise-server@3.23/admin/monitoring-and-managing-your-instance/configuring-high-availability/monitoring-a-high-availability-configuration).

For example:

```bash
OK: mysql replication is in sync
OK: mssql replication is in sync
OK: redis replication is in sync
OK: elasticsearch cluster is in sync (0 shards initializing, 0 shards unassigned)
OK: git replication is in sync
OK: pages replication is in sync
CRITICAL: alambic replication is behind the primary by 247 objects
OK: git-hooks replication is in sync
OK: consul replication is in sync
```

## Causes

On the primary, the value of the `ENTERPRISE_DGIT_NON_VOTING_COPIES` environment variable must match the number of replicas that have replication running. If the value doesn't match, `ghe-repl-status` reports alambic replication as behind.

This cause only applies when the Replication Controller isn't managing replication. That means version 3.20 and earlier, or version 3.21 and later with the Replication Controller disabled. The Replication Controller removes this environment variable, so if it's enabled, a missing value is expected.

## Confirming the problem

1. Connect to the primary's administrative shell using Secure Shell (SSH). For more information, see [Accessing the administrative shell (SSH)](/en/enterprise-server@3.23/admin/administering-your-instance/administering-your-instance-from-the-command-line/accessing-the-administrative-shell-ssh).

2. If you're running version 3.21 or later, check whether the Replication Controller is enabled.

   ```shell
   ghe-config app.replication-controller.enabled
   ```

   If the command returns `true` or no value, the Replication Controller is enabled, and this article doesn't apply. See [Contacting GitHub Support](#contacting-github-support).

3. Print the value of `ENTERPRISE_DGIT_NON_VOTING_COPIES` from the running application environment. The command prints only the number.

   ```shell
   echo "env | grep ENTERPRISE_DGIT_NON_VOTING_COPIES" | github-env | cut -d "=" -f 2
   ```

4. Count the replicas that have replication running. Don't count repository cache replicas. The problem is confirmed if this count doesn't match the value from the previous step.

## Resolving the problem

1. Enable maintenance mode. For more information, see [Enabling and scheduling maintenance mode](/en/enterprise-server@3.23/admin/administering-your-instance/configuring-maintenance-mode/enabling-and-scheduling-maintenance-mode).

   > [!WARNING]
   > Don't skip this step. Running `ghe-config-apply` restarts services, which interrupts users.

2. On the primary, apply the configuration with the `-f` option. This reloads the application environment and sets the variable to the correct value. From version 3.16, `ghe-config-apply` only applies changed settings, and this procedure doesn't change any, so `-f` forces a full run. For more information, see [Command-line utilities](/en/enterprise-server@3.23/admin/administering-your-instance/administering-your-instance-from-the-command-line/command-line-utilities#ghe-config-apply).

   ```shell
   ghe-config-apply -f
   ```

3. On the primary, print the value again, as in [Confirming the problem](#confirming-the-problem). Confirm that it now matches the replica count from that section.

4. On each replica, check replication status. Confirm that alambic replication is in sync.

   ```shell
   ghe-repl-status
   ```

5. Disable maintenance mode.

## Contacting GitHub Support

Contact GitHub Support if any of the following apply:

* The Replication Controller is enabled and alambic replication is behind.
* The variable is still wrong after you run `ghe-config-apply`.
* Alambic replication is still behind after the variable is correct.

For more information, see [Creating a support ticket](/en/enterprise-server@3.23/support/contacting-github-support/creating-a-support-ticket).

When you open a ticket, include the output of `ghe-repl-status` from each replica. Attaching a support bundle also helps GitHub Support diagnose the problem faster. For more information, see [Providing data to GitHub Support](/en/enterprise-server@3.23/support/contacting-github-support/providing-data-to-github-support).

## Further reading

* [About high availability configuration](/en/enterprise-server@3.23/admin/monitoring-and-managing-your-instance/configuring-high-availability/about-high-availability-configuration)