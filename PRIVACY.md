# Precedent privacy policy

_Last updated: 20 December 2026_

Precedent is an Atlassian Forge app for Jira and Confluence, built by an independent developer for Codegeist 2026. This page explains what it stores, where, and for how long.

## What Precedent stores

- The decisions, premises, evidence, signals, waivers and outcomes that people record in Precedent, or that its demo workspace creates.
- Atlassian account IDs, so a record can show who decided, who stewards a decision, who owns a premise, and who created a waiver or recorded an outcome. Precedent does not store names, email addresses or other profile details: Jira and Confluence display those from your site.
- The keys and links of the Jira work items and Confluence pages that a decision refers to.

## Where it is stored

Everything Precedent stores is kept in Atlassian-hosted Forge storage (Forge SQL) for your site's installation. Precedent makes no outbound connections to services outside Atlassian. It has two web triggers: one accepts metric values that your own monitoring chooses to send, and one answers decision-health queries only from callers that present the secret created for your installation.

## Who can see it

People who can use Precedent on your site can see the decisions recorded there. Rovo and MCP tools act as the person using them.

## How long it is kept

Records stay until someone deletes them in Precedent or the app is uninstalled. Demo data can be removed at any time with **Reset** on the Get started tab. After Precedent is uninstalled, its stored data is handled under Atlassian's data retention rules for Forge apps.

## Questions and removal requests

To ask about the data Precedent holds, or to have account IDs removed from its records, open an issue at https://github.com/ssgupta905/precedent-skill/issues. Please don't post personal details in a public issue. A site admin can also delete records in Precedent directly, or uninstall the app.

## Changes

Changes to this policy are published in this repository, and the date above is updated.
