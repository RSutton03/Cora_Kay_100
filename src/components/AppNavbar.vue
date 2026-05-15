
<template>
    <v-app-bar color="white" dark>
        <v-app-bar-nav-icon @click="drawer = !drawer"></v-app-bar-nav-icon>
        
        <div class="d-flex align-center title-group">
            <span class="title-text">Our Mem</span>
            <v-img
                src="@/assets/heart.png"
                max-width="50"
                class="heart-img"
            ></v-img>
            <span class="title-text">ries</span>
        </div>
        
        <v-spacer></v-spacer>
        
        <v-btn
            text
            to="/years"
            class="nav-btn"
        >Years</v-btn>
        <v-btn
            text
            to="/photos"
            class="nav-btn"
        >Photos</v-btn>
        <v-btn
            text
            to="/recipes"
            class="nav-btn"
        >Recipes</v-btn>
        <v-btn
            text
            to="/about"
            class="nav-btn"
        >About Us</v-btn>
    </v-app-bar>
    
    <v-navigation-drawer v-model="drawer" temporary color="red" text-color="white">
        <v-list>
            <v-list-item to="/years">Years</v-list-item>
            <v-list-item to="/photos">Photos</v-list-item>
            <v-list-item to="/recipes">Recipes</v-list-item>
            <v-list-item to="/about">About Us</v-list-item>
        </v-list>
    </v-navigation-drawer>
</template>

<script>
export default {
    data() {
        return {
            drawer: false
        }
    }
}
</script>

<style scoped>
.title-text {
    font-family: "Chalkduster", "Times New Roman", serif;
    font-weight: 700;
    letter-spacing: 0.5px;
    font-size: 30px;
    color: red;
}

.title-group {
    gap: 0px;
}

.heart-img {
    width: 40px;
    height: 40px;
    object-fit: contain;
}

.nav-btn {
    font-family: "Chalkduster", "Times New Roman", serif;
    font-weight: 700;
    letter-spacing: 0.5px;
    text-transform: none;
    color: red;
}
</style>