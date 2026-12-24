# Contribution Guidelines

- Contributions can be made as Pull Requests
- Use the following format: [Name](link) - Description.
- New items must be added to the proper category but feel free to submit any improvement to the list in the PRs
- Link to official links - when available, use GitHub :octocat: (or GitLab :fox_face:, etc).


## What we look for

This is a curated list for network professionals. Every entry must justify its place. Before opening a PR, check your submission against these points.

### Relevance
- The resource is about designing, implementing, or operating computer networks, and it belongs in the category you placed it in.
- Marketing pages and blog posts are generally out of scope; the entry should point to a tool, platform, documentation, or structured resource.

### Scope
- This list is for people who design, implement, and operate networks under their own administration, at any scale: a homelab, a campus, a service provider network. Scale does not matter; the operator role does. Tools that act on a network you administer are in scope even if they are simple.
- Tools that manage or monitor only the single end-user device they run on (desktop utilities, personal connection monitors) are out of scope.
- Consumer "what is my IP/ISP" services are out of scope unless they expose the lookup over a non-HTTP transport (telnet, SSH, DNS) or in a machine-readable format (JSON, YAML, plain text) suitable for automation.
- External-vantage checkers (DNS propagation, certificate validity, mail authentication, port reachability) of the reader's own infrastructure are in scope; consumer self-checking utilities (VPN leak tests and the like) are not.
- Security-adjacent tools are welcome when they help operate your own network (audit, hardening, monitoring). Tools whose primary value is scanning or manipulating devices or networks you do not administer are out of scope.

### Standing out
- If the category already has similar entries, your submission must be clearly better or clearly different, not merely equivalent.
- Commodity utilities (subnet calculators, basic IP/DNS checkers, config generators) are only accepted when they offer a significant capability that a typical tool in the category cannot do, such as a design workflow, automation/API integration, or depth of documentation. "Free, no signup, browser-based" is not differentiation, and neither is one extra data point.

### Notability
- The resource must be established and maintained: a live project with recent activity for open-source tools, a credible track record for commercial ones. Brand-new or alpha-stage projects are welcome to resubmit once they mature.
- Self-submissions are allowed and even encouraged, but must disclose affiliation in the PR description.

### Quality
- The description is accurate, objective, and says what the resource does, not how wonderful it is.
- The link goes to the official page of the resource; use the source repository (GitHub, GitLab, etc.) when one exists.
- MCP servers and AI integrations are welcome when they are an interface to a genuine, established product (an NMS, an automation platform, a configuration tool). An MCP wrapper with no product behind it, or one whose main function is querying arbitrary websites or third-party systems, does not qualify on its own.
- One entry per PR, in the `[Name](link) - Description.` format, placed in the correct section.

### Safety
- Links must go directly to the resource. No URL shorteners, redirect chains, tracking parameters, or affiliate links.
- Sites must be served over HTTPS.
- Browser-based tools must do their work client-side or clearly state what is sent to a server. Tools that ask users to run scripts, installers, or browser extensions from unknown publishers will be declined.
- Entries must not require users to disable security features or ignore certificate warnings.
- Submissions linking to sites that mimic a known product, serve drive-by downloads, or request excessive permissions will be removed and the submitter blocked.
