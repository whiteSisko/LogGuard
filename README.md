<div class="header">
    <h1 class="text-3xl font-bold mb-4 text-gray-800">🛡️ LogGuard : Solution SIEM Open Source pour PME</h1>
</div>

<!-- Objectif Principal -->
  <div class="section mb-6">
        <h2 class="text-2xl">💡 Objectif Principal</h2>
        <p>Déployer un SIEM open source (Wazuh + ELK) adapté aux PME pour centraliser les logs, détecter les incidents et alerter l'administrateur.</p>
    </div>

    <!-- Architecture Technique -->
  <div class="section mb-6">
    <h2 class="text-2xl">⚙️ Architecture Technique (Wazuh + ELK Stack)</h2>

  <h3 class="text-xl font-semibold mt-4">🛠️ Composants</h3>
        <table>
            <thead>
                <tr>
                    <th>Composant</th>
                    <th>Rôle Clé</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td>Wazuh Manager</td>
                    <td>Détection d'intrusion (HIDS), analyse et corrélation.</td>
                </tr>
                <tr>
                    <td>ELK Stack</td>
                    <td>Stockage (Elasticsearch), Ingestion (Logstash), Visualisation (Kibana).</td>
                </tr>
            </tbody>
        </table>

  <h3 class="text-xl font-semibold mt-4">📥 Sources de Logs</h3>
        <ul class="list-disc ml-6">
            <li>✅ **Serveur Linux** : Authentification SSH.</li>
            <li>✅ **Pare-feu (Firewall)** : Journaux de `pfSense` (ou équivalent).</li>
            <li>✅ **Poste Windows** : Journaux système et événements de sécurité.</li>
        </ul>

  <h3 class="text-xl font-semibold mt-4">🔒 Sécurité</h3>
        <ul class="list-disc ml-6">
            <li>Transmission des logs **chiffrée**.</li>
            <li>Agents avec **authentification sécurisée**.</li>
            <li>Règles de détection (Brute-force, élévation de privilèges).</li>
        </ul>
    </div>
    
    <!-- Fonctionnalités Clés -->
  <div class="section mb-6">
        <h2 class="text-2xl">✨ Fonctionnalités Clés du Produit</h2>
        <ol class="list-decimal ml-6">
            <li>Collecte Multi-Sources (Linux, Windows, Firewall).</li>
            <li>Détection d'Incidents : Brute-force, port scanning, élévation de privilèges.</li>
            <li>Tableaux de bord (Kibana) pour le suivi des connexions suspectes et des changements critiques.</li>
            <li>Alertes en Temps Réel (email, Discord, ou Slack).</li>
            <li>Documentation Claire : Guide d'installation pour PME.</li>
        </ol>
    </div>
    
    <!-- Planning -->
  <div class="section mb-6">
        <h2 class="text-2xl">🗓️ Planning (2025-2026)</h2>
        <table>
            <thead>
                <tr>
                    <th>Période</th>
                    <th>Phase</th>
                    <th>Objectifs Clés</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td>T1 (Sep-Oct 2025)</td>
                    <td>Cadrage & Base</td>
                    <td>Installation minimale Wazuh + ELK. Premiers logs.</td>
                </tr>
                <tr>
                    <td>T2 (Jan-Mai 2026)</td>
                    <td>Développement Bêta</td>
                    <td>Intégration multi-sources. Détection brute-force. Premier dashboard.</td>
                </tr>
                <tr>
                    <td>T3 (Juin-Juil 2026)</td>
                    <td>Finalisation & Soutenance</td>
                    <td>Démonstration en direct (attaque → détection + alerte).</td>
                </tr>
            </tbody>
        </table>

  <h3 class="text-xl font-semibold mt-4">🧑‍💻 Rôle</h3>
        <ul class="list-disc ml-6">
            <li>Chef de projet / Développeur</li>
        </ul>
        <!-- La ligne contenant le nom a été retirée -->

  <h3 class="text-xl font-semibold mt-4">🤝 Outils</h3>
        <ul class="list-disc ml-6">
            <li>**Gestion des Tâches** : <a href="https://trello.com" class="text-blue-600 hover:underline">Trello</a> (Kanban).</li>
            <li>**Code & Documentation** : <a href="https://github.com/whiteSisko/LogGuard/" class="text-blue-600 hover:underline">GitHub/GitLab</a>.</li>
            <li>**Communication** : Discord / Git.</li>
        </ul>
    </div>

<div class="footer pt-4 mt-6 border-t border-gray-300 text-center text-sm text-gray-500">
        <p>📝 Ce projet est distribué sous la licence [MIT].</p>
    </div>
