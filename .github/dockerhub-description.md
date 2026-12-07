# Atropos

A self-hosted rule and workflow engine with scoped permissions, explicit execution and audit history.

**Published engine and client: @VERSION@. Linux amd64.**

```sh
docker pull decryptus/atropos:@VERSION@
docker run --rm --network none decryptus/atropos:@VERSION@ --help
```

[Container setup and persistent storage](https://github.com/decryptus/atropos/blob/main/docs/user/docker.md) · [Compose example](https://github.com/decryptus/atropos/blob/main/docker/compose.yml) · [Release notes](https://github.com/decryptus/atropos/releases/tag/v@VERSION@)

Configure the service and its authentication explicitly. Preserve persistent volumes and use the documented pause, backup and restart procedure. Saving, evaluating or activating a rule never authorizes an intervention by itself. Unknown external outcomes are retained as uncertain.

The engine runs independently of Atraxis and AI providers. The separately installed `atropos-client` package does not require the engine, Redis or ZEN. Engine and client versions must match; existing consumers retain their own qualified dependency pins.

## Français

Atropos est un moteur de règles et de workflows à héberger soi-même. Les permissions, l’admission explicite des actions et l’historique restent contrôlés par le moteur.

La version publiée est **@VERSION@**, pour Linux amd64. Configurer explicitement le service et son authentification, conserver les volumes persistants et suivre la procédure de pause, sauvegarde et redémarrage. Enregistrer, évaluer ou activer une règle ne déclenche pas automatiquement une intervention.

[Website](https://atraxis.io/#atropos) · [User guide](https://github.com/decryptus/atropos/blob/main/docs/user/README.md) · [Source and GPL-3.0 license](https://github.com/decryptus/atropos)
