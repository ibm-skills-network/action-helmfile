# action-helmfile

Configure [helm][], [helmfile][], [sops][] and the following helm plugins.

- [helm-diff][]
- [helm-secrets][]

[helm-s3][], [helm-git][] and [helm-x][] are installed only when you pass a version for them.

## Usage

Add the following to your workflow

```yml
- name: Configure helm, helmfile, and helm plugins
  uses: ibm-skills-network/action-helmfile@main
```

## Optional Inputs

You may choose to override the installed versions. Visit their GitHub releases page and grab the tag name.

- `helm-version`: helm version
- `helmfile-version`: helmfile version
- `helm-diff-version`: helm-diff version. Empty skips it.
- `helm-secrets-version`: helm-secrets version. Empty skips it.
- `helm-s3-version`: helm-s3 version. Not installed unless set.
- `helm-git-version`: helm-git version. Not installed unless set.
- `helm-x-version`: helm-x version. Not installed unless set.
- `sops-version`: sops version

A failed plugin install is retried twice before the step fails.

Example

```yml
- name: Configure helm, helmfile, and helm plugins
  uses: ibm-skills-network/action-helmfile@main
  with:
    helmfile-version: "0.149.0"
    helm-s3-version: "0.10.0"
```

[helm]: https://github.com/helm/helm
[helmfile]: https://github.com/helmfile/helmfile
[sops]: https://github.com/getsops/sops
[helm-diff]: https://github.com/databus23/helm-diff
[helm-secrets]: https://github.com/jkroepke/helm-secrets
[helm-s3]: https://github.com/hypnoglow/helm-s3
[helm-git]: https://github.com/aslafy-z/helm-git
[helm-x]: https://github.com/mumoshu/helm-x
