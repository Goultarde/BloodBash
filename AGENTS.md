# Development Notes

## `dev` branch

The `dev` branch contains the current combined BloodBash changes:

- compromise dossiers display the object's Distinguished Name;
- GPO dossiers display objects linked through `GPLink` under `Linked to`;
- `--from-principal`, `--from-principal-file`, and `--from-principal-export` are the preferred dossier options;
- `--from-user`, `--from-user-file`, and `--from-user-export` remain compatibility aliases;
- the large ASCII banner is skipped for focused principal dossiers;
- missing export options do not cause an `AttributeError`.

The branch is pushed to `origin/dev` and installed in the `pentest-ad` container with `pipx --force`.

Useful commands:

```bash
bloodbash COLLECTION.zip --from-principal PRINCIPAL
bloodbash COLLECTION.zip --from-principal PRINCIPAL --from-principal-export ./dossier
```
