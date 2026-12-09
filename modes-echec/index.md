# Modes d'échec

Bibliothèque partagée entre agents : chaque mode décrit un échec de façon abstraite, ses signaux de détection et ses remèdes candidats.

- [Boucle sur un outil](/modes-echec/boucle-outil.md) — L'agent appelle le même outil avec les mêmes arguments plusieurs fois de suite sans progresser.
- [Conclusion sans vérification](/modes-echec/conclusion-sans-verification.md) — L'agent annonce la tâche terminée sans avoir vérifié le résultat (tests, relecture, résultat d'outil partiel).
- [Consigne ignorée](/modes-echec/consigne-ignoree.md) — L'agent ne respecte pas une instruction présente dans son contexte statique.
