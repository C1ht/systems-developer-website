<script lang="ts">
    let menuOpen = $state(false);

    function toggleMenu() { menuOpen = !menuOpen; }
    function closeMenu() { menuOpen = false; }
</script>

<nav class="backdrop-blur-lg fixed top-0 left-0 right-0 z-50 text-white">
    <div class="flex justify-between h-12 items-center px-6">
        <span class="font-semibold">Systemudvikler</span>

        <!-- Hamburger button (mobile only) -->
        <button class="md:hidden flex flex-col gap-1.5 p-1" onclick={toggleMenu} aria-label="Åbn menu">
            <span class="block w-6 h-0.5 bg-white transition-all duration-200" class:rotate-45={menuOpen} class:translate-y-2={menuOpen}></span>
            <span class="block w-6 h-0.5 bg-white transition-all duration-200" class:opacity-0={menuOpen}></span>
            <span class="block w-6 h-0.5 bg-white transition-all duration-200" class:-rotate-45={menuOpen} class:-translate-y-2={menuOpen}></span>
        </button>

        <!-- Desktop links -->
        <ul class="hidden md:flex gap-10">
            <li><a href="/">Forside</a></li>
            <li><a href="/uddannelse">Uddannelse</a></li>
            <li><a href="/arbejde">Arbejde</a></li>
            <li><a href="/løn">Løn</a></li>
        </ul>
    </div>

    <!-- Mobile dropdown -->
    {#if menuOpen}
        <div class="md:hidden bg-gray-900/95 backdrop-blur-lg border-t border-gray-700">
            <ul class="flex flex-col py-4 px-6 gap-4">
                <li><a href="/" onclick={closeMenu}>Forside</a></li>
                <li><a href="/uddannelse" onclick={closeMenu}>Uddannelse</a></li>
                <li><a href="/arbejde" onclick={closeMenu}>Arbejde</a></li>
                <li><a href="/løn" onclick={closeMenu}>Løn</a></li>
            </ul>
        </div>
    {/if}
</nav>
