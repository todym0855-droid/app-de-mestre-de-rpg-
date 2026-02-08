# app-de-mestre-de-rpg-
e um app que ajuda vc a se organizar para jogar suas campanhas com diversas funcionalidades
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Gerenciador de Campanha D&D</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Georgia', serif;
            background: linear-gradient(135deg, #1a1a2e 0%, #16213e 100%);
            color: #e5e5e5;
            min-height: 100vh;
            overflow-x: hidden;
        }

        /* TELA DE LOGIN */
        #loginScreen {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: linear-gradient(135deg, #1a1a2e 0%, #16213e 100%);
            display: flex;
            justify-content: center;
            align-items: center;
            z-index: 9999;
        }

        .login-container {
            background: rgba(255, 255, 255, 0.05);
            padding: 40px;
            border-radius: 20px;
            border: 3px solid #8b4513;
            box-shadow: 0 0 30px rgba(255, 215, 0, 0.3);
            max-width: 500px;
            width: 90%;
            text-align: center;
            animation: slideDown 0.8s ease-out;
        }

        @keyframes slideDown {
            from {
                opacity: 0;
                transform: translateY(-100px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .login-logo {
            font-size: 4em;
            margin-bottom: 20px;
            animation: float 3s ease-in-out infinite;
        }

        @keyframes float {
            0%, 100% {
                transform: translateY(0px);
            }
            50% {
                transform: translateY(-20px);
            }
        }

        .login-title {
            color: #ffd700;
            font-size: 2.5em;
            margin-bottom: 10px;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);
        }

        .login-subtitle {
            color: #c0c0c0;
            font-style: italic;
            margin-bottom: 30px;
            font-size: 1.1em;
        }

        .login-form {
            margin-top: 30px;
        }

        .login-input-group {
            margin-bottom: 20px;
            text-align: left;
        }

        .login-input-group label {
            display: block;
            color: #ffd700;
            margin-bottom: 8px;
            font-weight: bold;
        }

        .login-input {
            width: 100%;
            padding: 15px;
            background: rgba(0, 0, 0, 0.4);
            border: 2px solid #8b4513;
            color: #e5e5e5;
            border-radius: 10px;
            font-size: 16px;
            font-family: 'Georgia', serif;
            transition: all 0.3s;
        }

        .login-input:focus {
            outline: none;
            border-color: #ffd700;
            box-shadow: 0 0 10px rgba(255, 215, 0, 0.5);
        }

        .login-btn {
            width: 100%;
            padding: 15px;
            background: #8b4513;
            color: #ffd700;
            border: none;
            border-radius: 10px;
            font-size: 18px;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s;
            font-family: 'Georgia', serif;
            margin-top: 10px;
        }

        .login-btn:hover {
            background: #a0522d;
            transform: scale(1.05);
            box-shadow: 0 0 20px rgba(255, 215, 0, 0.4);
        }

        /* ANIMAÇÃO DE LOADING */
        #loadingScreen {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: linear-gradient(135deg, #1a1a2e 0%, #16213e 100%);
            display: none;
            justify-content: center;
            align-items: center;
            z-index: 9998;
            flex-direction: column;
        }

        .loading-logo {
            font-size: 6em;
            margin-bottom: 30px;
            animation: spin 2s linear infinite;
        }

        @keyframes spin {
            0% {
                transform: rotate(0deg);
            }
            100% {
                transform: rotate(360deg);
            }
        }

        .loading-text {
            color: #ffd700;
            font-size: 1.5em;
            margin-bottom: 20px;
            animation: pulse 1.5s ease-in-out infinite;
        }

        @keyframes pulse {
            0%, 100% {
                opacity: 1;
            }
            50% {
                opacity: 0.5;
            }
        }

        .loading-bar-container {
            width: 300px;
            height: 10px;
            background: rgba(0, 0, 0, 0.4);
            border-radius: 10px;
            overflow: hidden;
            border: 2px solid #8b4513;
        }

        .loading-bar {
            height: 100%;
            background: linear-gradient(90deg, #8b4513, #ffd700, #8b4513);
            background-size: 200% 100%;
            animation: loadingProgress 2s ease-in-out forwards, shimmer 1s linear infinite;
            width: 0%;
        }

        @keyframes loadingProgress {
            0% {
                width: 0%;
            }
            100% {
                width: 100%;
            }
        }

        @keyframes shimmer {
            0% {
                background-position: -200% 0;
            }
            100% {
                background-position: 200% 0;
            }
        }

        .loading-tips {
            margin-top: 30px;
            color: #c0c0c0;
            font-style: italic;
            font-size: 0.9em;
            max-width: 400px;
            text-align: center;
        }

        /* APP PRINCIPAL */
        #mainApp {
            display: none;
            padding: 20px;
            animation: fadeIn 0.8s ease-out;
        }

        @keyframes fadeIn {
            from {
                opacity: 0;
            }
            to {
                opacity: 1;
            }
        }

        .container {
            max-width: 1400px;
            margin: 0 auto;
        }

        header {
            text-align: center;
            margin-bottom: 30px;
            padding: 20px;
            background: rgba(255, 255, 255, 0.05);
            border-radius: 10px;
            border: 2px solid #8b4513;
        }

        h1 {
            color: #ffd700;
            font-size: 2.5em;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);
            margin-bottom: 10px;
        }

        .subtitle {
            color: #c0c0c0;
            font-style: italic;
        }

        .user-info {
            margin-top: 10px;
            padding-top: 10px;
            border-top: 1px solid #8b4513;
            color: #ffd700;
            font-size: 0.9em;
        }

        .logout-btn {
            background: #8b0000;
            color: #ffd700;
            border: none;
            padding: 8px 16px;
            border-radius: 5px;
            cursor: pointer;
            font-family: 'Georgia', serif;
            margin-left: 10px;
            transition: all 0.3s;
        }

        .logout-btn:hover {
            background: #a00000;
        }

        .backup-controls {
            display: flex;
            gap: 10px;
            justify-content: center;
            flex-wrap: wrap;
            margin-top: 15px;
            padding-top: 15px;
            border-top: 1px solid #8b4513;
        }

        .backup-btn {
            background: #228b22;
        }

        .backup-btn:hover {
            background: #2ea02e;
        }

        .restore-btn {
            background: #4169e1;
        }

        .restore-btn:hover {
            background: #5179f1;
        }

        .tabs {
            display: flex;
            gap: 10px;
            margin-bottom: 20px;
            flex-wrap: wrap;
        }

        .tab-button {
            padding: 12px 24px;
            background: rgba(139, 69, 19, 0.3);
            border: 2px solid #8b4513;
            color: #ffd700;
            cursor: pointer;
            border-radius: 5px;
            font-size: 16px;
            transition: all 0.3s;
            font-family: 'Georgia', serif;
        }

        .tab-button:hover {
            background: rgba(139, 69, 19, 0.5);
            transform: translateY(-2px);
        }

        .tab-button.active {
            background: #8b4513;
            box-shadow: 0 0 10px rgba(255, 215, 0, 0.3);
        }

        .tab-content {
            display: none;
            background: rgba(255, 255, 255, 0.05);
            padding: 25px;
            border-radius: 10px;
            border: 2px solid #8b4513;
        }

        .tab-content.active {
            display: block;
            animation: fadeIn 0.3s;
        }

        .form-group {
            margin-bottom: 15px;
        }

        label {
            display: block;
            margin-bottom: 5px;
            color: #ffd700;
            font-weight: bold;
        }

        input, textarea, select {
            width: 100%;
            padding: 10px;
            background: rgba(0, 0, 0, 0.3);
            border: 1px solid #8b4513;
            color: #e5e5e5;
            border-radius: 5px;
            font-family: 'Georgia', serif;
        }

        textarea {
            min-height: 100px;
            resize: vertical;
        }

        button {
            padding: 10px 20px;
            background: #8b4513;
            color: #ffd700;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-size: 16px;
            transition: all 0.3s;
            font-family: 'Georgia', serif;
            margin-right: 10px;
        }

        button:hover {
            background: #a0522d;
            transform: scale(1.05);
        }

        .card {
            background: rgba(0, 0, 0, 0.4);
            padding: 15px;
            margin-bottom: 15px;
            border-radius: 8px;
            border-left: 4px solid #ffd700;
        }

        .card h3 {
            color: #ffd700;
            margin-bottom: 10px;
        }

        .card p {
            margin: 5px 0;
            line-height: 1.6;
        }

        .card-actions {
            margin-top: 10px;
            display: flex;
            gap: 10px;
        }

        .card-actions button {
            padding: 5px 15px;
            font-size: 14px;
        }

        .delete-btn {
            background: #8b0000;
        }

        .delete-btn:hover {
            background: #a00000;
        }

        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 15px;
        }

        .stat-box {
            background: rgba(139, 69, 19, 0.3);
            padding: 15px;
            border-radius: 8px;
            border: 2px solid #8b4513;
            text-align: center;
        }

        .stat-number {
            font-size: 2em;
            color: #ffd700;
            font-weight: bold;
        }

        .stat-label {
            color: #c0c0c0;
            margin-top: 5px;
        }

        .session-number {
            display: inline-block;
            background: #8b4513;
            color: #ffd700;
            padding: 5px 15px;
            border-radius: 20px;
            font-weight: bold;
            margin-bottom: 10px;
        }

        .empty-state {
            text-align: center;
            padding: 40px;
            color: #888;
            font-style: italic;
        }

        .form-row {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 15px;
        }

        .dice-roller {
            background: rgba(139, 69, 19, 0.3);
            padding: 20px;
            border-radius: 10px;
            border: 2px solid #8b4513;
            margin-bottom: 20px;
        }

        .dice-buttons {
            display: flex;
            gap: 10px;
            flex-wrap: wrap;
            margin-bottom: 15px;
        }

        .dice-btn {
            flex: 1;
            min-width: 60px;
            background: rgba(255, 215, 0, 0.2);
            border: 2px solid #ffd700;
        }

        .dice-btn:hover {
            background: rgba(255, 215, 0, 0.4);
        }

        #diceResult {
            text-align: center;
            padding: 20px;
            background: rgba(0, 0, 0, 0.3);
            border-radius: 8px;
        }

        .initiative-item {
            background: rgba(0, 0, 0, 0.4);
            padding: 15px;
            margin-bottom: 10px;
            border-radius: 8px;
            border-left: 4px solid #888;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .initiative-item.active {
            border-left-color: #ffd700;
            background: rgba(255, 215, 0, 0.1);
        }

        .initiative-number {
            display: inline-block;
            background: #8b4513;
            color: #ffd700;
            padding: 5px 10px;
            border-radius: 50%;
            font-weight: bold;
            margin-right: 10px;
            min-width: 40px;
            text-align: center;
        }

        .hp-tracker {
            display: flex;
            gap: 10px;
            align-items: center;
        }

        .hp-tracker input {
            width: 80px;
        }

        #fileInput {
            display: none;
        }

        @media (max-width: 768px) {
            .form-row {
                grid-template-columns: 1fr;
            }
            
            .grid {
                grid-template-columns: 1fr;
            }

            .login-title {
                font-size: 2em;
            }

            .login-logo {
                font-size: 3em;
            }
        }
    </style>
