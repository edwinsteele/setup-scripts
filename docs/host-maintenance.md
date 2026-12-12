# Scheduled host maintenance

Deferred on 12 December 2026. Revisit scheduled updates, reboots, and configuration drift checks for Gemini, Gateway, and Viking together. The schedule and runner are open decisions.

## Updates and reboots

- Gemini and Gateway run OpenBSD. The common role already checks for base-system patches daily with `syspatch -c` and reports available patches by email. A host-local cron job managed by Ansible could apply them in a maintenance window. Package updates and release upgrades are separate decisions.
- Viking runs Rocky Linux and needs its own package update and reboot policy. Include its tuner and other hosted services in post-reboot checks.
- Sunday at 1 am or 10 am Sydney time came up as possible windows. Consider a conditional reboot after successful updates, staggering hosts, and checking that services recover. For Gateway, verify DNS and connectivity from another machine. Keep a way to apply urgent fixes between windows.

## Configuration drift

- Consider a weekly Ansible check-mode run that reports proposed changes and failures. Before relying on it, review which tasks support check mode, which are skipped, and whether any tasks explicitly run despite it. Decide later whether a scheduled apply run would be useful.
- Oikonomos could schedule a managed playbook and report the result, though its current focus is development automation. A scheduled Ansible runner is another option. Host-local cron is enough for independent patch jobs. Revisit runner choice when there is a concrete need for central reporting or coordination.
