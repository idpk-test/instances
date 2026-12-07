# Installation secrets

Written by `make secrets-init` in the IdPlatformKit Orchestrator, SOPS-encrypted
with this installation's age key (recipient `age1rmjgwma02n9k3rduccdky6fvz3ltrwkzh590mq9lg3xfz7xmlsks6vu280`). Only values are
encrypted. Argo CD's `installation-secrets` Application syncs this folder;
sops-secrets-operator decrypts it in the cluster. Don't edit by hand: run
`make secrets-init` again.
