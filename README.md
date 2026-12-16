<!DOCTYPE html>
<html lang="fr" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Philippe Kahayira Kabugu — LA KREACÍON 72 | Portfolio Artistique</title>
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <script src="https://unpkg.com/lucide@0.460.0/dist/umd/lucide.min.js"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Playfair+Display:ital,wght@0,500;0,600;0,700;1,500&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            navy: {
              950: '#091322',
              900: '#0F1E36',
              800: '#182C4C',
              700: '#243E66'
            },
            ivory: {
              50: '#FBF9F5',
              100: '#F7F3EB',
              200: '#EFE8DA',
              300: '#E2D6C0'
            },
            gold: {
              400: '#D4B07A',
              500: '#C59B5F',
              600: '#A67E43'
            }
          },
          fontFamily: {
            sans: ['Inter', 'system-ui', 'sans-serif'],
            serif: ['Playfair Display', 'Georgia', 'serif']
          }
        }
      }
    };
  </script>
  <style>
    body {
      font-family: 'Inter', system-ui, sans-serif;
      background-color: #F7F3EB;
      color: #0F1E36;
    }
    .photo-frame {
      background-image:
        linear-gradient(45deg, rgba(15, 30, 54, 0.03) 25%, transparent 25%),
        linear-gradient(-45deg, rgba(15, 30, 54, 0.03) 25%, transparent 25%),
        linear-gradient(45deg, transparent 75%, rgba(15, 30, 54, 0.03) 75%),
        linear-gradient(-45deg, transparent 75%, rgba(15, 30, 54, 0.03) 75%);
      background-size: 20px 20px;
      background-position: 0 0, 0 10px, 10px -10px, -10px 0px;
    }
    @media print {
      .no-print { display: none !important; }
      body { background: #FFFFFF !important; }
      section { break-inside: avoid; }
    }
  </style>
</head>
<body class="antialiased selection:bg-navy-900 selection:text-ivory-100">

  <!-- Toast Notification -->
  <div id="toast" class="no-print fixed bottom-5 right-5 z-50 hidden max-w-sm rounded-xl bg-navy-900 px-4 py-3 text-sm text-ivory-100 shadow-2xl border border-gold-500/40 transition-all duration-300">
    <div class="flex items-center gap-2.5">
      <i data-lucide="check-circle-2" class="w-4 h-4 text-gold-400 shrink-0"></i>
      <span id="toast-msg">Action effectuée</span>
    </div>
  </div>

  <!-- Navigation -->
  <header class="no-print sticky top-0 z-40 border-b border-navy-900/10 bg-ivory-100/90 backdrop-blur-md">
    <div class="mx-auto flex max-w-6xl items-center justify-between px-4 py-3 sm:px-6">
      <a href="#accueil" class="flex items-center gap-3 group">
        <div class="flex h-10 w-10 items-center justify-center rounded-lg bg-navy-900 text-ivory-100 font-serif font-bold tracking-tight border border-gold-500/50 shadow-sm group-hover:bg-navy-800 transition">
          K72
        </div>
        <div>
          <div class="text-sm font-semibold tracking-wide text-navy-900 uppercase">LA KREACÍON 72</div>
          <div class="text-xs text-navy-700/80">Philippe Kahayira Kabugu</div>
        </div>
      </a>

      <nav class="hidden md:flex items-center gap-6 text-sm font-medium text-navy-800">
        <a href="#apropos" class="hover:text-gold-600 transition">À propos</a>
        <a href="#galerie" class="hover:text-gold-600 transition">Galerie &amp; Photos</a>
        <a href="#expositions" class="hover:text-gold-600 transition">Expositions</a>
        <a href="#competences" class="hover:text-gold-600 transition">Techniques</a>
        <a href="#contact" class="hover:text-gold-600 transition">Commandes</a>
      </nav>

      <div class="flex items-center gap-2">
        <button id="btn-print" type="button" class="inline-flex items-center gap-1.5 rounded-lg border border-navy-900/20 bg-ivory-50 px-3 py-2 text-xs font-medium text-navy-900 hover:bg-ivory-200 transition">
          <i data-lucide="printer" class="w-3.5 h-3.5"></i>
          <span class="hidden sm:inline">Imprimer / PDF</span>
        </button>
        <button id="btn-mobile-menu" type="button" aria-label="Ouvrir le menu" class="md:hidden inline-flex items-center justify-center rounded-lg border border-navy-900/20 p-2 text-navy-900 hover:bg-ivory-200 transition">
          <i data-lucide="menu" class="w-5 h-5"></i>
        </button>
      </div>
    </div>

    <!-- Mobile Menu -->
    <div id="mobile-menu" class="hidden md:hidden border-t border-navy-900/10 bg-ivory-50 px-4 py-3 space-y-2 text-sm font-medium text-navy-900">
      <a href="#apropos" class="block py-1.5 hover:text-gold-600">À propos</a>
      <a href="#galerie" class="block py-1.5 hover:text-gold-600">Galerie &amp; Photos</a>
      <a href="#expositions" class="block py-1.5 hover:text-gold-600">Expositions</a>
      <a href="#competences" class="block py-1.5 hover:text-gold-600">Techniques &amp; Matériel</a>
      <a href="#contact" class="block py-1.5 hover:text-gold-600">Commandes &amp; Contact</a>
    </div>
  </header>

  <!-- Hero Section -->
  <section id="accueil" class="relative overflow-hidden bg-navy-900 text-ivory-100">
    <div class="absolute inset-0 opacity-10 pointer-events-none" style="background-image: radial-gradient(#C59B5F 1px, transparent 1px); background-size: 28px 28px;"></div>
    <div class="relative mx-auto max-w-6xl px-4 py-14 sm:px-6 lg:py-20">
      <div class="grid gap-10 lg:grid-cols-12 lg:items-center">
        <div class="lg:col-span-7 space-y-6">
          <div class="inline-flex flex-wrap items-center gap-2 rounded-full border border-gold-500/40 bg-navy-800/80 px-3.5 py-1.5 text-xs font-medium text-gold-400">
            <i data-lucide="map-pin" class="w-3.5 h-3.5"></i>
            <span>Bukavu &amp; Goma, RDC • Rayonnement International</span>
          </div>

          <h1 class="font-serif text-4xl font-bold tracking-tight text-ivory-50 sm:text-5xl lg:text-6xl leading-tight">
            Philippe Kahayira Kabugu
          </h1>
          <p class="text-lg sm:text-xl font-medium text-gold-400">
            Artiste Plasticien, Portraitiste Hyperréaliste &amp; Concepteur en Architecture d'Intérieur
          </p>
          <p class="max-w-2xl text-sm sm:text-base leading-relaxed text-ivory-200/90">
            Fondateur de <strong class="text-ivory-50">LA KREACÍON 72</strong> (<em>Lippe / Lippe Kah / Z.KREATOR 72</em>).
            Mon travail unit la rigueur structurelle de l'architecture à la profondeur émotionnelle du portrait humain — du graphite et du fusain réalisés entièrement à la main aux grands formats engagés (jusqu'au A0).
          </p>

          <div class="flex flex-wrap gap-3 pt-2">
            <a href="#galerie" class="inline-flex items-center gap-2 rounded-xl bg-gold-500 px-5 py-3 text-sm font-semibold text-navy-950 hover:bg-gold-400 transition shadow-lg">
              <i data-lucide="image" class="w-4 h-4"></i>
              <span>Explorer la galerie &amp; ajouter mes photos</span>
            </a>
            <a href="#contact" class="inline-flex items-center gap-2 rounded-xl border border-ivory-200/30 bg-navy-800/60 px-5 py-3 text-sm font-semibold text-ivory-100 hover:bg-navy-800 transition">
              <i data-lucide="pen-tool" class="w-4 h-4"></i>
              <span>Commander un portrait</span>
            </a>
          </div>

          <div class="grid grid-cols-3 gap-4 border-t border-ivory-200/15 pt-6 max-w-lg">
            <div>
              <div class="font-serif text-2xl font-bold text-gold-400">51+</div>
              <div class="text-xs text-ivory-200/80">Œuvres d'exposition commandées (2026)</div>
            </div>
            <div>
              <div class="font-serif text-2xl font-bold text-gold-400">A5 → A0</div>
              <div class="text-xs text-ivory-200/80">Formats manuels maîtrisés</div>
            </div>
            <div>
              <div class="font-serif text-2xl font-bold text-gold-400">3</div>
              <div class="text-xs text-ivory-200/80">Langues (FR, EN, ES)</div>
            </div>
          </div>
        </div>

        <!-- Artist Portrait Placeholder -->
        <div class="lg:col-span-5">
          <div class="rounded-2xl border border-gold-500/40 bg-navy-800/70 p-4 shadow-2xl">
            <div id="artist-portrait-box" class="relative aspect-[4/5] w-full overflow-hidden rounded-xl border-2 border-dashed border-gold-500/50 bg-navy-950/60 flex flex-col items-center justify-center text-center p-6 group">
              <img id="artist-portrait-img" src="" alt="Portrait de Philippe Kahayira Kabugu" class="hidden absolute inset-0 h-full w-full object-cover" />
              <div id="artist-portrait-placeholder" class="relative z-10 flex flex-col items-center gap-3">
                <div class="flex h-14 w-14 items-center justify-center rounded-full bg-gold-500/20 text-gold-400 border border-gold-500/40">
                  <i data-lucide="camera" class="w-7 h-7"></i>
                </div>
                <div class="space-y-1">
                  <p class="text-sm font-semibold text-ivory-100">Emplacement Photo — Portrait de l'Artiste</p>
                  <p class="text-xs text-ivory-200/70">Photo officielle de Philippe Kahayira Kabugu (en atelier ou avec une œuvre)</p>
                </div>
                <label class="no-print mt-2 cursor-pointer inline-flex items-center gap-1.5 rounded-lg bg-gold-500 px-3.5 py-2 text-xs font-semibold text-navy-950 hover:bg-gold-400 transition">
                  <i data-lucide="upload" class="w-3.5 h-3.5"></i>
                  <span>Importer une photo</span>
                  <input type="file" accept="image/*" class="hidden" data-slot="artist-portrait" />
                </label>
              </div>
              <button id="artist-portrait-reset" type="button" class="no-print hidden absolute top-3 right-3 z-20 rounded-lg bg-navy-950/80 px-2.5 py-1.5 text-xs text-ivory-100 hover:bg-red-700 transition">
                Changer
              </button>
            </div>
            <div class="mt-3 flex items-center justify-between text-xs text-ivory-200/80 px-1">
              <span>Philippe Kahayira Kabugu (Lippe Kah)</span>
              <span class="text-gold-400">Né le 13 nov. 2003 • Bukavu</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- About & Artistic Philosophy -->
  <section id="apropos" class="mx-auto max-w-6xl px-4 py-14 sm:px-6">
    <div class="grid gap-10 lg:grid-cols-12">
      <div class="lg:col-span-5 space-y-4">
        <div class="text-xs font-semibold uppercase tracking-widest text-gold-600">Biographie &amp; Démarche</div>
        <h2 class="font-serif text-3xl font-bold text-navy-900">Entre précision architecturale et vérité du trait</h2>
        <div class="rounded-2xl border border-navy-900/10 bg-ivory-50 p-5 space-y-3 text-sm">
          <div class="flex items-start gap-3">
            <i data-lucide="user" class="w-4 h-4 text-gold-600 mt-0.5 shrink-0"></i>
            <div><span class="font-semibold">Identité :</span> Philippe Kahayira Kabugu (Lippe / Lippe Kah)</div>
          </div>
          <div class="flex items-start gap-3">
            <i data-lucide="award" class="w-4 h-4 text-gold-600 mt-0.5 shrink-0"></i>
            <div><span class="font-semibold">Studio &amp; Label :</span> LA KREACÍON 72 / LIPPE ART KREATOR.72 / Z.KREATOR 72</div>
          </div>
          <div class="flex items-start gap-3">
            <i data-lucide="calendar" class="w-4 h-4 text-gold-600 mt-0.5 shrink-0"></i>
            <div><span class="font-semibold">Naissance :</span> 13 novembre 2003 à Bukavu, RDC</div>
          </div>
          <div class="flex items-start gap-3">
            <i data-lucide="home" class="w-4 h-4 text-gold-600 mt-0.5 shrink-0"></i>
            <div><span class="font-semibold">Atelier &amp; Résidence :</span> Nyalukemba, Ibanda, Bukavu (Sud-Kivu, RDC) — Activités entre Bukavu et Goma</div>
          </div>
          <div class="flex items-start gap-3">
            <i data-lucide="globe" class="w-4 h-4 text-gold-600 mt-0.5 shrink-0"></i>
            <div>
              <span class="font-semibold">Portfolio Web :</span>
              <a href="https://lippekah.github.io/Kreator-Portofolio/" target="_blank" rel="noopener noreferrer" class="text-navy-800 underline hover:text-gold-600 break-all">lippekah.github.io/Kreator-Portofolio</a>
            </div>
          </div>
        </div>
      </div>

      <div class="lg:col-span-7 space-y-5 text-navy-800 leading-relaxed text-sm sm:text-base">
        <p>
          Basé à Bukavu dans l'Est de la République Démocratique du Congo, je développe une pratique artistique qui allie le dessin hyperréaliste, la caricature éditoriale engagée et la conception en architecture d'intérieur. Mon approche repose sur une exigence absolue d'authenticité : préserver la vérité du regard, les proportions anatomiques exactes et la noblesse des textures manuelles — le grain du papier Canson ou Bristol, les hachures du fusain et les nuances du graphite — sans lissage artificiel.
        </p>
        <p>
          Perfectionné en dessin et peinture auprès de l'artiste <strong>Mbenga Benjamin</strong> à Goma, je poursuis parallèlement un cursus en <strong>Architecture d'Intérieur (UBC)</strong> et en <strong>Arts Numériques (Cosmos Center)</strong>. Cette double culture nourrit mes œuvres : la géométrie et la gestion de l'espace structurent mes compositions, qu'il s'agisse d'un portrait intime au format A5 ou d'une fresque narrative de format A0/A1.
        </p>
        <div class="rounded-2xl bg-navy-900 p-6 text-ivory-100 border-l-4 border-gold-500">
          <p class="font-serif italic text-base sm:text-lg text-ivory-50">
            « Je m'inspire de la rigueur de l'architecture pour capturer l'émotion humaine et faire rayonner l'art congolais sur la scène internationale. »
          </p>
        </div>
      </div>
    </div>
  </section>

  <!-- Gallery with Photo Placeholders -->
  <section id="galerie" class="border-y border-navy-900/10 bg-ivory-50 py-14">
    <div class="mx-auto max-w-6xl px-4 sm:px-6">
      <div class="flex flex-col gap-4 sm:flex-row sm:items-end sm:justify-between mb-8">
        <div>
          <div class="text-xs font-semibold uppercase tracking-widest text-gold-600">Galerie &amp; Emplacements Photos</div>
          <h2 class="font-serif text-3xl font-bold text-navy-900 mt-1">Œuvres, Séries &amp; Projets</h2>
          <p class="text-sm text-navy-700/85 mt-1">
            Chaque cadre est prêt à accueillir vos photographies d'œuvres. Cliquez sur <strong>Importer une photo</strong> dans n'importe quel cadre pour visualiser votre portfolio complet.
          </p>
        </div>
        <div class="no-print flex items-center gap-2 text-xs text-navy-700 bg-ivory-200/70 px-3 py-2 rounded-lg">
          <i data-lucide="info" class="w-4 h-4 text-gold-600 shrink-0"></i>
          <span id="photo-counter">0 / 6 photos ajoutées</span>
        </div>
      </div>

      <!-- Category Filter Tabs -->
      <div id="gallery-filters" class="no-print flex flex-wrap gap-2 mb-8">
        <button type="button" data-filter="all" class="filter-btn rounded-full bg-navy-900 px-4 py-2 text-xs font-semibold text-ivory-100 transition">Toutes (6)</button>
        <button type="button" data-filter="haiti" class="filter-btn rounded-full border border-navy-900/20 bg-ivory-100 px-4 py-2 text-xs font-medium text-navy-800 hover:bg-ivory-200 transition">Série « HAÏTI »</button>
        <button type="button" data-filter="minerais" class="filter-btn rounded-full border border-navy-900/20 bg-ivory-100 px-4 py-2 text-xs font-medium text-navy-800 hover:bg-ivory-200 transition">Nos Minerais, Nos Vies</button>
        <button type="button" data-filter="portraits" class="filter-btn rounded-full border border-navy-900/20 bg-ivory-100 px-4 py-2 text-xs font-medium text-navy-800 hover:bg-ivory-200 transition">Portraits &amp; Commandes</button>
      </div>

      <!-- Gallery Grid -->
      <div id="gallery-grid" class="grid gap-6 sm:grid-cols-2 lg:grid-cols-3"></div>
    </div>
  </section>

  <!-- Exhibitions & Commissions -->
  <section id="expositions" class="mx-auto max-w-6xl px-4 py-14 sm:px-6">
    <div class="mb-8">
      <div class="text-xs font-semibold uppercase tracking-widest text-gold-600">Expositions &amp; Commandes Institutionnelles</div>
      <h2 class="font-serif text-3xl font-bold text-navy-900 mt-1">Parcours d'Exposition &amp; Engagements (2026)</h2>
    </div>

    <div class="grid gap-6 md:grid-cols-2">
      <!-- Project 1 -->
      <div class="rounded-2xl border border-navy-900/15 bg-ivory-50 p-6 shadow-sm flex flex-col justify-between">
        <div class="space-y-3">
          <div class="flex items-center justify-between gap-2">
            <span class="rounded-full bg-navy-900 px-3 py-1 text-xs font-semibold text-gold-400">Septembre – Octobre 2026</span>
            <span class="text-xs font-medium text-navy-700">25 Caricatures • Format A1/A2</span>
          </div>
          <h3 class="font-serif text-xl font-bold text-navy-900">« Nos Minerais, Leur Puissance, Nos Vies »</h3>
          <p class="text-xs font-semibold uppercase tracking-wide text-gold-600">Commande exclusive — La Prunelle RDC ASBL</p>
          <p class="text-sm text-navy-800 leading-relaxed">
            Série de 25 caricatures éditoriales, politiques et sociales entièrement réalisées à la main pour dénoncer le coût humain de la course mondiale aux minerais de la RDC (cobalt, coltan, or, cuivre) et promouvoir la dignité des communautés et des femmes dans les zones minières.
          </p>
        </div>
        <div class="mt-4 pt-4 border-t border-navy-900/10">
          <button type="button" id="btn-toggle-themes-minerais" class="no-print inline-flex items-center gap-1.5 text-xs font-semibold text-navy-900 hover:text-gold-600 transition">
            <i data-lucide="list" class="w-3.5 h-3.5"></i>
            <span>Voir les 25 thématiques réalisées</span>
          </button>
          <div id="themes-minerais-list" class="hidden mt-3 max-h-48 overflow-y-auto rounded-xl bg-ivory-100 p-3 text-xs text-navy-800 space-y-1 border border-navy-900/10"></div>
        </div>
      </div>

      <!-- Project 2 -->
      <div class="rounded-2xl border border-navy-900/15 bg-ivory-50 p-6 shadow-sm flex flex-col justify-between">
        <div class="space-y-3">
          <div class="flex items-center justify-between gap-2">
            <span class="rounded-full bg-navy-900 px-3 py-1 text-xs font-semibold text-gold-400">Juillet – Août 2026</span>
            <span class="text-xs font-medium text-navy-700">26 Tableaux • Fusain sur Canson</span>
          </div>
          <h3 class="font-serif text-xl font-bold text-navy-900">« 26 Couleurs de la Paix »</h3>
          <p class="text-xs font-semibold uppercase tracking-wide text-gold-600">La Prunelle RDC ASBL &amp; Collectif 2250 (ONU)</p>
          <p class="text-sm text-navy-800 leading-relaxed">
            26 tableaux originaux dessinés à la main sur papier Canson grand format à l'occasion de la Journée Internationale de la Jeunesse, symbolisant les 26 provinces de la RDC et la Résolution 2250 du Conseil de sécurité de l'ONU sur la Jeunesse, la Paix et la Sécurité.
          </p>
        </div>
        <div class="mt-4 pt-4 border-t border-navy-900/10">
          <button type="button" id="btn-toggle-themes-paix" class="no-print inline-flex items-center gap-1.5 text-xs font-semibold text-navy-900 hover:text-gold-600 transition">
            <i data-lucide="list" class="w-3.5 h-3.5"></i>
            <span>Voir les 26 tableaux thématiques</span>
          </button>
          <div id="themes-paix-list" class="hidden mt-3 max-h-48 overflow-y-auto rounded-xl bg-ivory-100 p-3 text-xs text-navy-800 space-y-1 border border-navy-900/10"></div>
        </div>
      </div>

      <!-- Project 3 -->
      <div class="rounded-2xl border border-navy-900/15 bg-ivory-50 p-6 shadow-sm space-y-3">
        <div class="flex items-center justify-between gap-2">
          <span class="rounded-full bg-ivory-200 px-3 py-1 text-xs font-semibold text-navy-900">Août – Octobre 2026</span>
          <span class="text-xs font-medium text-navy-700">NTANGO Culture • Bukavu</span>
        </div>
        <h3 class="font-serif text-xl font-bold text-navy-900">« Interpeller Demain Grands Lacs »</h3>
        <p class="text-sm text-navy-800 leading-relaxed">
          Initiative artistique et communautaire réunissant arts visuels, poésie et slam auprès des jeunes dans des établissements scolaires de Bukavu (<strong>Centre INAM</strong> et <strong>Lycée Cirezi</strong>), avec restitution publique en octobre 2026.
        </p>
      </div>

      <!-- Project 4 -->
      <div class="rounded-2xl border border-navy-900/15 bg-ivory-50 p-6 shadow-sm space-y-3">
        <div class="flex items-center justify-between gap-2">
          <span class="rounded-full bg-ivory-200 px-3 py-1 text-xs font-semibold text-navy-900">2026 — International</span>
          <span class="text-xs font-medium text-navy-700">Série « HAÏTI » &amp; Candidatures</span>
        </div>
        <h3 class="font-serif text-xl font-bold text-navy-900">Rayonnement International &amp; Série « HAÏTI »</h3>
        <p class="text-sm text-navy-800 leading-relaxed">
          Développement de la série personnelle au graphite <strong>« HAÏTI »</strong> explorant la profondeur du regard. Candidatures internationales soumises auprès du <strong>Collectif A15</strong> (Washington, exposition Nov. 2026) et du programme <strong>UCP Through the Arts</strong> (<em>Nonviolent Peaceforce</em>).
        </p>
      </div>
    </div>
  </section>

  <!-- Technical Skills, Materials & Education -->
  <section id="competences" class="border-y border-navy-900/10 bg-navy-900 text-ivory-100 py-14">
    <div class="mx-auto max-w-6xl px-4 sm:px-6">
      <div class="mb-8">
        <div class="text-xs font-semibold uppercase tracking-widest text-gold-400">Savoir-Faire &amp; Formation</div>
        <h2 class="font-serif text-3xl font-bold text-ivory-50 mt-1">Maîtrise Technique, Matériel &amp; Architecture</h2>
      </div>

      <div class="grid gap-6 md:grid-cols-3">
        <!-- Card 1 -->
        <div class="rounded-2xl border border-ivory-200/15 bg-navy-800/70 p-6 space-y-4">
          <div class="flex h-10 w-10 items-center justify-center rounded-xl bg-gold-500/20 text-gold-400">
            <i data-lucide="pencil-ruler" class="w-5 h-5"></i>
          </div>
          <h3 class="font-serif text-xl font-semibold text-ivory-50">Médiums Traditionnels</h3>
          <ul class="space-y-2 text-sm text-ivory-200/90">
            <li>• <strong>Graphite &amp; Pierre Noire :</strong> Gammes 2B, 4B, 6B, 8B, portemines (Faber-Castell, Raffiné).</li>
            <li>• <strong>Fusain &amp; Couleur :</strong> Fusain naturel, crayons haute pigmentation (Prismacolor / Faber-Castell 72 coul.).</li>
            <li>• <strong>Supports &amp; Conservation :</strong> Papier Canson grand format, Bristol haute densité (200–250 g/m²), fixatif mat, planche à dessin avec règle parallèle.</li>
            <li>• <strong>Formats :</strong> Du portrait intimiste A5 au grand format d'exposition A1 et A0.</li>
          </ul>
        </div>

        <!-- Card 2 -->
        <div class="rounded-2xl border border-ivory-200/15 bg-navy-800/70 p-6 space-y-4">
          <div class="flex h-10 w-10 items-center justify-center rounded-xl bg-gold-500/20 text-gold-400">
            <i data-lucide="compass" class="w-5 h-5"></i>
          </div>
          <h3 class="font-serif text-xl font-semibold text-ivory-50">Architecture &amp; Arts Numériques</h3>
          <ul class="space-y-2 text-sm text-ivory-200/90">
            <li>• <strong>Architecture d'Intérieur (UBC) :</strong> Conception de résidences modernes, campus universitaires, optimisation spatiale (Méthode H.O.M.E.) et diagnostic urbain (Avenue Nyofu, Nyalukemba).</li>
            <li>• <strong>Arts Numériques (Cosmos Center) :</strong> Pipeline unimérique, biophilie numérique, afrofuturisme (motifs Kuba/Mbuti).</li>
            <li>• <strong>Outils 3D &amp; BIM :</strong> SketchUp, Revit, Archicad, Rhino 3D, Nomad Sculpt, Blender, Enscape/Twinmotion.</li>
            <li>• <strong>Identité Visuelle :</strong> Conception de logos et monogrammes (LA KREACÍON 72).</li>
          </ul>
        </div>

        <!-- Card 3 -->
        <div class="rounded-2xl border border-ivory-200/15 bg-navy-800/70 p-6 space-y-4">
          <div class="flex h-10 w-10 items-center justify-center rounded-xl bg-gold-500/20 text-gold-400">
            <i data-lucide="graduation-cap" class="w-5 h-5"></i>
          </div>
          <h3 class="font-serif text-xl font-semibold text-ivory-50">Formations &amp; Langues</h3>
          <ul class="space-y-2 text-sm text-ivory-200/90">
            <li>• <strong>Ateliers de perfectionnement (Goma) :</strong> Dessin et peinture sous la direction de l'artiste <em>Mbenga Benjamin</em>.</li>
            <li>• <strong>Cursus Académique :</strong> Architecture d'Intérieur (UBC, BAC 2 — Stage d'imprégnation professionnelle, mai 2026) &amp; Arts Numériques (Cosmos Center).</li>
            <li>• <strong>Langues parlées :</strong> Français (courant), Anglais (intermédiaire, en perfectionnement), Espagnol (en apprentissage).</li>
          </ul>
        </div>
      </div>
    </div>
  </section>

  <!-- Commissions & Contact -->
  <section id="contact" class="mx-auto max-w-6xl px-4 py-14 sm:px-6">
    <div class="grid gap-10 lg:grid-cols-12">
      <div class="lg:col-span-5 space-y-5">
        <div class="text-xs font-semibold uppercase tracking-widest text-gold-600">Commandes &amp; Collaborations</div>
        <h2 class="font-serif text-3xl font-bold text-navy-900">Commander une œuvre ou collaborer</h2>
        <p class="text-sm text-navy-800 leading-relaxed">
          Disponible pour des commandes privées de portraits hyperréalistes (formats A5 à A0), des illustrations thématiques pour ONG et médias, des expositions ou des projets de design architectural.
        </p>

        <div class="space-y-3 rounded-2xl border border-navy-900/10 bg-ivory-50 p-5 text-sm">
          <a href="mailto:lippekah@gmail.com" class="flex items-center gap-3 text-navy-900 hover:text-gold-600 transition">
            <i data-lucide="mail" class="w-4 h-4 text-gold-600 shrink-0"></i>
            <span>lippekah@gmail.com</span>
          </a>
          <a href="https://wa.me/243901807250" target="_blank" rel="noopener noreferrer" class="flex items-center gap-3 text-navy-900 hover:text-gold-600 transition">
            <i data-lucide="phone" class="w-4 h-4 text-gold-600 shrink-0"></i>
            <span>+243 901 807 250 (WhatsApp &amp; Appels)</span>
          </a>
          <div class="flex items-center gap-3 text-navy-900">
            <i data-lucide="instagram" class="w-4 h-4 text-gold-600 shrink-0"></i>
            <span>Facebook / Instagram : <strong>lippe kah</strong></span>
          </div>
          <a href="https://lippekah.github.io/Kreator-Portofolio/" target="_blank" rel="noopener noreferrer" class="flex items-center gap-3 text-navy-900 hover:text-gold-600 transition">
            <i data-lucide="external-link" class="w-4 h-4 text-gold-600 shrink-0"></i>
            <span>Portfolio en ligne (GitHub Pages)</span>
          </a>
        </div>
      </div>

      <!-- Interactive Commission Builder -->
      <div class="lg:col-span-7">
        <form id="commission-form" class="rounded-2xl border border-navy-900/15 bg-ivory-50 p-6 shadow-sm space-y-4">
          <h3 class="font-serif text-xl font-bold text-navy-900">Préparer une demande de commande</h3>
          <div class="grid gap-4 sm:grid-cols-2">
            <div>
              <label for="cmd-name" class="block text-xs font-semibold text-navy-800 mb-1">Votre nom / Organisation</label>
              <input id="cmd-name" type="text" required placeholder="Ex : Marie K. / Galerie..." class="w-full rounded-xl border border-navy-900/20 bg-white px-3.5 py-2.5 text-sm focus:border-gold-500 focus:outline-none" />
            </div>
            <div>
              <label for="cmd-medium" class="block text-xs font-semibold text-navy-800 mb-1">Médium souhaité</label>
              <select id="cmd-medium" class="w-full rounded-xl border border-navy-900/20 bg-white px-3.5 py-2.5 text-sm focus:border-gold-500 focus:outline-none">
                <option value="Portrait hyperréaliste au graphite">Portrait hyperréaliste au graphite</option>
                <option value="Portrait / Tableau au fusain">Portrait / Tableau au fusain</option>
                <option value="Caricature éditoriale ou sociale (couleur/graphite)">Caricature éditoriale ou sociale</option>
                <option value="Projet d'architecture d'intérieur / 3D">Architecture d'intérieur / 3D</option>
              </select>
            </div>
            <div>
              <label for="cmd-format" class="block text-xs font-semibold text-navy-800 mb-1">Format</label>
              <select id="cmd-format" class="w-full rounded-xl border border-navy-900/20 bg-white px-3.5 py-2.5 text-sm focus:border-gold-500 focus:outline-none">
                <option value="A4 (21 x 29,7 cm)">A4 (21 × 29,7 cm)</option>
                <option value="A3 (29,7 x 42 cm)">A3 (29,7 × 42 cm)</option>
                <option value="A2 (42 x 59,4 cm)">A2 (42 × 59,4 cm)</option>
                <option value="A1 (59,4 x 84,1 cm)">A1 (59,4 × 84,1 cm)</option>
                <option value="A0 (84,1 x 118,9 cm — Grand format)">A0 (84,1 × 118,9 cm — Grand format)</option>
                <option value="A5 (14,8 x 21 cm)">A5 (14,8 × 21 cm)</option>
              </select>
            </div>
            <div>
              <label for="cmd-subjects" class="block text-xs font-semibold text-navy-800 mb-1">Nombre de sujets / planches</label>
              <input id="cmd-subjects" type="number" min="1" max="50" value="1" class="w-full rounded-xl border border-navy-900/20 bg-white px-3.5 py-2.5 text-sm focus:border-gold-500 focus:outline-none" />
            </div>
          </div>
          <div>
            <label for="cmd-notes" class="block text-xs font-semibold text-navy-800 mb-1">Précisions sur le projet</label>
            <textarea id="cmd-notes" rows="3" placeholder="Décrivez votre idée, le délai souhaité ou la ville de livraison..." class="w-full rounded-xl border border-navy-900/20 bg-white px-3.5 py-2.5 text-sm focus:border-gold-500 focus:outline-none"></textarea>
          </div>
          <div class="flex flex-wrap gap-3 pt-1">
            <button type="submit" class="inline-flex items-center gap-2 rounded-xl bg-navy-900 px-5 py-2.5 text-sm font-semibold text-ivory-100 hover:bg-navy-800 transition">
              <i data-lucide="send" class="w-4 h-4 text-gold-400"></i>
              <span>Envoyer via WhatsApp</span>
            </button>
            <button type="button" id="btn-copy-cmd" class="inline-flex items-center gap-2 rounded-xl border border-navy-900/20 bg-white px-4 py-2.5 text-sm font-medium text-navy-900 hover:bg-ivory-200 transition">
              <i data-lucide="copy" class="w-4 h-4"></i>
              <span>Copier la demande</span>
            </button>
          </div>
        </form>
      </div>
    </div>
  </section>

  <!-- Footer -->
  <footer class="border-t border-navy-900/10 bg-navy-950 text-ivory-200/80 py-8 text-center text-xs">
    <div class="mx-auto max-w-6xl px-4 flex flex-col sm:flex-row items-center justify-between gap-3">
      <div>© 2026 <strong>Philippe Kahayira Kabugu</strong> — <strong>LA KREACÍON 72</strong>. Tous droits réservés.</div>
      <div>Bukavu • Goma • République Démocratique du Congo</div>
    </div>
  </footer>

  <!-- Lightbox Modal -->
  <div id="lightbox" class="no-print fixed inset-0 z-50 hidden items-center justify-center bg-navy-950/90 p-4 backdrop-blur-sm">
    <div class="relative w-full max-w-3xl rounded-2xl bg-ivory-50 text-navy-900 shadow-2xl overflow-hidden">
      <button id="lightbox-close" type="button" aria-label="Fermer" class="absolute top-3 right-3 z-10 rounded-full bg-navy-900/80 p-2 text-ivory-100 hover:bg-navy-900 transition">
        <i data-lucide="x" class="w-5 h-5"></i>
      </button>
      <div class="grid md:grid-cols-12">
        <div class="md:col-span-7 bg-navy-950 flex items-center justify-center min-h-[280px] max-h-[70vh]">
          <img id="lightbox-img" src="" alt="" class="max-h-[70vh] w-full object-contain" />
        </div>
        <div class="md:col-span-5 p-6 flex flex-col justify-between space-y-4">
          <div class="space-y-2">
            <span id="lightbox-badge" class="inline-block rounded-full bg-navy-900 px-3 py-1 text-xs font-semibold text-gold-400"></span>
            <h3 id="lightbox-title" class="font-serif text-2xl font-bold text-navy-900"></h3>
            <p id="lightbox-meta" class="text-xs font-medium text-gold-600"></p>
            <p id="lightbox-desc" class="text-sm text-navy-800 leading-relaxed pt-2"></p>
          </div>
          <div class="text-xs text-navy-700/70 border-t border-navy-900/10 pt-3">
            Philippe Kahayira Kabugu — LA KREACÍON 72
          </div>
        </div>
      </div>
    </div>
  </div>

  <script>
    const ARTWORKS = [
      {
        id: 'haiti-1',
        category: 'haiti',
        badge: 'Série « HAÏTI »',
        title: 'Regard I — Série HAÏTI',
        medium: 'Graphite & Pierre noire sur papier',
        format: 'Format A2 / A3',
        desc: 'Exploration hyperréaliste de la profondeur du regard, des textures cutanées et du contraste lumineux.'
      },
      {
        id: 'haiti-2',
        category: 'haiti',
        badge: 'Série « HAÏTI »',
        title: 'Regard II — Série HAÏTI',
        medium: 'Graphite (2B – 8B) réalisé à la main',
        format: 'Format A2',
        desc: 'Étude expressive centrée sur la dignité, les jeux d’ombres et la précision anatomique.'
      },
      {
        id: 'minerais-1',
        category: 'minerais',
        badge: 'Nos Minerais, Nos Vies',
        title: 'Le smartphone et le sang',
        medium: 'Caricature éditoriale à la main',
        format: 'Format A1 / A2',
        desc: 'Planche n°1 : le reflet d’un écran moderne révélant le coût humain de l’extraction minière.'
      },
      {
        id: 'minerais-2',
        category: 'minerais',
        badge: 'Nos Minerais, Nos Vies',
        title: 'La femme invisible de la mine',
        medium: 'Caricature éditoriale, graphite & couleur',
        format: 'Format A1 / A2',
        desc: 'Planche n°5 : hommage à la dignité et au travail des femmes dans l’économie minière.'
      },
      {
        id: 'portrait-1',
        category: 'portraits',
        badge: 'Portrait & Commande',
        title: 'Portrait Hyperréaliste — Grand Format',
        medium: 'Graphite (Faber-Castell / Raffiné)',
        format: 'Format A1 ou A0',
        desc: 'Commande privée haut de gamme mettant en valeur le grain du papier et la fidélité des traits.'
      },
      {
        id: 'portrait-2',
        category: 'portraits',
        badge: 'Portrait & Commande',
        title: 'Portrait Expressif au Fusain & Couleur',
        medium: 'Fusain & crayons de couleur Prismacolor',
        format: 'Format A3 / A2',
        desc: 'Œuvre personnalisée combinant intensité du fusain et touches chromatiques ciblées.'
      },

    ];

    const THEMES_MINERAIS = [
      '1. Le smartphone et le sang', '2. Le minerai du sang', '3. La RDC, supermarché des puissances',
      '4. Le Congo creuse, le monde construit', '5. La femme invisible de la mine', '6. Le prix du refus',
      '7. Les femmes portent la richesse', '8. Le ventre de la terre', '9. L’éboulement annoncé',
      '10. Une vie contre un minerai', '11. L’enfant entre l’école et la mine', '12. Les minerais qui alimentent la guerre',
      '13. Le trésor des hommes armés', '14. La colombe enchaînée', '15. La mine militarisée',
      '16. Riches sous terre, pauvres à la surface', '17. La transition énergétique à deux visages', '18. Sauver la planète, oublier les hommes',
      '19. Le grand banquet', '20. La richesse qui part', '21. La maison face au bulldozer',
      '22. L’eau qui ne se boit plus', '23. La jeunesse sacrifiée', '24. Le Congo est-il à vendre ?',
      '25. Le miroir du monde'
    ];

    const THEMES_PAIX = [
      '1. Paix et Sécurité — Les jeunes bâtisseurs de paix', '2. Démocratie et Gouvernance — Ma voix compte',
      '3. Droits Humains et Inclusion — Tous égaux, tous inclus', '4. Éducation et Formation — L’école ouvre les portes de l’avenir',
      '5. Entrepreneuriat — Je crée mon avenir', '6. Justice — La justice pour tous',
      '7. Leadership et Mentorat — Inspirer pour transformer', '8. Environnement — Les gardiens de la planète',
      '9. Santé et Bien-être — Un jeune en bonne santé, une communauté forte', '10. Santé Sexuelle — Informés pour mieux choisir',
      '11. Protection de l’Enfance — Aucun enfant laissé de côté', '12. TIC — Le numérique au service du changement',
      '13. Médias — Vérifier avant de partager', '14. Culture et Patrimoine — Notre culture, notre identité',
      '15. Sport — Jouer ensemble, grandir ensemble', '16. Mobilité — Voyager avec dignité',
      '17. Prévention — Choisir le bon chemin', '18. Eau et Assainissement — L’eau, source de vie',
      '19. Agriculture — Les jeunes nourrissent l’avenir', '20. Écotourisme — Découvrir et protéger',
      '21. Innovation — Les solutions naissent des idées', '22. Coopération — Connectés au monde',
      '23. Humanitaire — Les jeunes au secours des communautés', '24. Peuples autochtones — Notre diversité, notre richesse',
      '25. Volontariat — Agir aujourd’hui pour demain', '26. Cohésion nationale — Unis dans notre diversité'
    ];

    let activeFilter = 'all';
    const uploadedPhotos = {};

    function showToast(message) {
      const toast = document.getElementById('toast');
      const msg = document.getElementById('toast-msg');
      msg.textContent = message;
      toast.classList.remove('hidden');
      clearTimeout(window.__toastTimer);
      window.__toastTimer = setTimeout(() => toast.classList.add('hidden'), 3000);
    }

    function updatePhotoCounter() {
      const count = ARTWORKS.filter(a => Boolean(uploadedPhotos[a.id])).length;
      document.getElementById('photo-counter').textContent = `${count} / ${ARTWORKS.length} photos ajoutées`;
    }

    function renderGallery() {
      const grid = document.getElementById('gallery-grid');
      const items = activeFilter === 'all' ? ARTWORKS : ARTWORKS.filter(a => a.category === activeFilter);
      grid.innerHTML = items.map(item => {
        const photoUrl = uploadedPhotos[item.id] || '';
        return `
          <article class="rounded-2xl border border-navy-900/15 bg-white overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
            <div class="relative aspect-[4/3] w-full photo-frame border-b border-navy-900/10 flex flex-col items-center justify-center p-5 text-center overflow-hidden">
              ${photoUrl
                ? `<img src="${photoUrl}" alt="${item.title}" class="absolute inset-0 h-full w-full object-cover cursor-pointer" data-preview="${item.id}" />
                   <button type="button" data-remove="${item.id}" class="no-print absolute top-2.5 right-2.5 z-10 rounded-lg bg-navy-900/80 px-2.5 py-1 text-xs font-medium text-ivory-100 hover:bg-red-700 transition">Retirer</button>`
                : `<div class="flex flex-col items-center gap-2.5">
                     <div class="flex h-11 w-11 items-center justify-center rounded-full bg-navy-900/10 text-navy-800">
                       <i data-lucide="image-plus" class="w-5 h-5"></i>
                     </div>
                     <div class="text-xs font-semibold text-navy-900">Emplacement Photo</div>
                     <div class="text-[11px] text-navy-700/75 max-w-[200px]">${item.format} • ${item.medium}</div>
                     <label class="no-print mt-1 cursor-pointer inline-flex items-center gap-1.5 rounded-lg bg-navy-900 px-3 py-1.5 text-xs font-medium text-ivory-100 hover:bg-navy-800 transition">
                       <i data-lucide="upload" class="w-3.5 h-3.5 text-gold-400"></i>
                       <span>Importer une photo</span>
                       <input type="file" accept="image/*" class="hidden" data-slot="${item.id}" />
                     </label>
                   </div>`
              }
            </div>
            <div class="p-4 flex-1 flex flex-col justify-between space-y-2">
              <div>
                <div class="flex items-center justify-between gap-2 mb-1">
                  <span class="text-[11px] font-semibold uppercase tracking-wider text-gold-600">${item.badge}</span>
                  <span class="text-[11px] text-navy-700/70">${item.format}</span>
                </div>
                <h3 class="font-serif text-lg font-bold text-navy-900 leading-snug">${item.title}</h3>
                <p class="text-xs text-navy-700/80 mt-1">${item.medium}</p>
              </div>
              <p class="text-xs text-navy-800/90 leading-relaxed pt-1">${item.desc}</p>
            </div>
          </article>
        `;
      }).join('');
      if (window.lucide) lucide.createIcons();
      updatePhotoCounter();
    }

    function handlePhotoUpload(slotId, file) {
      if (!file || !file.type.startsWith('image/')) return;
      const reader = new FileReader();
      reader.onload = (e) => {
        const dataUrl = e.target.result;
        if (slotId === 'artist-portrait') {
          const img = document.getElementById('artist-portrait-img');
          const ph = document.getElementById('artist-portrait-placeholder');
          const resetBtn = document.getElementById('artist-portrait-reset');
          img.src = dataUrl;
          img.classList.remove('hidden');
          ph.classList.add('hidden');
          resetBtn.classList.remove('hidden');
          showToast('Portrait de l’artiste importé.');
        } else {
          uploadedPhotos[slotId] = dataUrl;
          renderGallery();
          showToast('Photo ajoutée à la galerie.');
        }
      };
      reader.readAsDataURL(file);
    }

    function openLightbox(itemId) {
      const item = ARTWORKS.find(a => a.id === itemId);
      const url = uploadedPhotos[itemId];
      if (!item || !url) return;
      document.getElementById('lightbox-img').src = url;
      document.getElementById('lightbox-badge').textContent = item.badge;
      document.getElementById('lightbox-title').textContent = item.title;
      document.getElementById('lightbox-meta').textContent = `${item.medium} • ${item.format}`;
      document.getElementById('lightbox-desc').textContent = item.desc;
      const lb = document.getElementById('lightbox');
      lb.classList.remove('hidden');
      lb.classList.add('flex');
    }

    function closeLightbox() {
      const lb = document.getElementById('lightbox');
      lb.classList.add('hidden');
      lb.classList.remove('flex');
    }

    function buildCommissionText() {
      const name = document.getElementById('cmd-name').value.trim() || 'Client';
      const medium = document.getElementById('cmd-medium').value;
      const format = document.getElementById('cmd-format').value;
      const subjects = document.getElementById('cmd-subjects').value || '1';
      const notes = document.getElementById('cmd-notes').value.trim();
      return `Bonjour Philippe (LA KREACÍON 72),\nJe souhaite commander une œuvre :\n- Nom / Organisation : ${name}\n- Médium : ${medium}\n- Format : ${format}\n- Nombre de sujets/planches : ${subjects}${notes ? `\n- Précisions : ${notes}` : ''}`;
    }

    document.addEventListener('DOMContentLoaded', () => {
      document.getElementById('themes-minerais-list').innerHTML = THEMES_MINERAIS.map(t => `<div>${t}</div>`).join('');
      document.getElementById('themes-paix-list').innerHTML = THEMES_PAIX.map(t => `<div>${t}</div>`).join('');
      renderGallery();

      document.getElementById('btn-mobile-menu').addEventListener('click', () => {
        document.getElementById('mobile-menu').classList.toggle('hidden');
      });

      document.getElementById('btn-print').addEventListener('click', () => {
        window.print();
      });

      document.getElementById('gallery-filters').addEventListener('click', (e) => {
        const btn = e.target.closest('.filter-btn');
        if (!btn) return;
        activeFilter = btn.dataset.filter;
        document.querySelectorAll('.filter-btn').forEach(b => {
          const isActive = b.dataset.filter === activeFilter;
          b.className = isActive
            ? 'filter-btn rounded-full bg-navy-900 px-4 py-2 text-xs font-semibold text-ivory-100 transition'
            : 'filter-btn rounded-full border border-navy-900/20 bg-ivory-100 px-4 py-2 text-xs font-medium text-navy-800 hover:bg-ivory-200 transition';
        });
        renderGallery();
      });

      document.body.addEventListener('change', (e) => {
        if (e.target.matches('input[type="file"][data-slot]')) {
          handlePhotoUpload(e.target.dataset.slot, e.target.files[0]);
        }
      });

      document.getElementById('gallery-grid').addEventListener('click', (e) => {
        const removeBtn = e.target.closest('[data-remove]');
        if (removeBtn) {
          delete uploadedPhotos[removeBtn.dataset.remove];
          renderGallery();
          showToast('Photo retirée.');
          return;
        }
        const img = e.target.closest('[data-preview]');
        if (img) {
          openLightbox(img.dataset.preview);
        }
      });

      document.getElementById('artist-portrait-reset').addEventListener('click', () => {
        document.getElementById('artist-portrait-img').classList.add('hidden');
        document.getElementById('artist-portrait-img').src = '';
        document.getElementById('artist-portrait-placeholder').classList.remove('hidden');
        document.getElementById('artist-portrait-reset').classList.add('hidden');
        showToast('Emplacement portrait réinitialisé.');
      });

      document.getElementById('btn-toggle-themes-minerais').addEventListener('click', () => {
        document.getElementById('themes-minerais-list').classList.toggle('hidden');
      });

      document.getElementById('btn-toggle-themes-paix').addEventListener('click', () => {
        document.getElementById('themes-paix-list').classList.toggle('hidden');
      });

      document.getElementById('lightbox-close').addEventListener('click', closeLightbox);
      document.getElementById('lightbox').addEventListener('click', (e) => {
        if (e.target.id === 'lightbox') closeLightbox();
      });

      document.getElementById('commission-form').addEventListener('submit', (e) => {
        e.preventDefault();
        const text = encodeURIComponent(buildCommissionText());
        window.open(`https://wa.me/243901807250?text=${text}`, '_blank', 'noopener,noreferrer');
      });

      document.getElementById('btn-copy-cmd').addEventListener('click', () => {
        const text = buildCommissionText();
        if (navigator.clipboard && navigator.clipboard.writeText) {
          navigator.clipboard.writeText(text).then(() => showToast('Demande copiée dans le presse-papiers.'));
        } else {
          const ta = document.createElement('textarea');
          ta.value = text;
          document.body.appendChild(ta);
          ta.select();
          document.execCommand('copy');
          document.body.removeChild(ta);
          showToast('Demande copiée dans le presse-papiers.');
        }
      });
    });
  </script>
</body>
</html>
