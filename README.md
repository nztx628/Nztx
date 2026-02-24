<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>COLT SUPREMACY V7 - TOTAL AIM</title>
    <style>
        :root {
            --neon-green: #00ff41;
            --neon-red: #ff003c;
            --bg-black: #050505;
            --panel: #111;
        }

        body {
            background: var(--bg-black);
            color: white;
            font-family: 'Courier New', Courier, monospace;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
        }

        .panel {
            width: 400px;
            background: var(--panel);
            border: 1px solid var(--neon-green);
            border-radius: 4px;
            padding: 20px;
            box-shadow: 0 0 40px rgba(0, 255, 65, 0.1);
        }

        .title {
            text-align: center;
            color: var(--neon-green);
            font-weight: bold;
            text-transform: uppercase;
            letter-spacing: 4px;
            margin-bottom: 20px;
            border-bottom: 1px solid #333;
            padding-bottom: 10px;
        }

        .section {
            font-size: 0.7rem;
            color: #666;
            margin: 15px 0 5px;
            text-transform: uppercase;
        }

        .grid-options {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 8px;
        }

        .option {
            background: #1a1a1a;
            padding: 8px;
            border-radius: 3px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            font-size: 0.7rem;
            border-left: 3px solid var(--neon-green);
        }

        .danger { border-left: 3px solid var(--neon-red); }

        input[type="checkbox"] { accent-color: var(--neon-green); cursor: pointer; }

        .slider-group { margin-top: 10px; }
        label { font-size: 0.75rem; color: #aaa; }
        .val { float: right; color: var(--neon-green); }

        input[type="range"] { width: 100%; accent-color: var(--neon-green); margin-top: 5px; }

        .btn-inject {
            width: 100%;
            padding: 12px;
            margin-top: 20px;
            background: var(--neon-green);
            color: black;
            border: none;
            font-weight: bold;
            cursor: pointer;
            text-transform: uppercase;
            transition: 0.3s;
        }

        .btn-inject:hover { background: white; box-shadow: 0 0 20px var(--neon-green); }

        #log-screen {
            background: #000;
            height: 80px;
            margin-top: 15px;
            padding: 8px;
            font-size: 0.65rem;
            color: #00ff41;
            overflow-y: auto;
            border: 1px solid #222;
        }
    </style>
</head>
<body>

<div class="panel">
    <div class="title">COLT AIM ASSIST V7</div>
    
    <div class="section">Memory & Sync</div>
    <div class="option">64TB RAM OPTIMIZER <input type="checkbox" checked></div>
    
    <div class="section">Auxílio de Mira (Headshot)</div>
    <div class="grid-options">
        <div class="option danger">100% GRUDANTE <input type="checkbox" checked></div>
        <div class="option danger">ZERO PEITO <input type="checkbox" checked></div>
        <div class="option">ANTI-TREMEDEIRA <input type="checkbox" checked></div>
        <div class="option">NO RECOIL <input type="checkbox" checked></div>
    </div>

    <div class="section">Visuais (Wall)</div>
    <div class="grid-options">
        <div class="option">ESP ESQUELETO <input type="checkbox" checked></div>
        <div class="option">LINHA DISTÂNCIA <input type="checkbox"></div>
    </div>

    <div class="slider-group">
        <label>FOV 360° RANGE: <span class="val" id="fovVal">360°</span></label>
        <input type="range" min="0" max="360" value="360" oninput="document.getElementById('fovVal').innerText = this.value + '°'">
    </div>

    <div class="slider-group">
        <label>TAXA ATUALIZAÇÃO: <span class="val" id="hzVal">10.000 Hz</span></label>
        <input type="range" min="60" max="10000" step="10" value="10000" oninput="document.getElementById('hzVal').innerText = this.value + ' Hz'">
    </div>

    <button class="btn-inject" onclick="executarPainel()">Injetar & Abrir Free Fire</button>

    <div id="log-screen">
        > Sistema pronto para injeção...
    </div>
</div>

<script>
    function executarPainel() {
        const log = document.getElementById('log-screen');
        log.innerHTML = "> Bypass Anticheat inicializado...";
        
        setTimeout(() => {
            log.innerHTML += "<br>> Ativando 100% Grudante (Head Only)...";
            log.innerHTML += "<br>> Ativando Anti-Tremedeira...";
            log.innerHTML += "<br>> Renderizando ESP Esqueleto...";
            
            setTimeout(() => {
                log.innerHTML += "<br>> Sincronizando 10.000 Hz com a tela...";
                
                setTimeout(() => {
                    alert("Sucesso! O Free Fire será aberto agora.");
                    // Comando de abertura automática do app
                    window.location.href = "intent:#Intent;package=com.dts.freefireth;end";
                }, 1000);
            }, 1000);
        }, 1000);
    }
</script>

</body>
</html>
