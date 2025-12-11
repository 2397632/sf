# Base de Connaissances – Dépannage Windows

---

## Problème 1 : Fichiers qui ne s’ouvrent pas (extensions associées manquantes)

**Symptômes :**  
Lorsqu’un utilisateur tente d’ouvrir un fichier (ex : PDF, DOCX), Windows affiche :  
“Aucune application n’est associée à ce fichier pour effectuer cette action.”

### Cause possible
- Programme nécessaire non installé.  
- Association entre l’extension et le programme manquante ou corrompue.  
- Programme installé mais désinstallé/bugué après mise à jour.

### Étapes de dépannage
1) **Vérifier que le programme correspondant est installé**  
   - Exemples : Adobe Reader (PDF), Microsoft Word (DOCX).  
   - Sinon, l’installer depuis le site officiel.

   ![Ouvrir FIchier](./4.png)


2) **Associer le fichier au programme**  
   - Clic droit sur le fichier → **Ouvrir avec → Choisir une autre application**.  
   - Sélectionner le programme approprié.  
   - Cocher **“Toujours utiliser cette application pour ouvrir les fichiers [extension]”**.

   ![Ouvrir application](./5.png)

3) **Réinstaller le programme si nécessaire**  
   - Si déjà installé mais échec d’ouverture, réinstaller pour rétablir l’association.

4) **Tester l’ouverture du fichier**  
   - Double-cliquer pour vérifier que le fichier s’ouvre avec le bon programme.



---

## Problème 2 : Ordinateur lent au démarrage

### Étapes de dépannage
1) **Analyser le démarrage avec le Gestionnaire des tâches**  
   - Ouvrir **Gestionnaire des tâches** (Ctrl + Shift + Échap).  
   - Onglet **Démarrage**.  
   - Identifier les programmes à forte influence (impact élevé).

   ![Gestionnaire des tâches](1.png)


2) **Désactiver les programmes inutiles au démarrage**  
   - Sélectionner les programmes non essentiels → **Désactiver**.  
   - Exemples : messageries, mises à jour automatiques, apps non critiques.

3) **Nettoyer les fichiers temporaires et inutiles**  
   - Ouvrir **Nettoyage de disque** (Menu Démarrer → “Nettoyage de disque”).  
   - Sélectionner temporaires, cache, corbeille → **OK**.

   ![Netoyer](2.png)


4) **Vérifier les mises à jour Windows**  
   - Menu Démarrer → **Paramètres → Mise à jour et sécurité → Windows Update**.  
   - Installer les mises à jour disponibles.

   ![Redémarer](3.png)


5) **Redémarrer et tester**  
   - Mesurer le temps de démarrage et la réactivité.

---
