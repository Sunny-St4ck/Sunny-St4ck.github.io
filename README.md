    <!DOCTYPE html>

    <html lang="pt-BR">

    <head>
    
    <meta charset="UTF-8">
    
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
   
    <title> UBS - Classificação de Dados (Drag & Drop)</title>
    <style>
        /* Regras Obrigatórias e Resets */
        * {
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            -webkit-tap-highlight-color: transparent;
        }

        body {
            height: 100dvh;
            margin: 0;
            overflow: hidden;
            -webkit-user-select: none;
            user-select: none;
            background-color: #eef2f5;
            display: flex;
            flex-direction: column;
            color: #333;
        }

        /* Botão de Saída */
        #btn-exit {
            position: absolute;
            top: 10px;
            left: 10px;
            z-index: 100;
            padding: 8px 15px;
            background: #ff4d4d;
            color: white;
            border: none;
            border-radius: 6px;
            cursor: pointer;
            font-weight: bold;
            font-size: 14px;
            box-shadow: 0 2px 4px rgba(0,0,0,0.2);
            transition: background 0.2s;
        }
        #btn-exit:hover { background: #e60000; }

        /* Telas */
        .screen {
            display: none;
            flex-direction: column;
            width: 100%;
            height: 100%;
            padding: 20px;
        }
        .screen.active {
            display: flex;
        }

        /* Tela de Introdução */
        #intro-screen {
            align-items: center;
            justify-content: center;
            background: linear-gradient(135deg, #005c97, #363795);
        }
        .card {
            background: white;
            padding: 30px;
            border-radius: 12px;
            max-width: 500px;
            text-align: center;
            box-shadow: 0 10px 25px rgba(0,0,0,0.3);
        }
        .card h1 { margin-top: 0; color: #005c97; }
        .card button {
            margin-top: 20px;
            padding: 12px 25px;
            font-size: 18px;
            background: #28a745;
            color: white;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            font-weight: bold;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
        }

        /* Tela do Jogo */
        .game-header {
            text-align: center;
            margin-bottom: 10px;
            margin-top: 35px;
        }
        .game-header h2 { margin: 0; color: #005c97; }
        .game-header p { margin: 5px 0 0 0; color: #555; }

        .board {
            display: flex;
            flex-direction: column;
            flex: 1;
            gap: 15px;
            overflow: hidden;
            padding: 5px;
        }

        .zone {
            flex: 1;
            background: white;
            border-radius: 10px;
            padding: 10px;
            display: flex;
            flex-direction: column;
            box-shadow: 0 2px 5px rgba(0,0,0,0.05);
            border: 2px dashed #ccc;
            transition: background-color 0.2s;
        }
        #zone-common { border-color: #72c082; background: #f4fbf5; }
        #zone-protected { border-color: #ff8b8b; background: #fff5f5; }
        #zone-pool { border-color: #005c97; background: #f0f7ff; }

        /* Efeito ao arrastar por cima da zona */
        .zone.drag-over {
            background-color: #e0e0e0;
            border-style: solid;
        }

        .zone h3 {
            margin: 0 0 10px 0;
            font-size: 16px;
            text-align: center;
            pointer-events: none;
        }

        .items-container {
            flex: 1;
            overflow-y: auto;
            display: flex;
            flex-direction: column;
            gap: 8px;
            padding-right: 5px;
            min-height: 50px;
        }

        .items-container::-webkit-scrollbar { width: 6px; }
        .items-container::-webkit-scrollbar-thumb { background: #ccc; border-radius: 3px; }

        /* Itens Arrstáveis */
        .item {
            background: white;
            border: 1px solid #ddd;
            padding: 12px;
            border-radius: 8px;
            display: flex;
            align-items: center;
            box-shadow: 0 2px 4px rgba(0,0,0,0.05);
            /* Importante para touch/drag */
            touch-action: none;
            cursor: grab;
            user-select: none;
        }
        .item:active { cursor: grabbing; }
        
        .drag-handle {
            margin-right: 10px;
            color: #999;
            font-size: 18px;
            pointer-events: none;
        }
        .item-text { font-weight: 500; font-size: 15px; pointer-events: none; }

        /* Estilos baseados na zona atual */
        .in-common { background: #d4edda; border-color: #c3e6cb; }
        .in-protected { background: #f8d7da; border-color: #f5c6cb; }

        /* Elemento fantasma durante o arrasto */
        .ghost-item {
            position: fixed;
            pointer-events: none; /* Deixa o evento passar para detectar onde soltar */
            z-index: 9999;
            opacity: 0.95;
            box-shadow: 0 15px 25px rgba(0,0,0,0.2);
            transform: scale(1.05);
            margin: 0;
            background: white;
            border: 2px solid #005c97;
        }
        .is-dragging {
            opacity: 0.3;
            border: 2px dashed #999;
        }

        /* Botão Verificar */
        #btn-verify {
            margin-top: 15px;
            padding: 15px;
            font-size: 18px;
            background: #ccc;
            color: #666;
            border: none;
            border-radius: 8px;
            font-weight: bold;
            transition: all 0.3s;
        }
        #btn-verify.ready {
            background: #005c97;
            color: white;
            cursor: pointer;
            box-shadow: 0 4px 10px rgba(0,92,151,0.3);
        }
        #btn-verify.ready:active { transform: scale(0.98); }

        /* Modal de Feedback */
        .modal {
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0,0,0,0.8);
            display: flex;
            align-items: center;
            justify-content: center;
            z-index: 1000;
            opacity: 0;
            pointer-events: none;
            transition: opacity 0.3s;
        }
        .modal.visible { opacity: 1; pointer-events: all; }
        .modal-content {
            background: white;
            padding: 30px;
            border-radius: 12px;
            max-width: 90%;
            width: 400px;
            text-align: center;
            transform: scale(0.8);
            transition: transform 0.3s;
        }
        .modal.visible .modal-content { transform: scale(1); }
        .modal-content h2 { margin-top: 0; }
        .modal-content p { font-size: 16px; line-height: 1.5; color: #444; }
        .modal-content button {
            margin-top: 20px;
            padding: 12px 20px;
            font-size: 16px;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            font-weight: bold;
        }
        .btn-modal-success { background: #28a745; color: white; }
        .btn-modal-error { background: #ffc107; color: black; }

        @keyframes shake {
            0%, 100% { transform: translateX(0); }
            25% { transform: translateX(-5px); }
            75% { transform: translateX(5px); }
        }
        .error-shake { animation: shake 0.3s ease-in-out; border: 2px solid #dc3545 !important; }

        /* Responsividade para Celular Deitado (Landscape) */
        @media screen and (min-width: 768px) {
            .board { flex-direction: row; }
            .zone { height: 100%; }
        }

        @media screen and (max-height: 600px) and (orientation: landscape) {
            body { font-size: 14px; }
            .screen { padding: 5px 10px; }
            
            .card { padding: 15px; margin-top: 10px; }
            .card h1 { font-size: 18px; margin-bottom: 5px; }
            .card p { font-size: 13px; margin: 5px 0; }
            .card button { padding: 8px 15px; font-size: 14px; margin-top: 10px; }

            .game-header { display: none; }
            #btn-exit { top: 5px; left: 5px; padding: 5px 10px; font-size: 12px; }
            
            .board { flex-direction: row; gap: 5px; margin-top: 35px; }
            .zone { padding: 5px; }
            .zone h3 { font-size: 13px; margin-bottom: 5px; }
            
            .item { padding: 6px 10px; gap: 5px; }
            .item-text { font-size: 13px; }
            .drag-handle { font-size: 14px; margin-right: 5px; }

            #btn-verify { padding: 8px; font-size: 14px; margin-top: 5px; margin-bottom: 2px; }
            
            .modal-content { padding: 15px; }
            .modal-content h2 { font-size: 18px; margin-bottom: 10px; }
            .modal-content p { font-size: 13px; margin: 5px 0; }
            .modal-content button { padding: 8px 15px; font-size: 14px; margin-top: 10px; }
        }
    </style>
</head>
<body>

    <button id="btn-exit" onclick="sair()">🚪 Sair</button>

    <!-- TELA 1: INTRODUÇÃO -->
    <div id="intro-screen" class="screen active">
        <div class="card">
            <h1>🏥 Recepção da UBS</h1>
            <p>Você chegou à recepção da Unidade Básica de Saúde e precisa fornecer algumas informações para realizar seu cadastro.</p>
            <p><strong>Missão:</strong> Arraste e solte as informações abaixo, identificando quais podem ser informadas normalmente e quais exigem <strong>maior proteção</strong>.</p>
            <button onclick="iniciarJogo()">Começar Atendimento</button>
        </div>
    </div>

    <!-- TELA 2: GAMEPLAY -->
    <div id="game-screen" class="screen">
        <div class="game-header">
            <h2>Classifique os Dados</h2>
            <p>Arraste e solte as informações na categoria correta</p>
        </div>

        <div class="board">
            <div class="zone" id="zone-common">
                <h3>🟢 Dados Comuns</h3>
                <div class="items-container" id="container-common"></div>
            </div>

            <div class="zone" id="zone-pool">
                <h3>📋 Informações</h3>
                <div class="items-container" id="container-pool"></div>
            </div>

            <div class="zone" id="zone-protected">
                <h3>🔴 Mais Proteção</h3>
                <div class="items-container" id="container-protected"></div>
            </div>
        </div>

        <button id="btn-verify" onclick="verificarRespostas()" disabled>Verificar Classificação</button>
    </div>

    <!-- TELA 3: MODAL DE FEEDBACK -->
    <div id="feedback-modal" class="modal">
        <div class="modal-content">
            <h2 id="feedback-title">Título</h2>
            <p id="feedback-text">Texto de feedback</p>
            <button id="btn-feedback"></button>
        </div>
    </div>

    <script>
        const dataItems = [
            { id: 'item-cpf', text: 'CPF', type: 'protected' },
            { id: 'item-exames', text: 'Resultado de exames', type: 'protected' },
            { id: 'item-sus', text: 'Número do cartão do SUS', type: 'protected' },
            { id: 'item-endereco', text: 'Endereço', type: 'protected' },
            { id: 'item-idade', text: 'Idade', type: 'common' },
            { id: 'item-email', text: 'Email', type: 'common' }
        ];

        function iniciarJogo() {
            document.getElementById('intro-screen').classList.remove('active');
            document.getElementById('game-screen').classList.add('active');
            renderizarItens();
        }

        function renderizarItens() {
            const pool = document.getElementById('container-pool');
            pool.innerHTML = ''; 

            const embaralhados = [...dataItems].sort(() => Math.random() - 0.5);

            embaralhados.forEach(item => {
                const div = document.createElement('div');
                div.className = 'item';
                div.id = item.id;
                div.dataset.type = item.type;

                const handle = document.createElement('span');
                handle.className = 'drag-handle';
                handle.innerHTML = '⠿'; // Ícone de arrasto

                const textSpan = document.createElement('span');
                textSpan.className = 'item-text';
                textSpan.textContent = item.text;

                div.appendChild(handle);
                div.appendChild(textSpan);
                pool.appendChild(div);

                // Adiciona os eventos de Pointer (Drag and Drop customizado)
                div.addEventListener('pointerdown', onPointerDown);
            });
        }

        // ==========================================
        // LÓGICA DE DRAG AND DROP (Pointer Events)
        // ==========================================
        let draggedItem = null;
        let ghostItem = null;
        let offsetX = 0;
        let offsetY = 0;

        function onPointerDown(e) {
            // Se clicar com o botão direito, ignora
            if (e.button !== 0 && e.type !== 'touchstart') return;

            draggedItem = e.currentTarget;
            
            // Pega a posição do mouse/dedo em relação ao topo/esquerda do card
            const rect = draggedItem.getBoundingClientRect();
            offsetX = e.clientX - rect.left;
            offsetY = e.clientY - rect.top;

            // Cria o "Fantasma" que vai seguir o dedo/mouse
            ghostItem = draggedItem.cloneNode(true);
            ghostItem.classList.add('ghost-item');
            
            // Garante o tamanho correto do fantasma no celular
            ghostItem.style.width = rect.width + 'px'; 
            
            document.body.appendChild(ghostItem);
            
            // Posiciona o fantasma
            atualizarPosicaoFantasma(e.clientX, e.clientY);
            
            // Deixa o item original translúcido
            draggedItem.classList.add('is-dragging');

            // Prende os eventos de movimento e soltar no documento inteiro
            document.addEventListener('pointermove', onPointerMove, { passive: false });
            document.addEventListener('pointerup', onPointerUp);
            document.addEventListener('pointercancel', onPointerUp);
        }

        function onPointerMove(e) {
            if (!ghostItem) return;
            e.preventDefault(); // Impede o scroll da tela ao arrastar (no mobile)
            atualizarPosicaoFantasma(e.clientX, e.clientY);
        }

        function atualizarPosicaoFantasma(x, y) {
            ghostItem.style.left = (x - offsetX) + 'px';
            ghostItem.style.top = (y - offsetY) + 'px';
        }

        function onPointerUp(e) {
            if (!draggedItem) return;

            // Remove os eventos
            document.removeEventListener('pointermove', onPointerMove);
            document.removeEventListener('pointerup', onPointerUp);
            document.removeEventListener('pointercancel', onPointerUp);

            // Esconde o fantasma rapidinho para sabermos o que está por baixo dele
            ghostItem.style.display = 'none';
            
            // Descobre em qual zona soltamos
            const elementoAbaixo = document.elementFromPoint(e.clientX, e.clientY);
            const dropZone = elementoAbaixo ? elementoAbaixo.closest('.zone') : null;

            if (dropZone) {
                const container = dropZone.querySelector('.items-container');
                container.appendChild(draggedItem);
                
                // Atualiza a cor dependendo de onde soltou
                draggedItem.classList.remove('in-common', 'in-protected');
                if (dropZone.id === 'zone-common') draggedItem.classList.add('in-common');
                if (dropZone.id === 'zone-protected') draggedItem.classList.add('in-protected');
            }

            // Limpeza visual
            ghostItem.remove();
            ghostItem = null;
            draggedItem.classList.remove('is-dragging');
            draggedItem = null;

            verificarConclusao();
        }

        // ==========================================
        // LÓGICA DE VALIDAÇÃO
        // ==========================================
        function verificarConclusao() {
            const pool = document.getElementById('container-pool');
            const btnVerify = document.getElementById('btn-verify');
            
            if (pool.children.length === 0) {
                btnVerify.disabled = false;
                btnVerify.classList.add('ready');
            } else {
                btnVerify.disabled = true;
                btnVerify.classList.remove('ready');
            }
        }

        function verificarRespostas() {
            const commonContainer = document.getElementById('container-common');
            const protectedContainer = document.getElementById('container-protected');
            let tudoCorreto = true;

            // Valida zona comum
            Array.from(commonContainer.children).forEach(item => {
                if (item.dataset.type !== 'common') {
                    tudoCorreto = false;
                    item.classList.add('error-shake');
                }
            });

            // Valida zona de proteção
            Array.from(protectedContainer.children).forEach(item => {
                if (item.dataset.type !== 'protected') {
                    tudoCorreto = false;
                    item.classList.add('error-shake');
                }
            });

            setTimeout(() => {
                document.querySelectorAll('.error-shake').forEach(el => el.classList.remove('error-shake'));
            }, 400);

            mostrarFeedback(tudoCorreto);
        }

        function mostrarFeedback(sucesso) {
            const modal = document.getElementById('feedback-modal');
            const title = document.getElementById('feedback-title');
            const text = document.getElementById('feedback-text');
            const btn = document.getElementById('btn-feedback');

            if (sucesso) {
                title.textContent = '✅ Correto!';
                title.style.color = '#28a745';
                text.textContent = 'Informações que identificam diretamente o usuário ou revelam dados de saúde devem ser tratadas com maior proteção, mesmo em ambientes de atendimento.';
                btn.textContent = 'Continuar Atendimento';
                btn.className = 'btn-modal-success';
                btn.onclick = () => {
                    fecharModal();
                    avisarVitoria();
                };
            } else {
                title.textContent = '⚠️ Atenção';
                title.style.color = '#dc3545';
                text.textContent = 'Algumas dessas informações podem expor sua identidade ou dados de saúde. Nem todos os dados devem ser compartilhados sem cautela.';
                btn.textContent = 'Revisar Classificação';
                btn.className = 'btn-modal-error';
                btn.onclick = fecharModal;
            }

            modal.classList.add('visible');
        }

        function fecharModal() {
            document.getElementById('feedback-modal').classList.remove('visible');
        }

        // ==========================================
        // COMUNICAÇÃO COM A UNITY
        // ==========================================
        function avisarVitoria() {
            if (window.parent && window.parent.AvisarVitoria) {
                window.parent.AvisarVitoria();
            } else {
                console.log("Simulação: window.parent.AvisarVitoria() chamado com sucesso.");
                alert("Simulação de Vitória enviada para a Unity!");
            }
        }

        function sair() {
            if (window.parent && window.parent.AvisarCancelamento) {
                window.parent.AvisarCancelamento();
            } else {
                console.log("Simulação: window.parent.AvisarCancelamento() chamado com sucesso.");
                alert("Simulação de Cancelamento/Saída enviada para a Unity!");
            }
        }
    </script>
</body>
</html>
