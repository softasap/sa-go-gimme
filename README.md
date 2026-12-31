sa-go-gimme
===========

[![CI](https://github.com/softasap/sa-go-gimme/workflows/CI/badge.svg)](https://github.com/softasap/sa-go-gimme/actions)

Installs travis go version manager (gimme). Suitable for development. For binary installation see sa-go role.

> **gimme maintenance status (checked 2026-12-29).** The upstream
> [travis-ci/gimme](https://github.com/travis-ci/gimme) project is in
> low-maintenance/dormant state — its last commit push was 2024-09-06 and it is
> NOT archived, but it receives no active development. The install mechanism
> (download Go tarballs from `dl.google.com/go`) still works and is verified
> against the current stable Go release, so **this role keeps gimme** and does
> not switch to a different Go install mechanism.
>
> **Known breakage — `gimme stable`/`gimme oldstable` are broken.** go.dev now
> returns a second `time` line from `VERSION?m=text` that gimme does not strip,
> so `gimme stable` produces an invalid two-line version and fails
> (`I don't have any idea what to do with '1.27.5\n time ...'`). **Use a pinned
> version instead** (e.g. `gimme 1.27.5`), which works. If gimme is ever
> archived/broken further upstream, switch to the official `go.dev` tarball
> approach (see `sa-go` for the binary install pattern) and drop gimme.

> **Requirements.** gimme downloads Go toolchains itself at runtime, so the
> target host needs a downloader (`curl`, `wget` or `fetch`). This role ensures
> `curl` is present on apt/dnf hosts; Alpine is covered by busybox `wget`.


Role Variables
--------------

- `gimme_path` — directory to install the `gimme` script into (default `/bin`).


Usage example:

```YAML


     - {
         role: "sa-go-gimme",
       }


```

```YAML

     - {

         role: "sa-go-gimme",
       }

```


Installing Go with gimme
------------------------

The role only places the `gimme` script. To install a Go toolchain after the
role has run:

```bash
# pin a specific release and export its env for the shell
# (`gimme stable` is currently broken — see the note above)
eval "$(gimme 1.27.5)"
go version
```

gimme resolves the version from go.dev; no Go version is pinned by this role.
Current stable at the time of writing is **go1.27.5** (go.dev).


Usage with ansible galaxy workflow
----------------------------------

If you installed the sa-go-gimme role using the command

`
   ansible-galaxy install softasap.sa_go_gimme
`

the role will be available in the folder library/softasap.sa_go_gimme
Please adjust the path accordingly.

```YAML

     - {
         role: "softasap.sa_go_gimme"
       }

```




Copyright and license
---------------------


Code licensed under the [BSD 3 clause] (https://opensource.org/licenses/BSD-3-Clause) or the [MIT License] (http://opensource.org/licenses/MIT).

Subscribe for roles updates at [FB] (https://www.facebook.com/SoftAsap/)

Join gitter discussion channel at [Gitter](https://gitter.im/softasap)