</head>
<body>
    <!-- TELA DE LOGIN -->
    <div id="loginScreen">
        <div class="login-container">
            <div class="login-logo">⚔️🎲</div>
            <h1 class="login-title">Gerenciador de Campanha D&D</h1>
            <p class="login-subtitle">Organize sua aventura épica</p>
            
            <form class="login-form" onsubmit="login(event)">
                <div class="login-input-group">
                    <label for="loginEmail">📧 Digite seu email para começar</label>
                    <input 
                        type="email" 
                        id="loginEmail" 
                        class="login-input" 
                        placeholder="seuemail@exemplo.com"
                        required
                    >
                </div>
                
                <div class="login-input-group">
                    <label for="loginName">👤 Seu nome (opcional)</label>
                    <input 
                        type="text" 
                        id="loginName" 
                        class="login-input" 
                        placeholder="Mestre das Masmorras"
                    >
                </div>
                
                <button type="submit" class="login-btn">🎲 Iniciar Aventura</button>
            </form>
        </div>
    </div>

    <!-- TELA DE LOADING -->
    <div id="loadingScreen">
        <div class="loading-logo">⚔️</div>
        <div class="loading-text">Preparando sua campanha...</div>
        <div class="loading-bar-container">
            <div class="loading-bar"></div>
        </div>
        <div class="loading-tips" id="loadingTips">
            Carregando dados...
        </div>
    </div>

    <!-- APP PRINCIPAL -->
    <div id="mainApp">
        <div class="container">
            <header>
                <h1>⚔️ Gerenciador de Campanha D&D ⚔️</h1>
                <p class="subtitle">Organize sua aventura épica</p>
                <div class="user-info">
                    <span id="userWelcome"></span>
                    <button class="logout-btn" onclick="logout()">🚪 Sair</button>
                </div>
                <div class="backup-controls">
                    <button class="backup-btn" onclick="sendBackupEmail()">📧 Enviar Backup por Email</button>
                    <button class="backup-btn" onclick="downloadBackup()">💾 Baixar Backup</button>
                    <button class="restore-btn" onclick="document.getElementById('fileInput').click()">📂 Restaurar Backup</button>
                    <input type="file" id="fileInput" accept=".json" onchange="importBackup(event)">
                </div>
            </header>

            <div class="tabs">
                <button class="tab-button active" onclick="switchTab('overview')">📊 Visão Geral</button>
                <button class="tab-button" onclick="switchTab('sessions')">📖 Sessões</button>
                <button class="tab-button" onclick="switchTab('characters')">👥 Personagens</button>
                <button class="tab-button" onclick="switchTab('npcs')">🎭 NPCs</button>
                <button class="tab-button" onclick="switchTab('locations')">🗺️ Localizações</button>
                <button class="tab-button" onclick="switchTab('quests')">⚔️ Missões</button>
                <button class="tab-button" onclick="switchTab('notes')">📝 Anotações</button>
                <button class="tab-button" onclick="switchTab('combat')">⚔️ Combate</button>
            </div>

            <!-- VISÃO GERAL -->
            <div id="overview" class="tab-content active">
                <h2 style="color: #ffd700; margin-bottom: 20px;">Dashboard da Campanha</h2>
                
                <div class="grid">
                    <div class="stat-box">
                        <div class="stat-number" id="totalSessions">0</div>
                        <div class="stat-label">Sessões Realizadas</div>
                    </div>
                    <div class="stat-box">
                        <div class="stat-number" id="totalCharacters">0</div>
                        <div class="stat-label">Personagens</div>
                    </div>
                    <div class="stat-box">
                        <div class="stat-number" id="totalNPCs">0</div>
                        <div class="stat-label">NPCs</div>
                    </div>
                    <div class="stat-box">
                        <div class="stat-number" id="activeQuests">0</div>
                        <div class="stat-label">Missões Ativas</div>
                    </div>
                </div>

                <div style="margin-top: 30px;">
                    <h3 style="color: #ffd700; margin-bottom: 15px;">Última Sessão</h3>
                    <div id="lastSession" class="card">
                        <p class="empty-state">Nenhuma sessão registrada ainda.</p>
                    </div>
                </div>
            </div>

            <!-- SESSÕES -->
            <div id="sessions" class="tab-content">
                <h2 style="color: #ffd700; margin-bottom: 20px;">Sessões</h2>
                
                <form onsubmit="addSession(event)" style="margin-bottom: 30px;">
                    <div class="form-row">
                        <div class="form-group">
                            <label>Número da Sessão</label>
                            <input type="number" id="sessionNumber" required>
                        </div>
                        <div class="form-group">
                            <label>Data</label>
                            <input type="date" id="sessionDate" required>
                        </div>
                    </div>
                    
                    <div class="form-group">
                        <label>Título</label>
                        <input type="text" id="sessionTitle" required>
                    </div>
                    
                    <div class="form-group">
                        <label>Resumo da Sessão</label>
                        <textarea id="sessionSummary" required></textarea>
                    </div>
                    
                    <div class="form-group">
                        <label>Participantes</label>
                        <input type="text" id="sessionPlayers" placeholder="Nome dos jogadores (separados por vírgula)">
                    </div>
                    
                    <button type="submit">Adicionar Sessão</button>
                </form>

                <div id="sessionsList"></div>
            </div>

            <!-- PERSONAGENS -->
            <div id="characters" class="tab-content">
                <h2 style="color: #ffd700; margin-bottom: 20px;">Personagens dos Jogadores</h2>
                
                <form onsubmit="addCharacter(event)" style="margin-bottom: 30px;">
                    <div class="form-row">
                        <div class="form-group">
                            <label>Nome do Personagem</label>
                            <input type="text" id="charName" required>
                        </div>
                        <div class="form-group">
                            <label>Jogador</label>
                            <input type="text" id="charPlayer" required>
                        </div>
                    </div>
                    
                    <div class="form-row">
                        <div class="form-group">
                            <label>Raça</label>
                            <input type="text" id="charRace" required>
                        </div>
                        <div class="form-group">
                            <label>Classe</label>
                            <input type="text" id="charClass" required>
                        </div>
                    </div>
                    
                    <div class="form-row">
                        <div class="form-group">
                            <label>Nível</label>
                            <input type="number" id="charLevel" value="1" required>
                        </div>
                        <div class="form-group">
                            <label>Alinhamento</label>
                            <select id="charAlignment">
                                <option>Lawful Good</option>
                                <option>Neutral Good</option>
                                <option>Chaotic Good</option>
                                <option>Lawful Neutral</option>
                                <option>True Neutral</option>
                                <option>Chaotic Neutral</option>
                                <option>Lawful Evil</option>
                                <option>Neutral Evil</option>
                                <option>Chaotic Evil</option>
                            </select>
                        </div>
                    </div>
                    
                    <div class="form-group">
                        <label>Background/História</label>
                        <textarea id="charBackground"></textarea>
                    </div>
                    
                    <button type="submit">Adicionar Personagem</button>
                </form>

                <div id="charactersList"></div>
            </div>

            <!-- NPCs -->
            <div id="npcs" class="tab-content">
                <h2 style="color: #ffd700; margin-bottom: 20px;">NPCs</h2>
                
                <form onsubmit="addNPC(event)" style="margin-bottom: 30px;">
                    <div class="form-row">
                        <div class="form-group">
                            <label>Nome</label>
                            <input type="text" id="npcName" required>
                        </div>
                        <div class="form-group">
                            <label>Função/Título</label>
                            <input type="text" id="npcRole" placeholder="Ex: Comerciante, Guarda, Vilão">
                        </div>
                    </div>
                    
                    <div class="form-row">
                        <div class="form-group">
                            <label>Localização</label>
                            <input type="text" id="npcLocation">
                        </div>
                        <div class="form-group">
                            <label>Atitude</label>
                            <select id="npcAttitude">
                                <option>Amigável</option>
                                <option>Neutro</option>
                                <option>Hostil</option>
                                <option>Desconfiado</option>
                            </select>
                        </div>
                    </div>
                    
                    <div class="form-group">
                        <label>Descrição</label>
                        <textarea id="npcDescription"></textarea>
                    </div>
                    
                    <div class="form-group">
                        <label>Notas/Informações Importantes</label>
                        <textarea id="npcNotes" placeholder="Informações que os jogadores descobriram, segredos, etc."></textarea>
                    </div>
                    
                    <button type="submit">Adicionar NPC</button>
                </form>

                <div id="npcsList"></div>
            </div>

            <!-- LOCALIZAÇÕES -->
            <div id="locations" class="tab-content">
                <h2 style="color: #ffd700; margin-bottom: 20px;">Localizações</h2>
                
                <form onsubmit="addLocation(event)" style="margin-bottom: 30px;">
                    <div class="form-row">
                        <div class="form-group">
                            <label>Nome da Localização</label>
                            <input type="text" id="locName" required>
                        </div>
                        <div class="form-group">
                            <label>Tipo</label>
                            <select id="locType">
                                <option>Cidade</option>
                                <option>Vila</option>
                                <option>Masmorra</option>
                                <option>Taverna</option>
                                <option>Castelo</option>
                                <option>Floresta</option>
                                <option>Montanha</option>
                                <option>Outro</option>
                            </select>
                        </div>
                    </div>
                    
                    <div class="form-group">
                        <label>Descrição</label>
                        <textarea id="locDescription" required></textarea>
                    </div>
                    
                    <div class="form-group">
                        <label>NPCs Importantes Neste Local</label>
                        <textarea id="locNPCs" placeholder="Liste os NPCs que podem ser encontrados aqui"></textarea>
                    </div>
                    
                    <div class="form-group">
                        <label>Segredos/Informações Ocultas</label>
                        <textarea id="locSecrets"></textarea>
                    </div>
                    
                    <button type="submit">Adicionar Localização</button>
                </form>

                <div id="locationsList"></div>
            </div>

            <!-- MISSÕES -->
            <div id="quests" class="tab-content">
                <h2 style="color: #ffd700; margin-bottom: 20px;">Missões</h2>
                
                <form onsubmit="addQuest(event)" style="margin-bottom: 30px;">
                    <div class="form-row">
                        <div class="form-group">
                            <label>Título da Missão</label>
                            <input type="text" id="questTitle" required>
                        </div>
                        <div class="form-group">
                            <label>Status</label>
                            <select id="questStatus">
                                <option>Disponível</option>
                                <option>Ativa</option>
                                <option>Concluída</option>
                                <option>Falhada</option>
                            </select>
                        </div>
                    </div>
                    
                    <div class="form-row">
                        <div class="form-group">
                            <label>Quest Giver</label>
                            <input type="text" id="questGiver">
                        </div>
                        <div class="form-group">
                            <label>Localização</label>
                            <input type="text" id="questLocation">
                        </div>
                    </div>
                    
                    <div class="form-group">
                        <label>Descrição</label>
                        <textarea id="questDescription" required></textarea>
                    </div>
                    
                    <div class="form-group">
                        <label>Recompensa</label>
                        <textarea id="questReward" placeholder="Ouro, itens, experiência, etc."></textarea>
                    </div>
                    
                    <div class="form-group">
                        <label>Notas</label>
                        <textarea id="questNotes"></textarea>
                    </div>
                    
                    <button type="submit">Adicionar Missão</button>
                </form>

                <div id="questsList"></div>
            </div>

            <!-- ANOTAÇÕES -->
            <div id="notes" class="tab-content">
                <h2 style="color: #ffd700; margin-bottom: 20px;">Anotações Gerais</h2>
                
                <form onsubmit="addNote(event)" style="margin-bottom: 30px;">
                    <div class="form-group">
                        <label>Título</label>
                        <input type="text" id="noteTitle" required>
                    </div>
                    
                    <div class="form-group">
                        <label>Conteúdo</label>
                        <textarea id="noteContent" required></textarea>
                    </div>
                    
                    <button type="submit">Adicionar Anotação</button>
                </form>

                <div id="notesList"></div>
            </div>

            <!-- COMBATE -->
            <div id="combat" class="tab-content">
                <h2 style="color: #ffd700; margin-bottom: 20px;">Sistema de Combate</h2>
                
                <!-- Rolador de Dados -->
                <div class="dice-roller">
                    <h3 style="color: #ffd700; margin-bottom: 15px;">🎲 Rolador de Dados</h3>
                    <div class="dice-buttons">
                        <button class="dice-btn" onclick="rollDice(4)">d4</button>
                        <button class="dice-btn" onclick="rollDice(6)">d6</button>
                        <button class="dice-btn" onclick="rollDice(8)">d8</button>
                        <button class="dice-btn" onclick="rollDice(10)">d10</button>
                        <button class="dice-btn" onclick="rollDice(12)">d12</button>
                        <button class="dice-btn" onclick="rollDice(20)">d20</button>
                        <button class="dice-btn" onclick="rollDice(100)">d100</button>
                    </div>
                    <div id="diceResult">
                        <div style="color: #888;">Role um dado</div>
                    </div>
                </div>

                <!-- Rastreador de Iniciativa -->
                <div>
                    <h3 style="color: #ffd700; margin-bottom: 15px;">⚔️ Rastreador de Iniciativa</h3>
                    
                    <form onsubmit="addToInitiative(event)" style="margin-bottom: 20px;">
                        <div class="form-row">
                            <div class="form-group">
                                <label>Nome</label>
                                <input type="text" id="initName" required>
                            </div>
                            <div class="form-group">
                                <label>Iniciativa</label>
                                <input type="number" id="initValue" required>
                            </div>
                            <div class="form-group">
                                <label>HP Atual</label>
                                <input type="number" id="initHP" required>
                            </div>
                        </div>
                        <button type="submit">Adicionar à Iniciativa</button>
                        <button type="button" onclick="sortInitiative()">Ordenar</button>
                        <button type="button" onclick="nextTurn()">Próximo Turno</button>
                        <button type="button" class="delete-btn" onclick="clearInitiative()">Limpar Tudo</button>
                    </form>

                    <div id="initiativeList"></div>
                </div>
            </div>
        </div>
    </div>

    <script>
        // Variáveis globais
        let gameData = {
            sessions: [],
            characters: [],
            npcs: [],
            locations: [],
            quests: [],
            notes: [],
            initiative: [],
            currentTurn: 0
        };

        let currentUser = null;

        // SISTEMA DE LOGIN
        function login(event) {
            event.preventDefault();
            
            const email = document.getElementById('loginEmail').value;
            const name = document.getElementById('loginName').value || email.split('@')[0];
            
            currentUser = {
                email: email,
                name: name,
                loginDate: new Date().toISOString()
            };
            
            localStorage.setItem('dndUser', JSON.stringify(currentUser));
            
            showLoadingScreen();
        }

        function showLoadingScreen() {
            const tips = [
                "Preparando dados da campanha...",
                "Carregando personagens...",
                "Organizando localizações...",
                "Verificando missões ativas...",
                "Preparando rastreador de iniciativa...",
                "Tudo pronto! Iniciando aventura..."
            ];
            
            document.getElementById('loginScreen').style.display = 'none';
            document.getElementById('loadingScreen').style.display = 'flex';
            
            let currentTip = 0;
            const tipInterval = setInterval(() => {
                if (currentTip < tips.length) {
                    document.getElementById('loadingTips').textContent = tips[currentTip];
                    currentTip++;
                } else {
                    clearInterval(tipInterval);
                }
            }, 400);
            
            setTimeout(() => {
                document.getElementById('loadingScreen').style.display = 'none';
                document.getElementById('mainApp').style.display = 'block';
                loadData();
                updateUserWelcome();
            }, 2500);
        }

        function logout() {
            if (confirm('Tem certeza que deseja sair? Seus dados estão salvos localmente.')) {
                localStorage.removeItem('dndUser');
                location.reload();
            }
        }

        function updateUserWelcome() {
            if (currentUser) {
                document.getElementById('userWelcome').textContent = 
                    `👋 Bem-vindo, ${currentUser.name}!`;
            }
        }

        function checkLogin() {
            const stored = localStorage.getItem('dndUser');
            if (stored) {
                currentUser = JSON.parse(stored);
                document.getElementById('loginScreen').style.display = 'none';
                document.getElementById('mainApp').style.display = 'block';
                loadData();
                updateUserWelcome();
            }
        }

        // GERENCIAMENTO DE ABAS
        function switchTab(tabName) {
            const tabs = document.querySelectorAll('.tab-content');
            const buttons = document.querySelectorAll('.tab-button');
            
            tabs.forEach(tab => tab.classList.remove('active'));
            buttons.forEach(btn => btn.classList.remove('active'));
            
            document.getElementById(tabName).classList.add('active');
            event.target.classList.add('active');
        }

        // ARMAZENAMENTO LOCAL
        function saveData(key) {
            localStorage.setItem('dndCampaign_' + key, JSON.stringify(gameData[key]));
        }

        function loadData() {
            const keys = ['sessions', 'characters', 'npcs', 'locations', 'quests', 'notes', 'initiative'];
            keys.forEach(key => {
                const stored = localStorage.getItem('dndCampaign_' + key);
                if (stored) {
                    gameData[key] = JSON.parse(stored);
                }
            });
            
            const currentTurn = localStorage.getItem('dndCampaign_currentTurn');
            if (currentTurn) {
                gameData.currentTurn = parseInt(currentTurn);
            }
            
            updateAllDisplays();
        }

        // BACKUP E RESTAURAÇÃO
        function getBackupData() {
            return {
                version: '1.0',
                exportDate: new Date().toISOString(),
                user: currentUser,
                data: gameData
            };
        }

        function downloadBackup() {
            const backup = getBackupData();
            const dataStr = JSON.stringify(backup, null, 2);
            const dataBlob = new Blob([dataStr], { type: 'application/json' });
            
            const url = URL.createObjectURL(dataBlob);
            const link = document.createElement('a');
            link.href = url;
            link.download = `dnd-campaign-backup-${new Date().toISOString().split('T')[0]}.json`;
            link.click();
            
            URL.revokeObjectURL(url);
        }

        function importBackup(event) {
            const file = event.target.files[0];
            if (!file) return;
            
            const reader = new FileReader();
            reader.onload = function(e) {
                try {
                    const backup = JSON.parse(e.target.result);
                    
                    if (backup.data) {
                        if (confirm('Isso irá substituir todos os dados atuais. Continuar?')) {
                            gameData = backup.data;
                            
                            Object.keys(gameData).forEach(key => {
                                if (key !== 'currentTurn') {
                                    saveData(key);
                                }
                            });
                            localStorage.setItem('dndCampaign_currentTurn', gameData.currentTurn);
                            
                            updateAllDisplays();
                            alert('✅ Backup restaurado com sucesso!');
                        }
                    }
                } catch (error) {
                    alert('❌ Erro ao importar backup: ' + error.message);
                }
            };
            reader.readAsText(file);
            
            event.target.value = '';
        }

        function sendBackupEmail() {
            if (!currentUser) return;
            
            const backup = getBackupData();
            const backupJson = JSON.stringify(backup, null, 2);
            
            const subject = 'Backup - Campanha D&D';
            const emailBody = `
Backup da Campanha D&D
======================

Data do Backup: ${new Date(backup.exportDate).toLocaleString('pt-BR')}
Usuário: ${currentUser.name} (${currentUser.email})

ESTATÍSTICAS:
• Sessões: ${gameData.sessions.length}
• Personagens: ${gameData.characters.length}
• NPCs: ${gameData.npcs.length}
• Localizações: ${gameData.locations.length}
• Missões: ${gameData.quests.length}
• Anotações: ${gameData.notes.length}

Para restaurar, use a opção "Restaurar Backup" no app.

DADOS (JSON):
${backupJson}
            `.trim();
            
            const mailtoLink = `mailto:${currentUser.email}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(emailBody)}`;
            
            if (mailtoLink.length > 2000) {
                alert('⚠️ Os dados são muito grandes. Use "Baixar Backup" e anexe o arquivo manualmente.');
                return;
            }
            
            window.location.href = mailtoLink;
            alert('✅ Abrindo cliente de email...');
        }

        // SESSÕES
        function addSession(event) {
            event.preventDefault();
            const session = {
                id: Date.now(),
                number: parseInt(document.getElementById('sessionNumber').value),
                date: document.getElementById('sessionDate').value,
                title: document.getElementById('sessionTitle').value,
                summary: document.getElementById('sessionSummary').value,
                players: document.getElementById('sessionPlayers').value
            };
            
            gameData.sessions.unshift(session);
            saveData('sessions');
            event.target.reset();
            displaySessions();
            updateOverview();
        }

        function displaySessions() {
            const container = document.getElementById('sessionsList');
            if (gameData.sessions.length === 0) {
                container.innerHTML = '<div class="empty-state">Nenhuma sessão registrada ainda.</div>';
                return;
            }
            
            container.innerHTML = gameData.sessions.map(session => `
                <div class="card">
                    <span class="session-number">Sessão ${session.number}</span>
                    <h3>${session.title}</h3>
                    <p><strong>📅 Data:</strong> ${new Date(session.date).toLocaleDateString('pt-BR')}</p>
                    ${session.players ? `<p><strong>👥 Jogadores:</strong> ${session.players}</p>` : ''}
                    <p><strong>📝 Resumo:</strong> ${session.summary}</p>
                    <div class="card-actions">
                        <button class="delete-btn" onclick="deleteItem('sessions', ${session.id})">Deletar</button>
                    </div>
                </div>
            `).join('');
        }

        // PERSONAGENS
        function addCharacter(event) {
            event.preventDefault();
            const character = {
                id: Date.now(),
                name: document.getElementById('charName').value,
                player: document.getElementById('charPlayer').value,
                race: document.getElementById('charRace').value,
                class: document.getElementById('charClass').value,
                level: parseInt(document.getElementById('charLevel').value),
                alignment: document.getElementById('charAlignment').value,
                background: document.getElementById('charBackground').value
            };
            
            gameData.characters.push(character);
            saveData('characters');
            event.target.reset();
            displayCharacters();
            updateOverview();
        }

        function displayCharacters() {
            const container = document.getElementById('charactersList');
            if (gameData.characters.length === 0) {
                container.innerHTML = '<div class="empty-state">Nenhum personagem cadastrado ainda.</div>';
                return;
            }
            
            container.innerHTML = gameData.characters.map(char => `
                <div class="card">
                    <h3>${char.name}</h3>
                    <p><strong>🎮 Jogador:</strong> ${char.player}</p>
                    <p><strong>🧬 Raça:</strong> ${char.race} | <strong>⚔️ Classe:</strong> ${char.class}</p>
                    <p><strong>📊 Nível:</strong> ${char.level} | <strong>⚖️ Alinhamento:</strong> ${char.alignment}</p>
                    ${char.background ? `<p><strong>📖 Background:</strong> ${char.background}</p>` : ''}
                    <div class="card-actions">
                        <button class="delete-btn" onclick="deleteItem('characters', ${char.id})">Deletar</button>
                    </div>
                </div>
            `).join('');
        }

        // NPCs
        function addNPC(event) {
            event.preventDefault();
            const npc = {
                id: Date.now(),
                name: document.getElementById('npcName').value,
                role: document.getElementById('npcRole').value,
                location: document.getElementById('npcLocation').value,
                attitude: document.getElementById('npcAttitude').value,
                description: document.getElementById('npcDescription').value,
                notes: document.getElementById('npcNotes').value
            };
            
            gameData.npcs.push(npc);
            saveData('npcs');
            event.target.reset();
            displayNPCs();
            updateOverview();
        }

        function displayNPCs() {
            const container = document.getElementById('npcsList');
            if (gameData.npcs.length === 0) {
                container.innerHTML = '<div class="empty-state">Nenhum NPC cadastrado ainda.</div>';
                return;
            }
            
            const attitudeColors = {
                'Amigável': '#32cd32',
                'Neutro': '#ffd700',
                'Hostil': '#8b0000',
                'Desconfiado': '#ff8c00'
            };
            
            container.innerHTML = gameData.npcs.map(npc => `
                <div class="card" style="border-left-color: ${attitudeColors[npc.attitude]}">
                    <h3>${npc.name}</h3>
                    ${npc.role ? `<p><strong>👔 Função:</strong> ${npc.role}</p>` : ''}
                    ${npc.location ? `<p><strong>📍 Localização:</strong> ${npc.location}</p>` : ''}
                    <p><strong>😊 Atitude:</strong> ${npc.attitude}</p>
                    ${npc.description ? `<p><strong>📝 Descrição:</strong> ${npc.description}</p>` : ''}
                    ${npc.notes ? `<p><strong>📋 Notas:</strong> ${npc.notes}</p>` : ''}
                    <div class="card-actions">
                        <button class="delete-btn" onclick="deleteItem('npcs', ${npc.id})">Deletar</button>
                    </div>
                </div>
            `).join('');
        }

        // LOCALIZAÇÕES
        function addLocation(event) {
            event.preventDefault();
            const location = {
                id: Date.now(),
                name: document.getElementById('locName').value,
                type: document.getElementById('locType').value,
                description: document.getElementById('locDescription').value,
                npcs: document.getElementById('locNPCs').value,
                secrets: document.getElementById('locSecrets').value
            };
            
            gameData.locations.push(location);
            saveData('locations');
            event.target.reset();
            displayLocations();
        }

        function displayLocations() {
            const container = document.getElementById('locationsList');
            if (gameData.locations.length === 0) {
                container.innerHTML = '<div class="empty-state">Nenhuma localização cadastrada ainda.</div>';
                return;
            }
            
            container.innerHTML = gameData.locations.map(loc => `
                <div class="card">
                    <h3>${loc.name}</h3>
                    <p><strong>🏷️ Tipo:</strong> ${loc.type}</p>
                    <p><strong>📝 Descrição:</strong> ${loc.description}</p>
                    ${loc.npcs ? `<p><strong>👥 NPCs:</strong> ${loc.npcs}</p>` : ''}
                    ${loc.secrets ? `<p><strong>🔒 Segredos:</strong> ${loc.secrets}</p>` : ''}
                    <div class="card-actions">
                        <button class="delete-btn" onclick="deleteItem('locations', ${loc.id})">Deletar</button>
                    </div>
                </div>
            `).join('');
        }

        // MISSÕES
        function addQuest(event) {
            event.preventDefault();
            const quest = {
                id: Date.now(),
                title: document.getElementById('questTitle').value,
                status: document.getElementById('questStatus').value,
                giver: document.getElementById('questGiver').value,
                location: document.getElementById('questLocation').value,
                description: document.getElementById('questDescription').value,
                reward: document.getElementById('questReward').value,
                notes: document.getElementById('questNotes').value
            };
            
            gameData.quests.push(quest);
            saveData('quests');
            event.target.reset();
            displayQuests();
            updateOverview();
        }

        function displayQuests() {
            const container = document.getElementById('questsList');
            if (gameData.quests.length === 0) {
                container.innerHTML = '<div class="empty-state">Nenhuma missão cadastrada ainda.</div>';
                return;
            }
            
            const statusColors = {
                'Ativa': '#32cd32',
                'Concluída': '#4169e1',
                'Falhada': '#8b0000',
                'Disponível': '#ffd700'
            };
            
            container.innerHTML = gameData.quests.map(quest => `
                <div class="card" style="border-left-color: ${statusColors[quest.status]}">
                    <h3>${quest.title}</h3>
                    <p><strong>📊 Status:</strong> ${quest.status}</p>
                    ${quest.giver ? `<p><strong>👤 Quest Giver:</strong> ${quest.giver}</p>` : ''}
                    ${quest.location ? `<p><strong>📍 Localização:</strong> ${quest.location}</p>` : ''}
                    <p><strong>📝 Descrição:</strong> ${quest.description}</p>
                    ${quest.reward ? `<p><strong>🎁 Recompensa:</strong> ${quest.reward}</p>` : ''}
                    ${quest.notes ? `<p><strong>📋 Notas:</strong> ${quest.notes}</p>` : ''}
                    <div class="card-actions">
                        <button class="delete-btn" onclick="deleteItem('quests', ${quest.id})">Deletar</button>
                    </div>
                </div>
            `).join('');
        }

        // ANOTAÇÕES
        function addNote(event) {
            event.preventDefault();
            const note = {
                id: Date.now(),
                title: document.getElementById('noteTitle').value,
                content: document.getElementById('noteContent').value,
                date: new Date().toLocaleDateString('pt-BR')
            };
            
            gameData.notes.unshift(note);
            saveData('notes');
            event.target.reset();
            displayNotes();
        }

        function displayNotes() {
            const container = document.getElementById('notesList');
            if (gameData.notes.length === 0) {
                container.innerHTML = '<div class="empty-state">Nenhuma anotação ainda.</div>';
                return;
            }
            
            container.innerHTML = gameData.notes.map(note => `
                <div class="card">
                    <h3>${note.title}</h3>
                    <p style="font-size: 0.9em; color: #888;">📅 ${note.date}</p>
                    <p style="white-space: pre-line; margin-top: 10px;">${note.content}</p>
                    <div class="card-actions">
                        <button class="delete-btn" onclick="deleteItem('notes', ${note.id})">Deletar</button>
                    </div>
                </div>
            `).join('');
        }

        // DADOS
        function rollDice(sides) {
            const result = Math.floor(Math.random() * sides) + 1;
            const resultDiv = document.getElementById('diceResult');
            resultDiv.innerHTML = `
                <div style="color: #ffd700; font-size: 2em; font-weight: bold;">${result}</div>
                <div style="color: #888; margin-top: 5px;">d${sides}</div>
            `;
        }

        // INICIATIVA
        function addToInitiative(event) {
            event.preventDefault();
            const combatant = {
                id: Date.now(),
                name: document.getElementById('initName').value,
                initiative: parseInt(document.getElementById('initValue').value),
                hp: parseInt(document.getElementById('initHP').value),
                maxHP: parseInt(document.getElementById('initHP').value)
            };
            
            gameData.initiative.push(combatant);
            saveData('initiative');
            event.target.reset();
            sortInitiative();
        }

        function sortInitiative() {
            gameData.initiative.sort((a, b) => b.initiative - a.initiative);
            gameData.currentTurn = 0;
            saveData('initiative');
            displayInitiative();
        }

        function displayInitiative() {
            const container = document.getElementById('initiativeList');
            if (gameData.initiative.length === 0) {
                container.innerHTML = '<div class="empty-state">Nenhum combatente na iniciativa.</div>';
                return;
            }
            
            container.innerHTML = gameData.initiative.map((combatant, index) => `
                <div class="initiative-item ${index === gameData.currentTurn ? 'active' : ''}">
                    <div>
                        <span class="initiative-number">${combatant.initiative}</span>
                        <strong>${combatant.name}</strong>
                    </div>
                    <div class="hp-tracker">
                        <span>HP: ${combatant.hp}/${combatant.maxHP}</span>
                        <input type="number" value="${combatant.hp}" onchange="updateHP(${combatant.id}, this.value)">
                        <button class="delete-btn" onclick="removeFromInitiative(${combatant.id})">X</button>
                    </div>
                </div>
            `).join('');
        }

        function updateHP(id, newHP) {
            const combatant = gameData.initiative.find(c => c.id === id);
            if (combatant) {
                combatant.hp = parseInt(newHP);
                saveData('initiative');
                displayInitiative();
            }
        }

        function removeFromInitiative(id) {
            gameData.initiative = gameData.initiative.filter(c => c.id !== id);
            saveData('initiative');
            displayInitiative();
        }

        function nextTurn() {
            if (gameData.initiative.length > 0) {
                gameData.currentTurn = (gameData.currentTurn + 1) % gameData.initiative.length;
                displayInitiative();
            }
        }

        function clearInitiative() {
            if (confirm('Limpar toda a ordem de iniciativa?')) {
                gameData.initiative = [];
                gameData.currentTurn = 0;
                saveData('initiative');
                displayInitiative();
            }
        }

        // FUNÇÕES GERAIS
        function deleteItem(type, id) {
            if (confirm('Tem certeza que deseja deletar este item?')) {
                gameData[type] = gameData[type].filter(item => item.id !== id);
                saveData(type);
                updateAllDisplays();
            }
        }

        function updateOverview() {
            document.getElementById('totalSessions').textContent = gameData.sessions.length;
            document.getElementById('totalCharacters').textContent = gameData.characters.length;
            document.getElementById('totalNPCs').textContent = gameData.npcs.length;
            document.getElementById('activeQuests').textContent = 
                gameData.quests.filter(q => q.status === 'Ativa').length;
            
            const lastSessionDiv = document.getElementById('lastSession');
            if (gameData.sessions.length > 0) {
                const last = gameData.sessions[0];
                lastSessionDiv.innerHTML = `
                    <p><strong>Sessão ${last.number}:</strong> ${last.title}</p>
                    <p><strong>Data:</strong> ${new Date(last.date).toLocaleDateString('pt-BR')}</p>
                    <p>${last.summary}</p>
                `;
            }
        }

        function updateAllDisplays() {
            displaySessions();
            displayCharacters();
            displayNPCs();
            displayLocations();
            displayQuests();
            displayNotes();
            displayInitiative();
            updateOverview();
        }

        // Inicializar ao carregar
        window.addEventListener('load', checkLogin);
    </script>
</body>
</html>
