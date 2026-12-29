# TP APC : parcours P2 dans n8n

Annexe de mon TP « Parcours, calendriers et pression commerciale » (Digital Marketing Automation, ESITH).

C'est le schéma de la partie B (entretien préventif), testé avec les 5 machines de l'énoncé.

![Flux P2](capture_n8n.png)

Seule la pompe P3 de C2 entre dans le parcours :

- 2 mars : email de service (80 %)
- 5 mars : email marketing (kit à −10 %)
- 9 mars : SMS + technicien (compteur à 96 %)
- 10 mars : sortie, intervention planifiée

Pour tester : importer `TP_APC_P2_n8n.json` dans n8n, cliquer sur Execute, puis ouvrir « Journal des messages ».

C'est une simulation : aucun message n'est envoyé, les attentes durent 1 seconde, et la sortie est vérifiée seulement à J+3 et J+7.
