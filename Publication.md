Ce dépôt ne contient pas le code de l'application. Il en publie une copie exacte.

1. Le propriétaire signe une version dans le [dépôt d'origine](https://github.com/DarkAngelDaoud/Coach-Mass-KVES).
2. Toutes les 6 heures, ou à la demande, le programme de ce dépôt récupère la version.
3. Il contrôle la signature (Ed25519) et l'empreinte de chaque fichier.
4. Si tout est conforme, il publie. Sinon, l'ancienne version reste en ligne.

## Vérifier soi-même

Dans l'application : **Plus > À propos**, où la signature est contrôlée.

## Pour le propriétaire

Après une nouvelle version, ouvre [Actions > Publier la copie signée](https://github.com/Coach-Mass-KVES/Coach-Mass-KVES/actions/workflows/publier.yml), puis **Run workflow** pour ne pas attendre.
