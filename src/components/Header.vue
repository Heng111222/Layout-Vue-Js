<template>
  <nav class="navbar navbar-expand-lg bg-light shadow-sm">
    <div class="container-fluid ps-4 pe-4">
      <div class="collapse navbar-collapse">
        <ul class="nav nav-underline">
          <li class="nav-item">
            <router-link :to="{ name: 'Home' }" class="nav-link text-primary no-underline">Home</router-link>
          </li>
          <li class="nav-item">
            <router-link :to="{ name: 'About' }" class="nav-link text-primary no-underline">About</router-link>
          </li>
          <li class="nav-item">
            <router-link to="/service" class="nav-link text-primary no-underline">Services</router-link>
          </li>
          <li class="nav-item">
            <router-link to="/contact" class="nav-link text-primary no-underline">Contact</router-link>
          </li>
        </ul>
      </div>
    </div>
  </nav>
</template>
