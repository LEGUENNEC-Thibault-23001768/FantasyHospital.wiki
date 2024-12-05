Bienvenue dans l'**Hôpital Fantastique**, un jeu de gestion où vous gérez des créatures fantastiques et des services médicaux adaptés à leurs besoins. Ce manuel vous guide à travers les fonctionnalités et mécanismes principaux pour exploiter efficacement votre hôpital.

---

## **1. Objectif du jeu**  
Le but est de gérer un hôpital spécialisé pour des créatures fantastiques. Vous devez équilibrer les soins des créatures, la gestion des médecins et les budgets des services tout en maintenant la satisfaction générale.

---

## **2. Les éléments de base**  

### **2.1. Créatures fantastiques**  
Les créatures sont des patients de l'hôpital. Chaque créature possède :  
- **Nom** : Identification unique.  
- **État de santé** : Sain, malade ou en convalescence.  
- **Moral** : Indique leur bonheur.  
- **Maladies** : Les affections qui nécessitent des soins.

#### Actions sur les créatures :  
- **Soins médicaux** : Administrés par des médecins.  
- **Transfert** : Déplacer une créature vers un autre service.  

---

### **2.2. Services médicaux**  
Les services sont les départements où les créatures reçoivent des soins. Chaque service a :  
- **Nom** : Exemple : Crypte, Centre de quarantaine.  
- **Capacité** : Nombre maximum de créatures pouvant être admises.  
- **Budget** : Argent disponible pour les opérations.  

#### Types de services spéciaux :  
1. **Crypte** : Offre des soins aux créatures nécessitant des températures basses.  
   - Paramètre modifiable : Température (15-20°C).  
2. **Centre de quarantaine** : Isoler les créatures infectées.  
   - Paramètre modifiable : Isolement (activé/désactivé).  

---

### **2.3. Médecins**  
Les médecins sont les acteurs principaux pour :  
- Examiner les services et les créatures.  
- Soigner les maladies.  
- Réviser les budgets des services.  

Chaque médecin a un nombre limité d’actions par intervalle de temps.

---

## **3. Fonctionnement**  

### **3.1. Ajout d’un service médical**  
- Lorsqu’un service est créé, il est ajouté à l’hôpital, sous réserve de ne pas dépasser la limite des services définie. (Prévu développement.)

### **3.2. Ajout d’une créature**  
1. Lorsqu’une créature arrive, elle est assignée à un service spécifique.
2. Si aucune place n’est disponible, elle reste en attente.  (En développement)

---

## **4. Simulation de l’hôpital**  
La simulation progresse par intervalles de temps, où plusieurs événements peuvent se produire :  
- Les créatures peuvent tomber malades ou perdre du moral.  
- Les budgets peuvent nécessiter des révisions.  
- Des paramètres des services (comme l’isolement) peuvent être ajustés.  

Chaque médecin peut effectuer des actions stratégiques pour maintenir le fonctionnement optimal de l’hôpital.

---

## **5. Actions possibles**  

### **5.1. Pour un service médical**  
- **Révision du budget** : Modifier l’allocation des fonds.  
- **Ajustement des paramètres** : Par exemple, température dans la crypte.  

### **5.2. Pour une créature**  
- **Soins médicaux** : Traiter les maladies.  
- **Transfert** : Déplacer vers un service approprié.

### **5.3. Pour un médecin**  
1. **Examiner un service** : Vérifie l’état des créatures et des finances.  
2. **Soigner les créatures** : Administrer des soins.  
3. **Réviser le budget** : Rééquilibrer les finances.  
4. **Transférer des créatures** : Déplacer entre services.  

---

## **6. Interface graphique (en développement)**  
L’interface permet d’interagir visuellement avec les entités :  
- **Drag & Drop** :  
  - **Services médicaux** : Glissez un bouton correspondant sur la carte pour créer un service à un emplacement précis.  
  - **Créatures** : Glissez une créature vers un service pour l’y placer.  
- **Couleurs des entités** :  
  - Créatures : Différenciées par couleur selon leur type (Exemple : Elfes en bleu).  
  - Services : Codés par couleur selon leur type (Exemple : Crypte en rouge foncé).

---

## **7. Gestion avancée**  

### **7.1. Maladies des créatures**  
Les maladies surviennent aléatoirement. Il est crucial d’avoir des médecins et des budgets suffisants pour les traiter rapidement.  

### **7.2. Morale des créatures**  
Le moral diminue si elles attendent trop longtemps ou si leur maladie n’est pas soignée. Une gestion rapide et efficace est donc essentielle.  

---

## **8. Résolution des problèmes courants**  
- **Impossible d'ajouter un service** : Vérifiez que la capacité maximale n’est pas atteinte.  
- **Créature non placée** : Assurez-vous qu’un service adapté dispose de places disponibles.  
- **Baisse drastique de morale** : Traitez les créatures rapidement et améliorez les services.  

---

## **9. Fin de partie (en cours de développement)**  
La simulation peut se terminer automatiquement après un nombre d’intervalles prédéfini ou manuellement. L’évaluation finale dépend de :  
- Le nombre de créatures soignées avec succès.  
- Le moral global des créatures.  
- L’équilibre financier de l’hôpital.

---
