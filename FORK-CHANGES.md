# FolioArc's Zulip fork: the change list

Branch `folioarc` of `Folioarc-AI/zulip` is upstream Zulip at a release tag, plus the files listed below and nothing else.

**Rule (Sean, 2026-11-29):** "make sure to use our own modules and components so touching their code is minimal, the
goal is to make the code maintainable with future updates". FolioArc's customisations live in our own module
`folioarc-zulip` (a separate private repository), never here. It reaches Zulip only through:

- Zulip's settings (`/etc/zulip/zulip.conf`, `/etc/zulip/settings.py`, organization settings);
- nginx include files Zulip provides for this purpose (`/etc/nginx/zulip-include/app.d/*.conf`), which serve our own
  stylesheet, script and images;
- Zulip's public REST API and bot accounts (status dashboard, alerts, daily summary).

The fork exists so the server installs from a branch we control (`git_repo_url`) and can carry a source change later
if one becomes unavoidable. Any such change must be approved first, kept in new files of our own, and wired in with
the fewest possible upstream lines. Every touched upstream file is listed below with its reason.

Base tag: **13.3**

## Files on top of the base tag

| File | Upstream file? | Why |
|---|---|---|
| `FORK-CHANGES.md` | no (ours) | This list. |
| `tools/folioarc-fork-scope` | no (ours) | Fails if the branch touches any file not in this table. |
| `.github/workflows/folioarc-fork-scope.yml` | no (ours) | Runs that check on every push to `folioarc`. |

Upstream lines edited: **0**.

## Point the server at this fork (once, after installing the release tarball)

A fresh install's `/etc/zulip/zulip.conf` has no `[deployment]` section. Append it rather than inserting under one:

```bash
printf '\n[deployment]\ngit_repo_url = https://github.com/Folioarc-AI/zulip.git\n' >> /etc/zulip/zulip.conf
/home/zulip/deployments/current/scripts/upgrade-zulip-from-git folioarc
```

## Upgrade to a new Zulip tag

```bash
git fetch --tags upstream
git checkout folioarc
git rebase --onto <NEW_TAG> <OLD_TAG>    # only our own files move, so there is nothing to resolve
sed -i 's/^Base tag: \*\*.*\*\*$/Base tag: **<NEW_TAG>**/' FORK-CHANGES.md && git commit -am "fork: base <NEW_TAG>"
./tools/folioarc-fork-scope              # the branch still touches only the files above
# push the branch, then on the server:
/home/zulip/deployments/current/scripts/upgrade-zulip-from-git folioarc
```

Then run the `folioarc-zulip` check against the new release (it confirms that every Zulip CSS variable our theme
overrides still exists).
