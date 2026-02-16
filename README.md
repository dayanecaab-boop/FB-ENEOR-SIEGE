<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Fiche Bâtiment - ENEOR SIÈGE (Audit Réglementaire)</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
    <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        eneor: {
                            dark: '#0B2161',
                            primary: '#0056b3',
                            secondary: '#64748b',
                            success: '#10b981',
                            warning: '#f59e0b',
                            danger: '#ef4444',
                        }
                    }
                }
            }
        }
    </script>
    <style>
        body { font-family: 'Segoe UI', sans-serif; background-color: #f8fafc; color: #1e293b; }
        .tab-btn.active { background-color: #0f172a; color: white; border-left: 4px solid #0ea5e9; }
        .card { background: white; border-radius: 12px; box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.05); border: 1px solid #e2e8f0; }
        .badge-compliance { padding: 4px 12px; border-radius: 9999px; font-weight: 700; font-size: 0.75rem; text-transform: uppercase; letter-spacing: 0.05em; }
        /* Modal Contact */
        .modal { display: none; position: fixed; z-index: 50; left: 0; top: 0; width: 100%; height: 100%; overflow: auto; background-color: rgba(0,0,0,0.5); backdrop-filter: blur(2px); }
        .modal-content { background-color: #fefefe; margin: 10% auto; padding: 25px; border: 1px solid #888; width: 450px; border-radius: 12px; box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1); }
    </style>
</head>
<body class="h-screen flex flex-col overflow-hidden">

    <header class="bg-white border-b border-slate-200 h-16 px-6 flex justify-between items-center shadow-sm z-20">
        <div class="flex items-center gap-4">
            <div class="w-10 h-10 bg-eneor-dark rounded text-white flex items-center justify-center font-bold text-xl shadow-md">E</div>
            <div>
                <h1 class="text-lg font-bold text-slate-800 tracking-tight">ENEOR SIÈGE</h1>
                <p class="text-xs text-slate-500 font-medium"><i class="fa-solid fa-location-dot text-eneor-primary mr-1"></i>54 Route de Sartrouville, 78230 LE PECQ</p>
            </div>
        </div>
        
        <div class="flex items-center gap-8">
            <div class="hidden md:block text-right">
                <p class="text-[10px] text-slate-400 uppercase font-bold tracking-wider">Surface Assujettie</p>
                <p class="font-bold text-slate-800">263 m² <span class="text-xs font-normal text-slate-400">(SUB)</span></p>
            </div>
            <div class="hidden md:block text-right border-l pl-8 border-slate-100">
                <p class="text-[10px] text-slate-400 uppercase font-bold tracking-wider">Référent</p>
                <button onclick="document.getElementById('contactModal').style.display='block'" class="text-sm font-bold text-eneor-primary hover:text-blue-700 transition flex items-center gap-2">
                    <i class="fa-solid fa-user-circle"></i> V. LEGUIVLOUT
                </button>
            </div>
        </div>
    </header>

    <div id="contactModal" class="modal">
        <div class="modal-content relative animate-fade">
            <span onclick="document.getElementById('contactModal').style.display='none'" class="absolute top-4 right-5 text-xl cursor-pointer text-slate-400 hover:text-slate-600 transition">&times;</span>
            <div class="text-center mb-6">
                <div class="w-16 h-16 bg-slate-100 rounded-full flex items-center justify-center mx-auto mb-3 text-slate-400 text-2xl"><i class="fa-solid fa-user"></i></div>
                <h3 class="font-bold text-xl text-slate-800">Vincent LEGUIVLOUT</h3>
                <p class="text-sm text-eneor-primary font-medium">Groupe Acorus</p>
            </div>
            <div class="space-y-3">
                <a href="mailto:Vincent.leguivlout@groupe-acorus.fr" class="flex items-center gap-3 p-3 rounded-lg bg-slate-50 hover:bg-blue-50 transition group border border-slate-100">
                    <div class="w-8 h-8 rounded bg-white flex items-center justify-center text-blue-500 shadow-sm"><i class="fa-solid fa-envelope"></i></div>
                    <span class="text-sm font-medium text-slate-600 group-hover:text-blue-700">Vincent.leguivlout@groupe-acorus.fr</span>
                </a>
                <div class="flex items-center gap-3 p-3 rounded-lg bg-slate-50 border border-slate-100">
                    <div class="w-8 h-8 rounded bg-white flex items-center justify-center text-green-500 shadow-sm"><i class="fa-solid fa-phone"></i></div>
                    <span class="text-sm font-medium text-slate-600">06 18 78 26 86</span>
                </div>
            </div>
        </div>
    </div>

    <div class="flex flex-1 overflow-hidden">
        
        <nav class="w-64 bg-slate-900 text-slate-400 flex flex-col py-6">
            <p class="px-6 text-[10px] font-bold uppercase tracking-widest mb-4 opacity-50">Tableau de bord</p>
            
            <button onclick="showTab('dashboard')" class="tab-link active w-full text-left py-3 px-6 text-sm font-medium hover:bg-slate-800 hover:text-white transition flex items-center gap-3 border-l-4 border-transparent" id="btn-dashboard">
                <i class="fa-solid fa-gauge-high w-4"></i> Synthèse 2025
            </button>
            <button onclick="showTab('decret')" class="tab-link w-full text-left py-3 px-6 text-sm font-medium hover:bg-slate-800 hover:text-white transition flex items-center gap-3 border-l-4 border-transparent" id="btn-decret">
                <i class="fa-solid fa-scale-balanced w-4"></i> Décret Tertiaire
            </button>
            <button onclick="showTab('actions')" class="tab-link w-full text-left py-3 px-6 text-sm font-medium hover:bg-slate-800 hover:text-white transition flex items-center gap-3 border-l-4 border-transparent" id="btn-actions">
                <i class="fa-solid fa-clipboard-list w-4"></i> Plan d'Actions
            </button>
            <button onclick="showTab('map')" class="tab-link w-full text-left py-3 px-6 text-sm font-medium hover:bg-slate-800 hover:text-white transition flex items-center gap-3 border-l-4 border-transparent" id="btn-map">
                <i class="fa-solid fa-map-location-dot w-4"></i> Localisation
            </button>

            <div class="mt-auto px-6">
                <div class="bg-slate-800 rounded-lg p-4 border border-slate-700">
                    <p class="text-xs text-slate-300 font-bold mb-1">Audit Énergétique</p>
                    <div class="flex items-center gap-2 mt-2">
                        <div class="h-2 w-2 rounded-full bg-green-500 animate-pulse"></div>
                        <p class="text-[10px]">Données validées</p>
                    </div>
                </div>
            </div>
        </nav>

        <main class="flex-1 bg-slate-50 p-8 overflow-y-auto relative">
            
            <div id="dashboard" class="tab-content block">
                <div class="flex justify-between items-end mb-6">
                    <h2 class="text-2xl font-bold text-slate-800">Performance 2025</h2>
                    <span class="text-xs bg-white border px-3 py-1 rounded text-slate-500">Mise à jour : Février 2026</span>
                </div>
                
                <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mb-8">
                    <div class="card p-6 border-t-4 border-green-500">
                        <p class="text-xs font-bold text-slate-400 uppercase mb-2">Conso. Réelle 2025</p>
                        <div class="flex justify-between items-center">
                            <h3 class="text-3xl font-bold text-slate-800">9 094 <span class="text-sm font-normal text-slate-400">kWh</span></h3>
                            <span class="bg-green-100 text-green-700 text-xs font-bold px-2 py-1 rounded">-67% vs 2018</span>
                        </div>
                        <p class="text-sm text-slate-500 mt-2">Ratio: <strong>34.6 kWh/m²</strong></p>
                    </div>

                    <div class="card p-6 border-t-4 border-blue-500">
                        <p class="text-xs font-bold text-slate-400 uppercase mb-2">Budget Énergie</p>
                        <div class="flex justify-between items-center">
                            <h3 class="text-3xl font-bold text-slate-800">~3 000 <span class="text-sm font-normal text-slate-400">€</span></h3>
                            <span class="text-xs font-medium text-slate-400">Est. annuel</span>
                        </div>
                        <p class="text-sm text-slate-500 mt-2">Prix unitaire: <strong>0.33 €/kWh</strong></p>
                    </div>

                    <div class="card p-6 border-t-4 border-slate-500">
                        <p class="text-xs font-bold text-slate-400 uppercase mb-2">Intensité Usage</p>
                        <div class="flex justify-between items-center">
                            <h3 class="text-3xl font-bold text-slate-800">17 <span class="text-sm font-normal text-slate-400">FTE</span></h3>
                            <span class="bg-slate-100 text-slate-600 text-xs font-bold px-2 py-1 rounded">Normal</span>
                        </div>
                        <p class="text-sm text-slate-500 mt-2">Amplitude: <strong>11h / jour</strong></p>
                    </div>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
                    <div class="card p-6">
                        <h4 class="font-bold text-slate-700 mb-4 text-sm uppercase">Répartition Estimée (kWh)</h4>
                        <div class="h-64 flex justify-center">
                            <canvas id="usageChart"></canvas>
                        </div>
                    </div>
                    <div class="card p-6">
                        <h4 class="font-bold text-slate-700 mb-4 text-sm uppercase">Fiche Technique</h4>
                        <table class="w-full text-sm text-left">
                            <tbody class="divide-y divide-slate-100">
                                <tr><td class="py-3 text-slate-500">Chauffage</td><td class="py-3 font-medium">PAC Électrique + Appoint Elec</td></tr>
                                <tr><td class="py-3 text-slate-500">Refroidissement</td><td class="py-3 font-medium">Groupe Froid Split</td></tr>
                                <tr><td class="py-3 text-slate-500">Ventilation</td><td class="py-3 font-medium">CTA Double Flux</td></tr>
                                <tr><td class="py-3 text-slate-500">ECS</td><td class="py-3 font-medium">Cumulus électrique</td></tr>
                                <tr><td class="py-3 text-slate-500">Bâti</td><td class="py-3 font-medium">Structure Béton / Double Vitrage</td></tr>
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>

            <div id="decret" class="tab-content hidden">
                <div class="flex items-center justify-between mb-8">
                    <h2 class="text-2xl font-bold text-slate-800">Conformité Réglementaire</h2>
                    <div class="flex gap-2">
                        <div class="flex items-center gap-2 bg-white border border-slate-200 px-3 py-1.5 rounded-lg shadow-sm">
                            <span class="text-xs font-bold text-slate-500 uppercase">Assujetti DEET</span>
                            <span class="badge-compliance bg-green-100 text-green-700 border border-green-200">OUI</span>
                        </div>
                        <div class="flex items-center gap-2 bg-white border border-slate-200 px-3 py-1.5 rounded-lg shadow-sm">
                            <span class="text-xs font-bold text-slate-500 uppercase">Assujetti BACS</span>
                            <span class="badge-compliance bg-blue-100 text-blue-700 border border-blue-200">OUI</span>
                        </div>
                    </div>
                </div>

                <div class="card overflow-hidden mb-6">
                    <div class="bg-slate-50 px-6 py-4 border-b border-slate-100 flex justify-between items-center">
                        <h3 class="font-bold text-slate-700 flex items-center gap-2">
                            <i class="fa-solid fa-file-contract text-eneor-primary"></i>
                            Décret Tertiaire (Eco-Energie Tertiaire)
                        </h3>
                        <span class="text-xs font-mono text-slate-400">ID OPERAT: EN-78230-01</span>
                    </div>
                    
                    <div class="p-6 grid grid-cols-1 md:grid-cols-3 gap-8">
                        <div class="text-center relative">
                            <p class="text-xs font-bold text-slate-400 uppercase mb-2">Année de Référence</p>
                            <div class="inline-block bg-slate-100 rounded-lg px-4 py-2 mb-2">
                                <span class="font-bold text-slate-700 text-lg">2018</span>
                            </div>
                            <p class="text-3xl font-bold text-slate-800">104.4</p>
                            <p class="text-xs text-slate-500">kWh/m²/an</p>
                            <div class="mt-4 border-t pt-2">
                                <p class="text-xs text-slate-400">Conso: 27 448 kWh</p>
                            </div>
                            <div class="hidden md:block absolute top-1/2 -right-4 text-slate-300"><i class="fa-solid fa-chevron-right"></i></div>
                        </div>

                        <div class="text-center relative">
                            <p class="text-xs font-bold text-eneor-primary uppercase mb-2">Objectif 2030</p>
                            <div class="inline-block bg-blue-50 border border-blue-100 rounded-lg px-4 py-2 mb-2">
                                <span class="font-bold text-blue-700 text-lg">Cabs</span>
                            </div>
                            <p class="text-3xl font-bold text-blue-600">67</p>
                            <p class="text-xs text-blue-400">kWh/m²/an</p>
                            <div class="mt-4 border-t border-blue-100 pt-2">
                                <p class="text-[10px] text-blue-400 uppercase font-bold">Valeur Absolue</p>
                                <p class="text-xs text-slate-500">Seuil "Bureaux - Zone H1"</p>
                            </div>
                             <div class="hidden md:block absolute top-1/2 -right-4 text-slate-300"><i class="fa-solid fa-chevron-right"></i></div>
                        </div>

                        <div class="text-center">
                            <p class="text-xs font-bold text-green-600 uppercase mb-2">Situation 2025</p>
                            <div class="inline-block bg-green-50 border border-green-100 rounded-lg px-4 py-2 mb-2">
                                <span class="font-bold text-green-700 text-lg">Réalisé</span>
                            </div>
                            <p class="text-3xl font-bold text-green-600">34.6</p>
                            <p class="text-xs text-green-500">kWh/m²/an</p>
                            <div class="mt-4 border-t border-green-100 pt-2">
                                <span class="badge-compliance bg-green-500 text-white">Objectif Atteint</span>
                            </div>
                        </div>
                    </div>

                    <div class="px-8 pb-8">
                        <div class="relative pt-6">
                            <div class="flex mb-2 items-center justify-between text-xs font-bold text-slate-500 uppercase">
                                <span>0</span>
                                <span class="text-green-600 pl-8">Actuel (34.6)</span>
                                <span class="text-blue-600">Cible 2030 (67)</span>
                                <span>Réf 2018 (104)</span>
                            </div>
                            <div class="overflow-hidden h-4 mb-4 text-xs flex rounded bg-slate-200 relative">
                                <div style="width: 64%" class="shadow-none flex flex-col text-center whitespace-nowrap text-white justify-center bg-green-200"></div>
                                <div class="absolute top-0 bottom-0 w-1 bg-green-600 z-20" style="left: 33%"></div>
                                <div class="absolute top-0 bottom-0 w-1 bg-blue-500 z-10 border-l border-white border-dashed" style="left: 64%"></div>
                            </div>
                            <p class="text-sm text-slate-600 bg-slate-100 p-3 rounded border border-slate-200">
                                <i class="fa-solid fa-check-circle text-green-500 mr-2"></i>
                                <strong>Analyse :</strong> Le bâtiment est en avance sur la réglementation. La consommation actuelle est inférieure au seuil valeur absolue 2030 (Cabs).
                            </p>
                        </div>
                    </div>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                    <div class="card p-6 border-l-4 border-blue-500">
                        <div class="flex justify-between items-start mb-4">
                            <h3 class="font-bold text-slate-700">Décret BACS</h3>
                            <span class="badge-compliance bg-blue-100 text-blue-700">Soumis</span>
                        </div>
                        <p class="text-sm text-slate-600 mb-4 text-justify">
                            Obligation d'équiper le bâtiment d'un système d'automatisation et de contrôle (GTB) d'ici le 1er janvier 2025 (pour les systèmes > 290kW) ou 2027 (pour > 70kW).
                        </p>
                        <ul class="text-sm space-y-2">
                            <li class="flex items-center gap-2">
                                <i class="fa-solid fa-check text-green-500"></i>
                                <span>Classe GTB requise : <strong>C</strong> (min)</span>
                            </li>
                            <li class="flex items-center gap-2">
                                <i class="fa-solid fa-triangle-exclamation text-orange-500"></i>
                                <span>État actuel : <strong>Non équipé</strong></span>
                            </li>
                        </ul>
                    </div>

                     <div class="card p-6 bg-slate-800 text-white">
                        <h3 class="font-bold mb-4 flex items-center gap-2"><i class="fa-solid fa-bullseye text-eneor-primary"></i> Stratégie Conseillée</h3>
                        <p class="text-sm text-slate-300 mb-4">
                            Bien que la performance énergétique soit excellente, la conformité BACS nécessite l'installation d'une régulation connectée.
                        </p>
                        <button onclick="showTab('actions')" class="w-full bg-eneor-primary hover:bg-blue-600 text-white font-bold py-2 px-4 rounded transition text-sm">
                            Voir Action : Régulation
                        </button>
                    </div>
                </div>
            </div>

            <div id="actions" class="tab-content hidden">
                <h2 class="text-2xl font-bold text-slate-800 mb-6">Plan d'Actions Prioritaire</h2>

                <div class="card p-0 mb-6 hover:shadow-md transition">
                    <div class="p-6 flex flex-col md:flex-row gap-6">
                        <div class="flex-none md:w-16 flex flex-col items-center">
                            <div class="w-10 h-10 rounded-full bg-red-100 text-red-600 flex items-center justify-center font-bold">1</div>
                            <div class="h-full w-0.5 bg-slate-100 my-2"></div>
                        </div>
                        <div class="flex-1">
                            <div class="flex justify-between items-start mb-2">
                                <h3 class="text-lg font-bold text-slate-800">Sous-comptage Règlementaire (CVC)</h3>
                                <span class="text-xs font-bold bg-slate-100 px-2 py-1 rounded text-slate-500">TECHNIQUE</span>
                            </div>
                            <p class="text-sm text-slate-600 mb-4">
                                Pour respecter les exigences de suivi et maintenir la performance, il est impératif de séparer les comptages CVC (Chauffage/Clim) des autres usages (Eclairage/PC).
                            </p>
                            <div class="flex gap-4 text-sm font-medium text-slate-500">
                                <span><i class="fa-solid fa-euro-sign mr-1"></i> Invest: Moyen</span>
                                <span><i class="fa-solid fa-clock mr-1"></i> 2026</span>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="card p-0 mb-6 hover:shadow-md transition">
                    <div class="p-6 flex flex-col md:flex-row gap-6">
                        <div class="flex-none md:w-16 flex flex-col items-center">
                            <div class="w-10 h-10 rounded-full bg-orange-100 text-orange-600 flex items-center justify-center font-bold">2</div>
                            <div class="h-full w-0.5 bg-slate-100 my-2"></div>
                        </div>
                        <div class="flex-1">
                            <div class="flex justify-between items-start mb-2">
                                <h3 class="text-lg font-bold text-slate-800">Mise en conformité BACS (Régulation)</h3>
                                <span class="text-xs font-bold bg-blue-100 text-blue-800 px-2 py-1 rounded">RÉGLEMENTAIRE</span>
                            </div>
                            <p class="text-sm text-slate-600 mb-4">
                                Installation d'horloges connectées et de têtes thermostatiques pilotables pour assurer la conformité au décret BACS (et éviter les dérives nocturnes).
                            </p>
                            <div class="flex gap-4 text-sm font-medium text-slate-500">
                                <span><i class="fa-solid fa-euro-sign mr-1"></i> Invest: Faible</span>
                                <span class="text-green-600"><i class="fa-solid fa-arrow-trend-up mr-1"></i> ROI < 1 an</span>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="card p-0 mb-6 hover:shadow-md transition">
                    <div class="p-6 flex flex-col md:flex-row gap-6">
                        <div class="flex-none md:w-16 flex flex-col items-center">
                            <div class="w-10 h-10 rounded-full bg-green-100 text-green-600 flex items-center justify-center font-bold">3</div>
                        </div>
                        <div class="flex-1">
                            <div class="flex justify-between items-start mb-2">
                                <h3 class="text-lg font-bold text-slate-800">Optimisation Contrat Énergie</h3>
                                <span class="text-xs font-bold bg-green-100 text-green-800 px-2 py-1 rounded">FINANCIER</span>
                            </div>
                            <p class="text-sm text-slate-600 mb-4">
                                Le prix unitaire actuel (0.33€/kWh) est optimisable. Consultation fournisseurs pour viser ~0.22-0.25€/kWh.
                            </p>
                            <div class="flex gap-4 text-sm font-medium text-slate-500">
                                <span><i class="fa-solid fa-euro-sign mr-1"></i> Invest: Nul</span>
                                <span class="text-green-600"><i class="fa-solid fa-bolt mr-1"></i> Gain Immédiat</span>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <div id="map" class="tab-content hidden h-[600px] rounded-xl border border-slate-200 shadow-sm relative z-10"></div>

        </main>
    </div>

    <script>
        // TABS LOGIC
        function showTab(tabId) {
            // Hide all tabs
            document.querySelectorAll('.tab-content').forEach(el => el.classList.add('hidden'));
            // Reset nav buttons
            document.querySelectorAll('.tab-link').forEach(el => {
                el.classList.remove('active', 'bg-slate-800', 'text-white', 'border-l-4', 'border-eneor-primary');
                el.classList.add('text-slate-400', 'hover:bg-slate-800', 'hover:text-white', 'border-transparent');
            });
            
            // Show target tab
            document.getElementById(tabId).classList.remove('hidden');
            
            // Activate button
            const activeBtn = document.getElementById('btn-' + tabId);
            activeBtn.classList.remove('text-slate-400', 'border-transparent');
            activeBtn.classList.add('bg-slate-800', 'text-white', 'border-l-4', 'border-eneor-primary');

            // Fix Map resize issue
            if(tabId === 'map') {
                setTimeout(() => { map.invalidateSize(); }, 200);
            }
        }

        // MAP INIT (LE PECQ)
        var map = L.map('map').setView([48.8955, 2.1150], 15);
        L.tileLayer('https://{s}.basemaps.cartocdn.com/rastertiles/voyager/{z}/{x}/{y}{r}.png', {
            attribution: '&copy; OpenStreetMap contributors',
            maxZoom: 19
        }).addTo(map);
        
        var customIcon = L.divIcon({
            className: 'custom-div-icon',
            html: "<div style='background-color:#0056b3; width:30px; height:30px; border-radius:50%; border:2px solid white; box-shadow:0 2px 5px rgba(0,0,0,0.3);'></div>",
            iconSize: [30, 30],
            iconAnchor: [15, 15]
        });

        L.marker([48.8955, 2.1150], {icon: customIcon}).addTo(map)
            .bindPopup('<div class="text-center p-2"><h3 class="font-bold text-eneor-primary">ENEOR SIÈGE</h3><p class="text-xs">Audit 2026</p></div>')
            .openPopup();

        // CHART CONFIG
        const ctx = document.getElementById('usageChart').getContext('2d');
        new Chart(ctx, {
            type: 'doughnut',
            data: {
                labels: ['CVC (Chaud/Froid)', 'Éclairage', 'ECS', 'Bureautique'],
                datasets: [{
                    data: [55, 20, 5, 20],
                    backgroundColor: ['#0056b3', '#f59e0b', '#ef4444', '#94a3b8'],
                    borderWidth: 2,
                    borderColor: '#ffffff'
                }]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                plugins: {
                    legend: { position: 'bottom', labels: { usePointStyle: true, boxWidth: 8 } }
                },
                cutout: '70%'
            }
        });
    </script>
</body>
</html>
