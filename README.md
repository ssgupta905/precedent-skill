# Precedent agent skill

An open-source agent skill for **Precedent**, an Atlassian Forge app for Jira and Confluence that records the premises behind a team's decisions and watches whether they still hold.

[`SKILL.md`](SKILL.md) tells a coding agent when to call Precedent's MCP tools (`check-precedent` and `record-decision`) and how to act on each verdict: follow a current decision, flag one at risk, and stop and ask a human when one no longer holds.

## Use it

1. [Install Precedent](https://developer.atlassian.com/console/install/98f50e0a-96c8-4680-90f4-4d602561659f?signature=AYABeJqVFHAdrFRANpSXT%2Fhd1MIAAAADAAdhd3Mta21zAEthcm46YXdzOmttczp1cy13ZXN0LTI6NzA5NTg3ODM1MjQzOmtleS83MDVlZDY3MC1mNTdjLTQxYjUtOWY5Yi1lM2YyZGNjMTQ2ZTcAuAECAQB4CxqLTo9l4lqXuFjNim1xJM%2Bp%2F3TVP9xHS2BrU5DRRucBj7UhzwM4ZUS5bYhaCb0AcwAAAH4wfAYJKoZIhvcNAQcGoG8wbQIBADBoBgkqhkiG9w0BBwEwHgYJYIZIAWUDBAEuMBEEDNJGk8czTmM9Mb6dlQIBEIA7DIwOsg8fTNt1%2BKVEs32gdK0jt1GlktGYM%2BslO9jvoDtzaxhLmjDDcDd4XQSj8ptymOzQJgrI3%2BB8yzwAB2F3cy1rbXMAS2Fybjphd3M6a21zOmV1LXdlc3QtMTo3MDk1ODc4MzUyNDM6a2V5LzQ2MzBjZTZiLTAwYzMtNGRlMi04NzdiLTYyN2UyMDYwZTVjYwC4AQICAHi9bVMAkme4qVQX1fQHo6ePw3H40A7cGfz7yrmSfBWMXgHMZJk9oL%2B9BrYfaIziFHcmAAAAfjB8BgkqhkiG9w0BBwagbzBtAgEAMGgGCSqGSIb3DQEHATAeBglghkgBZQMEAS4wEQQMWWUNkgIENyQwoyYXAgEQgDuIVS9l4iq3xTcc85ITPWQV5KAhiRWfgI198UeTAQ8fC3%2FelAEHeMj7V5lxDwLbDL6JxjKM1klHEf3FXwAHYXdzLWttcwBLYXJuOmF3czprbXM6dXMtZWFzdC0xOjcwOTU4NzgzNTI0MzprZXkvNmMxMjBiYTAtNGNkNS00OTg1LWI4MmUtNDBhMDQ5NTJjYzU3ALgBAgIAeDYASx0XCjkny4iLV6vz%2BKtEGSGT6kdt0QRpkn6D%2FlVEAdzqOJct2L5UWY0mlNHdIMkAAAB%2BMHwGCSqGSIb3DQEHBqBvMG0CAQAwaAYJKoZIhvcNAQcBMB4GCWCGSAFlAwQBLjARBAwfnsyiOvbiM5p%2BcwkCARCAO56WCsbBlRKvLWzxX4ZqgNJ4zctblYH2VOKQDBemzkIEDXUR%2FFNtbiR8pjJPFl%2FcUe4sBN4e0alJPtuZAgAAAAAMAAAQAAAAAAAAAAAAAAAAAL6i0f4RhUDZmknNouZ8GBP%2F%2F%2F%2F%2FAAAAAQAAAAAAAAAAAAAAAQAAADIYngSzsTcARTnRT7lggv9aAQhzPmWRRht1oT81OkCwwIL9RDE3%2FQ2U4sNyMrmfZhJFPDibTQiDsppEOGHgD2ssiPQ%3D&product=jira&product=confluence) on your Atlassian site, into Jira and then Confluence.
2. Ask a site admin to turn on its tools: Atlassian Administration → Apps → Connected apps → Precedent.
3. Add the remote MCP server to your MCP client: `https://mcp.atlassian.com/forge/98f50e0a-96c8-4680-90f4-4d602561659f`
4. Add `SKILL.md` to your agent's skills.

## Files

- [`SKILL.md`](SKILL.md): the skill
- [`PRIVACY.md`](PRIVACY.md): Precedent's privacy policy
- [`LICENSE`](LICENSE): Apache License 2.0

Questions or problems: [open an issue](https://github.com/ssgupta905/precedent-skill/issues).

Built for Codegeist 2026.
