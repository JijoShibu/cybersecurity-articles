# The PHP patch is installed. Can you close the alert?

**A patch ticket says complete. The package inventory shows the fixed build. What evidence would let you close the alert?**

Five-minute SOC exercise for junior analysts and system administrators. Read the records, make a decision, and check your reasoning. No downloads or lab setup are needed.

## The evidence

All records are fictional, use UTC, and refer to the same web server, `web-lab-01`.

| Time (UTC) | Source | Record |
| --- | --- | --- |
| 07:40 | PHP-FPM service log | Worker PID 1842 started. |
| 09:00 | Package inventory | The approved fixed PHP package was installed successfully. |
| 09:10 | Application health check | The site responded with HTTP 200. |

The remediation ticket is marked complete. Your team asks whether the vulnerability alert can be closed.

**Would you close the ticket? Name the one piece of evidence that decides it for you.**

[Share a one-sentence answer (optional)](https://github.com/JijoShibu/cybersecurity-articles/issues/1).

<details>
<summary>Show the reasoning</summary>

**Decision: keep the alert open pending runtime verification.**

- The 09:00 inventory record confirms that the fixed package was installed.
- The 09:10 health check confirms that the application responded; it provides no runtime build information.
- The last recorded PHP worker start was before the package update. The records do not establish whether a new worker replaced it or which build is serving requests now.

Ask the system administrator for timestamped evidence that the PHP processes actually serving this application are running the approved fixed build. Verify the web-serving runtime after the required restart or redeployment, including any additional workers or replicas. The PHP version reported by a command-line shell may belong to a different installation.

Record the runtime verification and successful health check in the ticket. If there were signs of exploitation before patching, continue the incident investigation according to your team's process.

</details>

## Related reading

This original GitHub exercise builds on [PHP2Shell Explained in Plain English](php2shell.md#why-it-matters-for-sysadmins-and-defenders), by Jijo Shibu, [first published on Medium](https://medium.com/@jijoshibuwork/php2shell-explained-in-plain-english-two-critical-php-bugs-bbd415c9b545).

[Back to the article collection](../README.md)
