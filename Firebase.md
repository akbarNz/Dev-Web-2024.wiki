# Résumé coaching 5.a
```diff
+ Qu'avez vous comme données dans Firebase ? Quel est le format ?
+ Comment enregistrez-vous les données ? A la main ? Avec l'application ? Avec le projet d'électronique ?
+ Comment récupérez-vous les données 
```
## 1. Les données dans Firebase

Les données qui seront utilisées dans firebase, sont des données qui seront utiles pour le projet d'électronique. Les données qui sont stocker dans la base de donnée firebase sont envoyées grâce à ce morceau de code : 

`try {
      // Envoi à Firebase
      await addDoc(collection(db, "reservations"), {
        nbr_personne: reservationData.nbr_personne,
        firebase_created_at: serverTimestamp()
      });

      // Envoi à votre backend
      const response = await fetch("http://localhost:5001/reserve", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(reservationData),
      });

      if (!response.ok) throw new Error("Erreur backend");
      
      const result = await response.json();
      alert("Réservation enregistrée avec succès !");
    } catch (error) {
      console.error("Erreur:", error);
      alert(`Erreur lors de l'enregistrement: ${error.message}`);
    } finally {
      setIsSubmitting(false);
    }`

Et grâce à ce formulaire : 

<img width="1173" alt="image" src="https://github.com/user-attachments/assets/da46d055-d34f-4e39-98be-c3a44b94c10b" />


## 2. Enregistrement de données

L'enregistrement des données se fait dans une base de données connectée à notre projet firebase et est écrit sous ce format : 

<img width="1111" alt="image" src="https://github.com/user-attachments/assets/716cdc64-12a3-4d5c-b130-4f7039a24ffe" />


## 3. Récupération de données

Le but suivant est de récupérer les informations de la base de données firebase et des implémentés dans notre projet. Pour ce fait, nous travaillons sur un Raspberry pi pico w qui nous sert de microcontrôleur. Celui-ci permet la communication entre la base de donnée et le projet qui Si le nombre de personnes dans la pièce (capteur qui compte) est inférieur que la base de donnée, led en vert, si le nombre est le même, les leds sont mises en jaune s'il est supérieur, led rouge.

## 4. Infos utiles pour comprendre le travail effectué et l'utilisation de Firebase au sein de votre projet

Pour notre projet d'électronique, nous utilisons différents composants tels que : 

- Raspberry pi pico w --> rôle microcontroleur
- led RGB --> Rôle affichage de la limite 
- Décodeur (4511) --> rôle récupérer les signaux et les transmettre aux afficheurs 7 segments.
- Afficheurs 7 segments --> rôle affiché le nombre de personnes qui sont passées devant les détecteurs.
- Résistance --> Afin de ne pas cramer les leds avec le courant.