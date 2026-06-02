<template>
<div class="flex h-screen bg-gray-100">
    <!--Asidebar which will used to call the items content -->
    <aside class="w-68 bg-green-800 text-white flex flex-col">
   <div class="p-6 text-2xl font-bold border-b border-green-700">Dashboard</div>

    <nav class="flex-1 p-4">
        <button @click="activeMenu='overview'":class="activemenu==='overview'?'bg-green-700':'hover:bg-green-700'"
        class="w-full text-left px-4 py-3 rounded mb-2">Overview</button>
        <button @click="activeMenu='booking'":class="activemenu==='booking'?'bg-green-700':'hover:bg-green-700'"
        class="w-full text-left px-4 py-3 rounded mb-2">Booking</button>
        <button @click="activeMenu='Users'":class="activemenu==='Users'?'bg-green-700':'hover:bg-green-700'"
        class="w-full text-left px-4 py-3 rounded mb-2">Users</button>



    </nav>
    <!--Button of logout-->
    <div class="p-4 border-t border-green-700">
    <button @click="logout" class="w-full bf-red-600 hover:bg-red-800 px-4 py-2 rounded">Log out</button>
    </div>
    </aside>
<!--Main content-->
<main clas="flex-1 overflow-y-auto p-8">

    
</main>

</div>

</template>