<script>
    import Card from "$lib/components/Card.svelte";
    import Hero from "$lib/components/Hero.svelte";

</script>
<main>
    <Hero />

    <!-- change items from for loop next project -->
    <div class="card-items">
        <Card />
        <Card />
    </div>

    <h1>Welcome to SvelteKit</h1>
    <p>Visit <a href="https://svelte.dev/docs/kit">svelte.dev/docs/kit</a> to read the documentation</p>
</main>

<style>
    main {
        width: 80%;
        margin: 2px auto;
        /* border: 2px solid black; */
    }

    .card-items {
        display: flex;
        gap: 20%;
    }
</style>


