# Ajout des projets d'automatisation au portfolio

## Objectif
Mettre en avant les deux automatisations construites par Marvin :
la prospection commerciale par mail et la publication de videos sur les reseaux.

## Choix valides par Marvin
- Deux projets separes (pas une carte groupee).
- Projets prives : pas de lien public, bouton "Me contacter" (comme Biche.).

## Fichiers impactes
- app/models/project.rb   (2 entrees Project ajoutees, private_project: true)
- config/locales/fr.yml   (2 blocs de traduction FR)
- config/locales/en.yml   (2 blocs de traduction EN)
- (auto) pages detail + sitemap.xml : generes a partir de Project.all

## Etapes
- [x] Ajouter "prospection-auto" et "publication-reseaux" dans Project::ALL (prives)
- [x] Ajouter les textes FR (badge, tagline, desc, role, context, features)
- [x] Ajouter les textes EN
- [x] Verifier la validite YAML et le chargement des 5 projets en FR et EN (aucune cle manquante)

## Reste a faire (Marvin)
- Relire les textes des 2 nouvelles cartes (formulation publique de ton travail).
- Verifier le rendu en local (`bin/rails server` puis http://localhost:3000).
- Deployer sur Railway quand c'est valide (commit + push, apres ton feu vert).
