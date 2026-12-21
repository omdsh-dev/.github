# OMDSH Repository Maintainer Access Policy

## Policy

Every active repository in `omdsh-dev` must have at least one explicitly registered primary maintainer. A registered maintainer receives Admin permission only on the corresponding repository. This policy does not grant organization Owner status or access to unrelated repositories.

The reviewed registry in `repository-maintainers.json` and the separate private registrations below define the assignments. Contribution ranking may be used to suggest a candidate for an unregistered repository, but it must never grant access automatically.

## Changes

- Add or replace maintainers by changing the registry through normal review.
- New repositories must be registered before the scheduled enforcement run can pass.
- Archived repositories remain registered for auditability but are not enforced.
- Removing a maintainer from the registry does not automatically revoke access. Revocation requires a separate, explicit security review.
- Admin invitations remain pending until the recipient accepts them.

## Transfers

When the previous owner transfers a repository into `omdsh-dev`, the onboarding workflow registers that owner as the primary maintainer of the repository and grants repository-level Admin. Ownership is proven by the repository node ID: the grant only goes to the account that owned that exact repository before the transfer. Contribution ranking is not used, and the member's organization role stays `member`.

Use the private registry for private repositories. The onboarding workflow takes visible inputs and writes public registrations.

## Private registrations

The access workflow reads the Actions secret `OMDSH_PRIVATE_MAINTAINERS`. Store a JSON object mapping each private repository’s GitHub `node_id` to a nonempty array of reviewed GitHub logins. Use one entry per repository. Keep the complete map in restricted storage and update the whole secret when assignments change. Supply the same environment variable for a local audit that includes private registrations.

The workflow resolves each ID against the organization's private repositories before changing access. A missing ID, changed visibility, invalid configuration or duplicate assignment across the two registries stops the run. Private assignment details are omitted from audit results. An archived repository remains registered and is skipped. When moving an existing entry from the public registry, coordinate both changes before enforcement.

## Automation

The `Repository maintainer access` workflow runs daily and can also be started manually.

- `audit` reports missing registrations and permission drift without changing access.
- `enforce` grants the registered repository-level Admin permission and verifies the result.
- Unregistered public repositories are reported with their top non-bot contributor as a candidate. No permission is granted.

The `Repository onboarding` workflow is dispatched by the organization transfer webhook when a repository is transferred into `omdsh-dev`:

- verifies the repository `node_id` carried by the webhook payload;
- grants repository-level Admin to the transferrer and registers the repository in `repository-maintainers.json`;
- can also invite members (`users` input) and perform explicit `repo` and `user` grants for private or otherwise undetected transfers.

The workflow stores no watchlist or repository snapshot.

See `REPOSITORY_ONBOARDING.md` for details.

Both workflows require the repository secret `OMDSH_ADMIN_TOKEN`, scoped to administer repository collaborators in `omdsh-dev`, read all organization repositories, and invite members.
