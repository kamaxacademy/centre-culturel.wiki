# Welcome to the centre-culturel wiki!

### Configuration requise pour le système de gestion de la bibliothèque

Nous nous concentrerons sur l'ensemble des exigences suivantes lors de la conception du système de gestion de bibliothèque:

1. Tout membre de la bibliothèque devrait pouvoir rechercher des livres par titre, auteur, catégorie de sujet ainsi que par date de publication.

2. Chaque livre aura un numéro d'identification unique et d'autres détails, y compris un numéro de rack, qui aideront à localiser physiquement le livre.

3. Il peut y avoir plus d'un exemplaire d'un livre, et les membres de la bibliothèque doivent pouvoir vérifier et réserver n'importe quel exemplaire. 

4. Le système devrait être en mesure de récupérer des informations telles que qui a pris un livre particulier ou quels sont les livres extraits par un membre spécifique de la bibliothèque.

5. Il devrait y avoir une limite maximale (5) sur le nombre de livres qu'un membre peut consulter.

6. Il devrait y avoir une limite maximale (10) sur le nombre de jours pendant lesquels un membre peut conserver un livre.

7. Le système devrait pouvoir percevoir des amendes pour les livres retournés après la date d'échéance.

8. Les membres devraient pouvoir réserver des livres qui ne sont pas disponibles actuellement.

9. Le système devrait être en mesure d'envoyer des notifications chaque fois que les livres réservés deviennent disponibles, ainsi que lorsque le livre n'est pas retourné dans les délais.

10. Chaque livre et carte de membre aura un code-barres unique. Le système pourra lire les codes-barres des livres et des cartes de bibliothèque des membres.

### Diagramme de cas d'utilisation

Voici les principaux cas d'utilisation du système de gestion de bibliothèque:

1. Ajouter / Supprimer / Modifier un livre: pour ajouter, supprimer ou modifier un livre ou un élément de livre.

2. Rechercher dans le catalogue: pour rechercher des livres par titre, auteur, sujet ou date de publication.

3. Enregistrer un nouveau compte / annuler l'adhésion: pour ajouter un nouveau membre ou annuler l'adhésion d'un membre existant.

4. Livre de départ: pour emprunter un livre à la bibliothèque.

5. Réserver un livre: pour réserver un livre qui n'est pas disponible actuellement.

6. Renouveler un livre: pour réemprunter un livre déjà emprunté.

7. Retourner un livre: pour retourner un livre à la bibliothèque qui a été remis à un membre.


### Class Diagram

Here are the main classes of our Library Management System:

Library: The central part of the organization for which this software has been designed. It has attributes like ‘Name’ to distinguish it from any other libraries and ‘Address’ to describe its location.

Book: The basic building block of the system. Every book will have ISBN, Title, Subject, Publishers, etc.

BookItem: Any book can have multiple copies, each copy will be considered a book item in our system. Each book item will have a unique barcode.

Account: We will have two types of accounts in the system, one will be a general member, and the other will be a librarian.

LibraryCard: Each library user will be issued a library card, which will be used to identify users while issuing or returning books.

BookReservation: Responsible for managing reservations against book items.

BookLending: Manage the checking-out of book items.

Catalog: Catalogs contain list of books sorted on certain criteria. Our system will support searching through four catalogs: Title, Author, Subject, and Publish-date.

Fine: This class will be responsible for calculating and collecting fines from library members.

Author: This class will encapsulate a book author.

Rack: Books will be placed on racks. Each rack will be identified by a rack number and will have a location identifier to describe the physical location of the rack in the library.

Notification: This class will take care of sending notifications to library members.

![](https://www.educative.io/api/collection/5668639101419520/5692201761767424/page/5636470266134528/image/5690449683546112.png)
### Activity diagrams

![](https://www.educative.io/api/collection/5668639101419520/5692201761767424/page/5636470266134528/image/5690449683546112.png)

Check-out a book: Any library member or librarian can perform this activity. Here are the set of steps to check-out a book:

widget
Return a book: Any library member or librarian can perform this activity. The system will collect fines from members if they return books after the due date. Here are the steps for returning a book:

widget
Renew a book: While renewing (re-issuing) a book, the system will check for fines and see if any other member has not reserved the same book, in that case the book item cannot be renewed. Here are the different steps for renewing a book:

widget
![](https://www.educative.io/api/collection/5668639101419520/5692201761767424/page/5636470266134528/image/5972651845615616.png)