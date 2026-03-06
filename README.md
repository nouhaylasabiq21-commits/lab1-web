"# lab1-web" 
# Lab 1 – HelloToast (Android)

## Objectif du laboratoire

Le but de ce laboratoire est de créer une petite application Android qui permet :

* d’afficher un **message Toast**
* d’incrémenter un **compteur affiché à l’écran**

L’application contient **deux boutons** :

* un bouton pour afficher un message **Toast**
* un bouton pour **incrémenter un compteur**

---

# 1. Création du projet

1. Ouvrir **Android Studio**
2. Cliquer sur **New Project**
3. Choisir **Empty Activity**
4. Configurer le projet :

| Paramètre     | Valeur               |
| ------------- | -------------------- |
| Nom du projet | HelloToast           |
| Langage       | Java                 |
| Minimum SDK   | API 24 (Android 7.0) |

---

# 2. Conception de l’interface

Les interfaces Android sont décrites avec le langage **XML**.

Chaque élément visuel correspond à une **balise XML** comme :

* `<TextView>` : afficher du texte
* `<Button>` : bouton cliquable
* `<LinearLayout>` : organiser les éléments

Fichier à modifier :

```
res/layout/activity_main.xml
```
### Explication

* **LinearLayout** : organise les éléments verticalement
* **TextView** : affiche la valeur du compteur
* **Button** : bouton sur lequel l'utilisateur peut cliquer
* **android:id** : identifiant permettant d'accéder au composant depuis Java

---

# 3. Logique de l’application (Java)

Fichier :

```
MainActivity.java
```

---

# 4. Explication du code

| Méthode                | Description                                    |
| ---------------------- | ---------------------------------------------- |
| `onCreate()`           | appelée au démarrage de l'activité             |
| `setContentView()`     | lie l'interface XML au code Java               |
| `findViewById()`       | permet d'accéder aux composants de l'interface |
| `setOnClickListener()` | détecte un clic sur un bouton                  |
| `Toast.makeText()`     | affiche un message temporaire                  |
| `setText()`            | modifie le texte affiché dans un TextView      |

---

# 5. Résultat attendu

Lorsque l’application s’exécute :
<img width="212" height="388" alt="image" src="https://github.com/user-attachments/assets/eb9f1655-1965-4ce1-86af-8f166cb29885" />


* Le bouton **Afficher un message** affiche un **Toast : "Bonjour !"**
* <img width="190" height="390" alt="image" src="https://github.com/user-attachments/assets/3d35df1e-f980-4112-b1c2-fa7b6836ce84" />

* 
* Le bouton **Incrémenter le compteur** augmente la valeur du compteur affiché
* <img width="201" height="379" alt="image" src="https://github.com/user-attachments/assets/4a75f66c-83a8-405b-8a7c-9fa7f78524b4" />


---

# Conclusion

Ce laboratoire permet d’apprendre les bases du développement Android :

* création d’un projet Android
* utilisation du **XML pour l’interface**
* gestion des **événements utilisateur**
* manipulation des **composants UI en Java**

Ce principe est utilisé dans presque toutes les applications Android.

---

