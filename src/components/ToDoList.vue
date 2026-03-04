<script setup>
import { reactive } from 'vue';
import { Chose } from '../Chose.js';
import ToDoListItem from './ToDoListItem.vue';
import ToDoForm from './ToDoForm.vue';
import { onMounted } from 'vue';

const listeC = reactive([]);

function handlerDelete(index) {
  listeC.splice(index, 1);
}

function handlerFaire(index) {
  listeC[index].faire();
}

function handlerAdd(l) {
  let myHeaders = new Headers();
  myHeaders.append('Content-Type', 'application/json');
  const fetchOptions = {
    method: 'POST',
    headers: myHeaders,
    body: JSON.stringify({ libelle: l, fait: false }),
  };
  fetch(url, fetchOptions)
    .then((response) => response.json())
    .then((dataJSON) => {
      listeC.push();
      console.log(dataJSON);
    })
    .catch((error) => {
      console.log(error);
    });
}

const url = `https://apitodo.pecatte.fr/api/88/todos`;

function getToDos() {
  // qd il dit faire méthode je dois fazire fonction
  fetch(url)
    .then((response) => response.json())
    .then((dataJSON) => {
      console.log(dataJSON);
      dataJSON.forEach((tache) => {
        // On crée une nouvelle Chose et on l'ajoute au tableau réactif il faut écrire tous les "attributs" sinon sur l'écran on aura que des undefined et faut pas oublier le JSON pour data
        listeC.push(new Chose(tache.id, tache.libelle, tache.fait));
      });
    })
    .catch((error) => {
      // Si la requête échoue, on affiche l'erreur dans la console
      console.log(error);
    });
}

onMounted(() => {
  getToDos();
});
</script>

<template>
  <h3>Liste des choses à faire TP 04/02</h3>

  <ToDoForm @eventAdd="handlerAdd" />

  <ul>
    <ToDoListItem
      v-for="(chose, index) in listeC"
      :key="chose.id"
      :chose="chose"
      @eventDelete="handlerDelete(index)"
      @eventFaire="handlerFaire(index)"
    />
  </ul>
</template>
