<div class="pt-16 min-h-screen bg-gray-950 text-white">

    <!-- Page header -->
    <div class="bg-gradient-to-r from-gray-950 via-cyan-950/40 to-gray-950 border-b border-cyan-900/40 px-4 md:px-6 py-10 md:py-16">
        <div class="max-w-4xl mx-auto flex flex-col md:flex-row md:items-center gap-8">
            <div class="flex-1">
                <span class="text-xs font-semibold uppercase tracking-widest text-cyan-500 mb-3 block">Arbejdsliv</span>
                <h1 class="text-3xl md:text-5xl font-bold text-white mb-4">
                    Arbejde som <span class="text-cyan-400">systemudvikler</span>
                </h1>
                <p class="text-gray-300 text-base md:text-lg max-w-xl">
                    En systemudvikler arbejder med at designe, bygge og vedligeholde digitale systemer og softwareløsninger. Jobbet kræver teknisk indsigt, analytisk tænkning og evnen til at samarbejde i teams.
                </p>
            </div>
            <div class="flex-shrink-0 bg-cyan-900/20 border border-cyan-700/40 rounded-2xl px-8 py-6 text-center">
                <p class="text-cyan-400 text-xs uppercase tracking-widest mb-1">Arbejdstid</p>
                <p class="text-4xl md:text-5xl font-black text-white">37</p>
                <p class="text-cyan-400 font-medium mt-1">timer / uge</p>
            </div>
        </div>
    </div>

    <div class="max-w-4xl mx-auto px-4 md:px-6 py-8 md:py-16">

        <section class="mb-12">
            <h2 class="text-xl md:text-2xl font-semibold mb-6 text-blue-300">Typiske arbejdsopgaver</h2>
            <ul class="grid grid-cols-1 md:grid-cols-2 gap-4">
                <li class="bg-gray-800 rounded-xl p-5 border border-gray-700">
                    <h3 class="font-semibold text-white mb-1">Udvikling af software</h3>
                    <p class="text-gray-400 text-sm">Skrive og teste kode i programmeringssprog som Python, Java, C# eller JavaScript.</p>
                </li>
                <li class="bg-gray-800 rounded-xl p-5 border border-gray-700">
                    <h3 class="font-semibold text-white mb-1">Systemarkitektur</h3>
                    <p class="text-gray-400 text-sm">Designe strukturen og opbygningen af større softwaresystemer og databaser.</p>
                </li>
                <li class="bg-gray-800 rounded-xl p-5 border border-gray-700">
                    <h3 class="font-semibold text-white mb-1">Fejlsøgning og vedligeholdelse</h3>
                    <p class="text-gray-400 text-sm">Identificere og løse fejl i eksisterende systemer samt sikre stabil drift.</p>
                </li>
                <li class="bg-gray-800 rounded-xl p-5 border border-gray-700">
                    <h3 class="font-semibold text-white mb-1">Samarbejde med kunder</h3>
                    <p class="text-gray-400 text-sm">Afholde møder med kunder og kolleger for at forstå krav og levere løsninger.</p>
                </li>
                <li class="bg-gray-800 rounded-xl p-5 border border-gray-700">
                    <h3 class="font-semibold text-white mb-1">Test og kvalitetssikring</h3>
                    <p class="text-gray-400 text-sm">Skrive automatiserede tests og gennemgå kode for at sikre høj kvalitet.</p>
                </li>
                <li class="bg-gray-800 rounded-xl p-5 border border-gray-700">
                    <h3 class="font-semibold text-white mb-1">Dokumentation</h3>
                    <p class="text-gray-400 text-sm">Skrive teknisk dokumentation, så andre udviklere kan forstå og bruge systemerne.</p>
                </li>
            </ul>
        </section>

        <section class="mb-12">
            <h2 class="text-xl md:text-2xl font-semibold mb-6 text-blue-300">Arbejdsmiljø og hverdag</h2>
            <div class="bg-gray-800 rounded-xl p-6 border border-gray-700 text-gray-300 leading-relaxed space-y-4">
                <p>
                    De fleste systemudviklere arbejder på kontor eller hjemmefra (remote), ofte i IT-virksomheder, konsulentfirmaer eller i større organisations IT-afdelinger. Mange steder arbejdes der med agile metoder som Scrum, hvor teamet holder korte daglige møder og planlægger arbejdet i sprints.
                </p>
                <p>
                    Arbejdsugen er typisk 37 timer, og der er generelt god fleksibilitet i hvornår og hvor man arbejder. Jobbet kræver konstant opdatering af sine kompetencer, da teknologier udvikler sig hurtigt.
                </p>
            </div>
        </section>

        <section>
            <h2 class="text-xl md:text-2xl font-semibold mb-6 text-blue-300">Brancher og arbejdspladser</h2>
            <div class="flex flex-wrap gap-3">
                {#each ['IT-virksomheder', 'Konsulentfirmaer', 'Banker og finans', 'Sundhedssektoren', 'Det offentlige', 'E-handel', 'Spilbranchen', 'Forsvarsindustrien', 'Teleselskaber', 'Startups'] as branche}
                    <span class="bg-blue-900 text-blue-200 px-4 py-2 rounded-full text-sm font-medium border border-blue-700">{branche}</span>
                {/each}
            </div>
        </section>

    </div>
</div>
