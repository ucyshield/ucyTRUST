# Repository settings still requiring GitHub UI/API support

The connected GitHub interface can manage repository files, branches and pull requests but does not expose repository ruleset/settings mutation. Apply and verify these settings in GitHub:

- protect `main`: block deletion and force-push, require pull requests, required status checks and conversation resolution.
- protect release tags matching `*/v*`.
- enable dependency graph, Dependabot alerts/security updates, secret scanning and push protection where available.
- enable private vulnerability reporting/security advisories for the public repository.
- enable automatic deletion of merged head branches.
- prefer squash merge for ordinary PRs.
- select and add the public source license before broad third-party contribution/distribution.

The public/private publication boundary must remain component-scoped; never mirror the private repository wholesale.
