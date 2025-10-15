<script setup>

import { ref, computed } from 'vue'

const pokemones = [
    { id: "1", nombre: "pikachu", img: 'https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/other/official-artwork/25.png' },
    { id: "2", nombre: "kakuna", img: 'https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/other/official-artwork/14.png' },
    { id: "3", nombre: "beedrill", img: 'https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/other/official-artwork/15.png' },
    { id: "4", nombre: "metapod", img: 'https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/other/official-artwork/11.png' },
    { id: "5", nombre: "rattata", img: 'https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/other/official-artwork/19.png' },
    { id: "6", nombre: "spearow", img: 'https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/other/official-artwork/21.png' },
    { id: "7", nombre: "fearow", img: 'https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/other/official-artwork/22.png' },
    { id: "8", nombre: "ekans", img: 'https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/other/official-artwork/23.png' },
    { id: "9", nombre: "arbok", img: 'https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/other/official-artwork/24.png' },

];

const busqueda = ref('');
const error = ref('');

// Método de validación
const validarBusqueda = () => {
    error.value = ''; // Limpiar error anterior

    if (busqueda.value.trim() === '') {
        error.value = 'Por favor, ingresa un nombre de Pokémon';
        return false;
    }

    if (busqueda.value.length < 2) {
        error.value = 'La búsqueda debe tener al menos 2 caracteres';
        return false;
    }

    if (!/^[a-zA-Z]+$/.test(busqueda.value)) {
        error.value = 'Solo se permiten letras (sin números ni caracteres especiales)';
        return false;
    }

    return true; // Validación pasó
};

const pokemonesFiltrados = computed(() => {
    // Si no hay búsqueda, estan todos los pokémones
    if (!busqueda.value) return pokemones;

    // Si hay búsqueda, filtrar la lista de cards // iguala a minúsculas para evitar errores
    return pokemones.filter(pokemon =>
        pokemon.nombre.toLowerCase().includes(busqueda.value.toLowerCase())
    );
});
</script>


<template>
    <div class="container mt-4">
        <h2 class="text-center mb-4">Busca a tu Pokémon</h2>
        <h3 class="text-center mb-4">Pikachu /Kakuna /Beedrill /Metapod /Rattata /Spearow /Fearow /Ekans /Arbok </h3>

        <input type="text" class="form-control mb-4" placeholder="Buscar tu Pokémon..." v-model="busqueda">

        <div v-if="pokemonesFiltrados.length > 0">
            <div class="row">
                <div class="col-md-6 col-lg-4 mb-3" v-for="pokemon in pokemonesFiltrados" :key="pokemon.id">
                    <div class="card pokemon-card h-100">
                        <img :src="pokemon.img" class="card-img-top pokemon-img" :alt="pokemon.nombre">
                        <div class="card-body text-center">
                            <h5 class="card-title pokemon-name">{{ pokemon.nombre }}</h5>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <div v-else class="alert alert-warning text-center">
            El Pokémon "{{ busqueda }}" no existe.
        </div>
    </div>
</template>

<style>
body {
    background-color: #f8f9fa;
    padding: 20px;
}

.pokemon-card {
    background-color: white;
    border-radius: 15px;
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
    border: none;
    transition: transform 0.2s;
}

.pokemon-card:hover {
    transform: translateY(-5px);
}

.pokemon-img {
    height: 200px;
    object-fit: contain;
    padding: 15px;
}

.pokemon-name {
    text-transform: capitalize;
    font-weight: bold;
    color: #2c3e50;
    font-size: 1.2rem;
}

.no-results {
    text-align: center;
    color: #6c757d;
    font-style: italic;
    padding: 20px;
}

.card-body {
    background-color: #f8f9fa;
    border-bottom-left-radius: 15px;
    border-bottom-right-radius: 15px;
}
</style>
