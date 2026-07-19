# Awesome Forges [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of the git forge ecosystem — forges, CI/CD, clients, migration, federation, and AI/agent tooling.

A *forge* is a platform for hosting and collaborating on version-controlled software: repositories, issues, pull/merge requests, code review, CI/CD, and releases. This list covers the forges themselves and the ecosystem of tools built around them.

Entries marked ⚠️ unmaintained are kept for historical significance; see [CONTRIBUTING.md](CONTRIBUTING.md) to add, fix, or flag entries.

## Contents

- [Forges](#forges)
  - [Self-Hosted](#self-hosted)
  - [Hosted Services](#hosted-services)
  - [Decentralized & Peer-to-Peer](#decentralized--peer-to-peer)
  - [Lightweight Git Web UIs](#lightweight-git-web-uis)
- [CI/CD](#cicd)
  - [CI Systems](#ci-systems)
  - [Actions-Compatible Runners](#actions-compatible-runners)
- [Deployment & Operations](#deployment--operations)
  - [Managed Hosting](#managed-hosting)
- [Pages & Static Hosting](#pages--static-hosting)
- [Clients](#clients)
  - [CLI Clients](#cli-clients)
  - [Desktop, Mobile & Editor Integrations](#desktop-mobile--editor-integrations)
- [Migration, Mirroring & Backup](#migration-mirroring--backup)
- [Bots & Automation](#bots--automation)
- [SDKs & API Libraries](#sdks--api-libraries)
- [Federation & Interoperability](#federation--interoperability)
- [AI & Agent Tooling](#ai--agent-tooling)
- [Specs & Conventions](#specs--conventions)
- [Related Lists](#related-lists)

## Forges

### Self-Hosted

- [Forgejo](https://forgejo.org) — Lightweight software forge governed by Codeberg e.V., a community-driven hard fork of Gitea, written in Go.
- [Forgente](https://github.com/forgente/forgente) — Community-driven Git service, a soft fork of Gitea tracking upstream, written in Go.
- [Fossil](https://fossil-scm.org/) — Distributed version control system with built-in bug tracking, wiki, forum, and web UI in a single C binary.
- [Gerrit](https://www.gerritcodereview.com/) — Git-based code review and repository management platform used by Android and Chromium, written in Java.
- [GitBucket](https://github.com/gitbucket/gitbucket) — Git platform with GitHub-like UI, self-hosted on the JVM, written in Scala.
- [Gitblit](https://www.gitblit.com/) — Pure Java Git repository server supporting HTTP, SSH, and Git transports with built-in authentication and authorization.
- [Gitea](https://about.gitea.com/) — Self-hosted DevOps platform with Git hosting, CI/CD, package registry, and code review, written in Go.
- [GitLab](https://about.gitlab.com/install/) — Full DevOps platform with built-in CI/CD, available as self-hosted Community and Enterprise editions, written in Ruby and Go.
- [Gogs](https://gogs.io) — Painless self-hosted Git service focused on minimal resource usage, written in Go.
- [Heptapod](https://heptapod.net/) — Friendly fork of GitLab Community Edition adding Mercurial support.
- [Kallithea](https://kallithea-scm.org/) — Git and Mercurial repository management with code review, written in Python.
- [OneDev](https://github.com/theonedev/onedev) — Git server with integrated CI/CD, Kanban boards, and package management, written in Java.
- [Pagure](https://pagure.io/pagure) — Git-centered forge built by the Fedora project with decentralized issue and PR metadata, written in Python.
- [Phorge](https://phorge.it/) — Community-maintained fork of Phabricator: code review, audit, and project tracking suite, written in PHP.
- [RhodeCode](https://rhodecode.com/) — Source code management platform supporting Git, Mercurial, and Subversion with unified authentication, AGPLv3-licensed.
- [Soft Serve](https://github.com/charmbracelet/soft-serve) — Self-hostable Git server with a TUI accessible over SSH, written in Go.
- [Tuleap](https://www.tuleap.org/) — Application lifecycle management suite with Git hosting, trackers, and test management, written in PHP.

### Hosted Services

- [Bitbucket](https://bitbucket.org/) — Git repository hosting and CI/CD by Atlassian with tight Jira integration.
- [Codeberg](https://codeberg.org/) — Non-profit, community-funded Forgejo instance in Berlin dedicated to free and open source software.
- [Gitee](https://gitee.com/) — Large code hosting platform based in China.
- [GitHub](https://github.com/) — Largest hosted Git platform, with Actions CI/CD, packages, and a marketplace ecosystem.
- [GitLab.com](https://gitlab.com/) — Hosted edition of GitLab with the full DevOps pipeline and a free tier.
- [Launchpad](https://launchpad.net/) — Canonical's collaboration platform hosting Bazaar and Git repositories, bug tracking, and Ubuntu package building.
- [SourceForge](https://sourceforge.net/) — Long-running project hosting service with repositories, file mirrors, and download statistics.
- [Sourcehut](https://sourcehut.org/) — Minimalist forge with email-based patch workflows, mailing lists, and CI, usable without JavaScript.

### Decentralized & Peer-to-Peer

- [Radicle](https://radicle.dev/) — Peer-to-peer code collaboration stack built on Git, using cryptographic identities and a gossip protocol instead of a central server.

### Lightweight Git Web UIs

- [cgit](https://git.zx2c4.com/cgit/about/) — Fast web frontend for Git repositories with caching, written in C.
- [gitweb](https://git-scm.com/book/en/v2/Git-on-the-Server-GitWeb) — Git's bundled CGI web interface for browsing repositories, written in Perl.
- [Klaus](https://github.com/jonashaag/klaus) — Simple, zero-configuration Git repository viewer, written in Python.
- [legit](https://github.com/icyphox/legit) — Minimal git web frontend with clone-over-HTTP support, written in Go.
- [rgit](https://github.com/w4/rgit) — Fast cgit-like git repository browser, written in Rust.

## CI/CD

### CI Systems

- [Agola](https://agola.io/) — Self-hosted CI/CD server supporting Gitea, GitHub, and GitLab with distributed deployment options.
- [Buildbot](https://buildbot.net/) — Python-based CI framework; the buildbot-gitea plugin adds Gitea webhooks and commit status reporting.
- [Concourse](https://concourse-ci.org/) — Container-based automation system with declarative resource/job pipelines usable against any git forge.
- [Drone](https://www.drone.io/) — Container-native CI platform (now part of Harness Open Source) with native Gitea, GitHub, GitLab, and Bitbucket integration.
- [Jenkins](https://www.jenkins.io/) — Extensible automation server with plugins for Gitea, Forgejo, GitLab, and GitHub integration.
- [Laminar](https://laminar.ohwg.net/) — Lightweight CI system favoring shell scripts and existing Unix tools over complex configuration.
- [Tekton](https://tekton.dev/) — Kubernetes-native CI/CD framework with webhook triggers usable from any forge.
- [Woodpecker CI](https://woodpecker-ci.org/) — Community fork of Drone with first-class support for Gitea and Forgejo.

### Actions-Compatible Runners

- [act](https://github.com/nektos/act) — Runs GitHub Actions workflows locally in Docker for testing without pushing.
- [act_runner](https://gitea.com/gitea/act_runner) — Official runner for Gitea Actions, based on nektos/act, executing GitHub-Actions-compatible workflows.
- [Actions Runner Controller](https://github.com/actions/actions-runner-controller) — Kubernetes operator for autoscaling self-hosted GitHub Actions runners.
- [Forgejo Runner](https://code.forgejo.org/forgejo/runner) — Runner for Forgejo Actions, executing GitHub-Actions-compatible workflows.
- [GitHub Actions Runner](https://github.com/actions/runner) — Official self-hosted runner application for GitHub Actions.
- [GitLab Runner](https://docs.gitlab.com/runner/) — Official GitLab CI job executor with shell, Docker, and autoscaling Kubernetes executors.
- [RunsOn](https://runs-on.com/) — Self-hosted GitHub Actions runner management on AWS with ephemeral EC2 instances.

## Deployment & Operations

- [ansible_role_forgejo](https://github.com/roles-ansible/ansible_role_forgejo) — Ansible role for installing and managing Forgejo instances on Linux.
- [ansible_role_gitea](https://github.com/roles-ansible/ansible_role_gitea) — Ansible role to deploy and configure Gitea with version management.
- [Forgejo Helm Chart](https://code.forgejo.org/forgejo-helm/forgejo-helm) — Official Helm chart for deploying Forgejo on Kubernetes.
- [Gitea Docker image](https://hub.docker.com/r/gitea/gitea) — Official Gitea container image with rootful and rootless variants.
- [Gitea Helm Chart](https://gitea.com/gitea/helm-gitea) — Official Helm chart for deploying Gitea on Kubernetes with high-availability options.
- [terraform-provider-github](https://registry.terraform.io/providers/integrations/github/latest) — Terraform provider for managing GitHub organizations, repositories, and teams as code.
- [terraform-provider-gitea](https://registry.terraform.io/providers/go-gitea/gitea/latest) — Terraform provider for managing Gitea repositories, teams, and settings as code.
- [terraform-provider-gitlab](https://registry.terraform.io/providers/gitlabhq/gitlab/latest) — Terraform provider for managing GitLab groups, projects, and users as code.
- [terraform-provider-forgejo](https://registry.terraform.io/providers/svalabs/forgejo/latest) — Terraform/OpenTofu provider for managing Forgejo resources.
- [Woodpecker Helm Chart](https://artifacthub.io/packages/helm/woodpecker-ci/woodpecker) — Helm chart for deploying Woodpecker CI server and agents on Kubernetes.

### Managed Hosting

- [Codey by VSHN](https://codey.ch/) — Managed Forgejo instances operated on cloud providers or Kubernetes.
- [Elestio Gitea](https://elest.io/open-source/gitea) — Managed Gitea on dedicated VMs with automated backups, SSL, and updates.
- [Gitea Cloud](https://about.gitea.com/products/cloud/) — Official managed Gitea hosting with single-tenant, region-based deployments.
- [Hosted Gitea](https://hostedgitea.com/) — Managed Gitea service handling provisioning, updates, backups, and OS upgrades.

## Pages & Static Hosting

- [Caddy Gitea Pages](https://github.com/rsp2k/caddy-gitea-pages) — Caddy module serving GitHub-Pages-style static sites from Gitea repositories.
- [Codeberg Pages](https://codeberg.org/Codeberg/pages-server) — Static site hosting from Forgejo/Gitea repositories with custom domain support, powering pages on Codeberg.
- [Forge Pages](https://github.com/MexHigh/Forge-Pages) — CI-driven static page server for Forgejo and Gitea with OAuth2-enforced repository permissions.
- [Forgejo Pages](https://github.com/Ronmi/forgejo-pages) — Static page service for Forgejo and Gitea with serve and webhook deployment modes.
- [Forgente Pages](https://github.com/forgente/pages) — Static-site hosting for Forgente repositories with on-demand TLS (prototype).
- [gitea-pages-static](https://github.com/remram44/gitea-pages-static) — Deploys static sites from Gitea branches to a filesystem hierarchy for any web server.
- [pages-server](https://github.com/Sqcows/pages-server) — Pages server for Forgejo and Gitea integrating with Traefik for custom domains and TLS.

## Clients

### CLI Clients

- [codeberg-cli](https://codeberg.org/Aviac/codeberg-cli) — CLI for Forgejo covering repositories, issues, pull requests, and organizations, written in Rust.
- [forgejo-cli](https://codeberg.org/forgejo-contrib/forgejo-cli) — CLI for Forgejo with support for issues, pull requests, releases, and Actions.
- [gcli](https://github.com/herrhotzenplotz/gcli) — Portable CLI for GitHub, GitLab, Gitea, Forgejo, and Bugzilla with a unified interface, written in C.
- [gh](https://github.com/cli/cli) — GitHub's official command-line tool for repositories, issues, pull requests, and Actions.
- [glab](https://gitlab.com/gitlab-org/cli) — GitLab's official CLI for projects, merge requests, and CI/CD pipelines.
- [hut](https://sr.ht/~xenrox/hut/) — CLI for sourcehut covering builds, pages, mailing lists, and git services.
- [tea](https://gitea.com/gitea/tea) — Official Gitea CLI for servers, issues, pull requests, and releases.

### Desktop, Mobile & Editor Integrations

- [Gitea plugin for JetBrains](https://plugins.jetbrains.com/plugin/22477-gitea) — JetBrains IDE plugin for Gitea repository cloning and task management.
- [GitHub Desktop](https://github.com/desktop/desktop) — Official GitHub desktop client for Windows and macOS.
- [GitKraken](https://www.gitkraken.com/git-client) — Cross-platform Git GUI with GitHub, GitLab, Bitbucket, and self-hosted forge integrations.
- [GitLab plugin for JetBrains](https://plugins.jetbrains.com/plugin/22857-gitlab) — Official JetBrains plugin for GitLab merge requests and Duo.
- [GitLab Workflow for VS Code](https://marketplace.visualstudio.com/items?itemName=GitLab.gitlab-workflow) — Official VS Code extension for GitLab merge requests, pipelines, and Duo.
- [GitLink](https://plugins.jetbrains.com/plugin/8183-gitlink) — JetBrains plugin to open or copy file links on GitHub, GitLab, Gitea, and other forges.
- [GitNex](https://codeberg.org/gitnex/GitNex) — Open-source Android client for Forgejo and Gitea with issues, pull requests, and wiki support.
- [octo.nvim](https://github.com/pwntester/octo.nvim) — Neovim plugin for managing GitHub issues and pull requests inside the editor.
- [vim-fugitive](https://github.com/tpope/vim-fugitive) — Vim Git plugin whose :GBrowse opens files on GitHub, GitLab, and other forges.

## Migration, Mirroring & Backup

- [forgejo-mirroring](https://github.com/ewilan-riviere/forgejo-mirroring) — Docker-ready tool for backing up GitHub and GitLab repositories via Forgejo mirroring.
- [gickup](https://github.com/cooperspencer/gickup) — Mirrors repositories between GitHub, GitLab, Gitea, Gogs, Bitbucket, sourcehut, and local/cloud storage, written in Go.
- [gitbackup](https://github.com/amitsaha/gitbackup) — Backs up repositories from GitHub, GitLab, Bitbucket, and Forgejo.
- [gitea-to-github](https://github.com/richardARPANET/gitea-to-github) — Migrates repositories and organizations from Gitea to GitHub.
- [github2forgejo](https://github.com/PatNei/GITHUB2FORGEJO) — Migration script for moving GitHub repositories to Forgejo via the Forgejo API.

## Bots & Automation

- [automerge-action](https://github.com/pascalgn/automerge-action) — GitHub Action that automatically merges pull requests meeting specified conditions.
- [goreleaser](https://github.com/goreleaser/goreleaser) — Release automation for Go and other languages, publishing to GitHub, GitLab, and Gitea.
- [release-drafter](https://github.com/release-drafter/release-drafter) — GitHub Action that drafts release notes as pull requests are merged.
- [Renovate](https://github.com/renovatebot/renovate) — Automated dependency updates across GitHub, GitLab, Gitea/Forgejo, Bitbucket, and Azure DevOps.
- [stale](https://github.com/actions/stale) — GitHub Action that marks and closes inactive issues and pull requests.

## SDKs & API Libraries

- [Gitea Go SDK](https://gitea.com/gitea/go-sdk) — Official Go client for the Gitea (and Forgejo-compatible) API.
- [gitbeaker](https://github.com/jdalrymple/gitbeaker) — Typed GitLab API client for Node.js, browsers, and Deno.
- [Octokit.js](https://github.com/octokit/octokit.js) — Official all-in-one GitHub SDK for JavaScript with REST and GraphQL support.
- [PyGithub](https://github.com/PyGithub/PyGithub) — Python library for the GitHub REST API.
- [python-gitlab](https://github.com/python-gitlab/python-gitlab) — Python wrapper for the GitLab API with sync/async clients and a CLI.
- [githubv4](https://github.com/shurcooL/githubv4) — Go client for the GitHub GraphQL API.

## Federation & Interoperability

- [F3 (Friendly Forge Format)](https://f3.forgefriends.org/) — Open file format and Go toolchain for mirroring issues, pull requests, and releases between forges; drivers exist for Forgejo, Gitea, and GitLab.
- [ForgeFed](https://forgefed.org/) — ActivityPub extension defining vocabulary for repositories, commits, patches, and issues so forges can federate.
- [Forgejo federation](https://codeberg.org/forgejo-contrib/federation) — Architecture and threat-model documentation for Forgejo's in-progress ActivityPub/ForgeFed federation.
- [git-appraise](https://github.com/google/git-appraise) — ⚠️ unmaintained. Distributed code review stored as git objects inside the repository, usable with any git host.
- [git-bug](https://github.com/git-bug/git-bug) — Distributed, offline-first issue tracker embedded in git objects, with bridges to GitHub and GitLab issues.
- [Vervis](https://codeberg.org/forgefed/vervis) — Reference implementation of the ForgeFed protocol, written in Haskell.

## AI & Agent Tooling

- [aider](https://github.com/Aider-AI/aider) — Terminal-based AI pair-programming tool that auto-commits changes with generated commit messages, usable with any git-hosted repository.
- [Claude Code GitHub Actions](https://github.com/anthropics/claude-code-action) — GitHub Action that runs Claude Code in CI to respond to mentions, review pull requests, and implement issue fixes.
- [CodeRabbit](https://docs.coderabbit.ai/) — AI code review service posting line-by-line PR/MR feedback on GitHub, GitLab, Azure DevOps, and Bitbucket.
- [Forgejo MCP Server](https://codeberg.org/goern/forgejo-mcp) — Community Model Context Protocol server exposing the Forgejo/Codeberg API as tools for MCP clients.
- [Gitea MCP Server](https://gitea.com/gitea/gitea-mcp) — Official Model Context Protocol server exposing Gitea repository, issue, PR, and wiki operations to AI assistants.
- [GitHub Copilot coding agent](https://docs.github.com/copilot/concepts/agents/coding-agent/about-coding-agent) — Cloud agent that works from an assigned GitHub issue or PR comment in an Actions sandbox, pushing commits to a draft pull request.
- [GitHub MCP Server](https://github.com/github/github-mcp-server) — GitHub's official Model Context Protocol server giving AI clients read/write access to repositories, issues, and pull requests.
- [GitLab MCP Server](https://docs.gitlab.com/user/model_context_protocol/mcp_server/) — GitLab's Model Context Protocol server letting MCP clients query and act on projects, issues, and merge requests.
- [OpenHands](https://github.com/OpenHands/OpenHands) — Open-source coding-agent framework whose GitHub Action resolver opens fix PRs from labeled issues or mentions.
- [PR-Agent](https://github.com/The-PR-Agent/pr-agent) — Open-source AI pull-request review tool with /review, /describe, and /improve commands on GitHub, GitLab, Bitbucket, and Gitea.
- [Sweep](https://github.com/sweepai/sweep) — ⚠️ unmaintained. GitHub bot that turned labeled issues into branches and pull requests.

## Specs & Conventions

- [AGENTS.md](https://agents.md/) — Open convention for a repository file giving coding agents build, test, and style instructions separate from the human-facing README.
- [Assisted-by commit trailer](https://docs.kernel.org/process/coding-assistants.html) — Git trailer convention for disclosing AI tool assistance on a commit, documented in the Linux kernel's coding-assistant policy.
- [llms.txt](https://llmstxt.org/) — Proposed convention for a root-level markdown file giving LLMs curated information about a site.

## Related Lists

- [awesome-gitea](https://gitea.com/gitea/awesome-gitea) — Curated list of Gitea-specific projects and resources.
- [awesome-selfhosted](https://github.com/awesome-selfhosted/awesome-selfhosted) — Curated list of self-hosted software, including forges.

## License

Released under [CC0 1.0](LICENSE) — public domain dedication. Maintained by the [Forgente](https://github.com/forgente) community.
