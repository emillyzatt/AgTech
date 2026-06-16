# AgTech
AgTech. Sistema para agricultor registrar atividades do campo: plantio, irrigação, colheita. Guarda data, área, custo. Tem previsão do tempo e calculadora. Funciona no celular. Grátis. Acesso seguro com cadastro.
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>AgTech | Anotações do Agricultor</title>
    <style>
        *{margin:0;padding:0;box-sizing:border-box}
        body{font-family:'Inter','Segoe UI',sans-serif;background:#0a1208;color:#c8e6b5;min-height:100vh;position:relative}
        body::before{content:"";position:fixed;top:0;left:0;width:100%;height:100%;background-image:url('https://images.unsplash.com/photo-1592982537447-6f2a6a0a7c1c?q=80&w=2070&auto=format');background-size:cover;background-position:center;background-repeat:no-repeat;opacity:0.08;z-index:-2}
        body::after{content:"";position:fixed;top:0;left:0;width:100%;height:100%;background:radial-gradient(circle at 30% 40%,rgba(5,15,3,0.5),rgba(2,8,1,0.85));z-index:-1}
        .pattern-overlay{position:fixed;top:0;left:0;width:100%;height:100%;background-image:url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 200 200" opacity="0.03"><path fill="none" stroke="%236aaa4a" stroke-width="1" d="M30,50 Q40,30 50,50 Q60,70 70,50 Q80,30 90,50 Q100,70 110,50 Q120,30 130,50 Q140,70 150,50 Q160,30 170,50"/></svg>');background-repeat:repeat;background-size:80px;pointer-events:none;z-index:-1}
        .auth-overlay{position:fixed;top:0;left:0;width:100%;height:100%;background:linear-gradient(135deg,#051503,#0a2a08,#0d3610);backdrop-filter:blur(4px);z-index:1000;display:flex;align-items:center;justify-content:center;overflow-y:auto}
        .auth-card{background:rgba(10,20,8,0.95);backdrop-filter:blur(10px);max-width:520px;width:90%;border-radius:48px;padding:48px 42px;box-shadow:0 30px 60px rgba(0,0,0,0.6),0 0 0 1px rgba(100,180,60,0.2);margin:20px;transition:transform .3s ease;border:1px solid #2a4a1a}
        .auth-card:hover{transform:translateY(-5px)}
        .auth-card h2{font-size:2rem;font-weight:800;margin-bottom:8px;color:#b8e6a0}
        .auth-card p{color:#8ab87a;margin-bottom:32px;font-size:.9rem;font-weight:500;border-left:3px solid #c9a03d;padding-left:15px}
        .input-auth{margin-bottom:22px;position:relative}
        .input-auth label{display:block;font-weight:700;font-size:.8rem;margin-bottom:8px;color:#a8d498}
        .input-auth input{width:100%;padding:14px 18px;border:2px solid #1a3a12;border-radius:28px;font-size:1rem;background:#0d1a0a;color:#d0f0c0;transition:all .2s ease}
        .input-auth input:focus{outline:none;border-color:#c9a03d;box-shadow:0 0 0 4px rgba(201,160,61,0.15)}
        .password-toggle{position:absolute;right:18px;bottom:14px;cursor:pointer;background:none;border:none;font-size:1.2rem;color:#6a9a4a}
        .password-toggle:hover{color:#c9a03d}
        .checkbox-auth{margin:20px 0 25px;display:flex;align-items:center;gap:12px}
        .checkbox-auth input{width:18px;height:18px;cursor:pointer;accent-color:#4a8a2a}
        .checkbox-auth label{font-size:.85rem;color:#a0c890;font-weight:600;cursor:pointer}
        .btn-auth{background:linear-gradient(135deg,#1a3a12,#1a4a12);color:#d0f0c0;border:1px solid #3a6a2a;padding:15px;border-radius:44px;font-weight:800;font-size:1rem;cursor:pointer;width:100%;margin-top:8px;transition:all .2s ease;box-shadow:0 4px 12px rgba(0,0,0,0.3)}
        .btn-auth:hover{background:linear-gradient(135deg,#c9a03d,#e0b854);color:#0a1a05;transform:translateY(-2px);border-color:#c9a03d}
        .auth-switch{text-align:center;margin-top:28px;font-size:.85rem}
        .auth-switch a{color:#c9a03d;text-decoration:none;font-weight:700;cursor:pointer}
        .auth-switch a:hover{color:#e8c870;text-decoration:underline}
        .dashboard-main{display:none;position:relative;z-index:1}
        .app-header{background:rgba(5,15,3,0.96);backdrop-filter:blur(10px);color:#c8e6b5;padding:18px 40px;display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:20px;border-bottom:2px solid #c9a03d;box-shadow:0 10px 30px rgba(0,0,0,0.4);position:sticky;top:0;z-index:100}
        .logo h1{font-size:1.9rem;font-weight:800;letter-spacing:-1px;color:#e8d8a0}
        .logo p{font-size:.7rem;opacity:0.7}
        .user-info{display:flex;align-items:center;gap:20px;background:rgba(15,30,10,0.8);backdrop-filter:blur(5px);padding:8px 28px;border-radius:60px;border:1px solid #2a4a1a}
        .user-info span{font-weight:600;font-size:.9rem;color:#b8d8a0}
        .logout-btn{background:none;border:1.5px solid #c9a03d;color:#c9a03d;padding:6px 22px;border-radius:40px;cursor:pointer;font-weight:700;transition:all .2s}
        .logout-btn:hover{background:#c9a03d;color:#0a1a05}
        .keep-connected{background:rgba(10,25,8,0.96);backdrop-filter:blur(10px);border-radius:20px;padding:14px 28px;margin:20px 30px 0 30px;display:flex;justify-content:space-between;align-items:center;border-left:6px solid #c9a03d;box-shadow:0 4px 12px rgba(0,0,0,0.3);border:1px solid #2a4a1a}
        .keep-connected span{color:#a0c890}
        .keep-connected button{background:#c9a03d;border:none;padding:7px 22px;border-radius:30px;cursor:pointer;font-weight:700;transition:.2s;color:#0a1a05}
        .keep-connected button:hover{background:#e8b850}
        .tabs-container{margin:20px 30px 0 30px}
        .tabs{display:flex;gap:4px;background:rgba(10,20,8,0.6);padding:6px;border-radius:60px;border:1px solid #2a4a1a}
        .tab-btn{flex:1;background:none;border:none;padding:14px 20px;font-size:1rem;font-weight:700;color:#a0c890;cursor:pointer;border-radius:50px;transition:all .2s ease;font-family:inherit}
        .tab-btn:hover{background:rgba(201,160,61,0.2);color:#e8d8a0}
        .tab-btn.active{background:linear-gradient(135deg,#c9a03d,#b89040);color:#0a1a05;box-shadow:0 2px 8px rgba(0,0,0,0.2)}
        .tab-content{display:none;margin-top:24px}
        .tab-content.active{display:block}
        .main-grid{display:grid;grid-template-columns:1fr;gap:0;padding:0}
        .card{background:rgba(8,18,6,0.94);backdrop-filter:blur(8px);border-radius:36px;box-shadow:0 20px 40px rgba(0,0,0,0.4);padding:30px;border:1px solid #2a4a1a;transition:all .3s ease}
        .card:hover{transform:translateY(-4px);box-shadow:0 25px 45px rgba(0,0,0,0.5);border-color:#c9a03d}
        .card h2{font-size:1.4rem;font-weight:700;margin-bottom:24px;color:#c8e6b0;border-left:4px solid #c9a03d;padding-left:16px}
        .stats-bar{display:flex;justify-content:space-between;background:rgba(20,40,15,0.8);padding:14px 22px;border-radius:24px;margin-bottom:28px;font-weight:700;border:1px solid #2a5a1a;color:#b0d890}
        .form-group{margin-bottom:20px}
        .form-group label{display:block;font-weight:700;font-size:.8rem;margin-bottom:8px;color:#a0c888}
        .form-group input,.form-group select,.form-group textarea{width:100%;padding:13px 17px;border:2px solid #1a3a12;border-radius:24px;font-size:.9rem;background:#0d1a0a;color:#d0f0c0;transition:all .2s;font-family:inherit}
        .form-group input:focus,.form-group select:focus,.form-group textarea:focus{outline:none;border-color:#c9a03d;box-shadow:0 0 0 4px rgba(201,160,61,0.1)}
        .form-group select option{background:#0d1a0a;color:#d0f0c0}
        .row-2col{display:grid;grid-template-columns:1fr 1fr;gap:15px}
        .btn-primary{background:linear-gradient(135deg,#1a3a12,#1a4a12);color:#d0f0c0;border:1px solid #3a6a2a;padding:14px;border-radius:44px;font-weight:700;font-size:.95rem;width:100%;cursor:pointer;transition:all .2s;box-shadow:0 4px 12px rgba(0,0,0,0.2)}
        .btn-primary:hover{background:linear-gradient(135deg,#c9a03d,#e0b854);color:#0a1a05;transform:translateY(-2px);border-color:#c9a03d}
        .actions-list{max-height:550px;overflow-y:auto;padding-right:8px}
        .actions-list::-webkit-scrollbar{width:6px}
        .actions-list::-webkit-scrollbar-track{background:#1a2a12;border-radius:10px}
        .actions-list::-webkit-scrollbar-thumb{background:#c9a03d;border-radius:10px}
        .action-item{background:rgba(12,22,9,0.9);border-radius:24px;padding:18px;margin-bottom:16px;border-left:6px solid #4a8a2a;transition:all .2s;box-shadow:0 2px 8px rgba(0,0,0,0.2);cursor:pointer}
        .action-item:hover{transform:translateX(6px);box-shadow:0 8px 20px rgba(0,0,0,0.3);border-left-color:#c9a03d}
        .action-header{display:flex;justify-content:space-between;flex-wrap:wrap;margin-bottom:10px}
        .action-type{font-weight:700;background:#1a3a12;padding:5px 14px;border-radius:40px;font-size:.7rem;color:#b0e090}
        .dica-clique{font-size:.7rem;color:#c9a03d;text-align:center;margin-bottom:12px;padding:6px;background:rgba(201,160,61,0.1);border-radius:20px;letter-spacing:0.5px}
        footer{background:linear-gradient(135deg,#051203,#0a1a08);color:#8ab87a;padding:24px;text-align:center;font-size:.75rem;margin-top:32px;border-top:2px solid #c9a03d}
        .empty-state{text-align:center;padding:60px 20px;color:#6a9a4a;font-size:.9rem;font-weight:500;background:rgba(10,20,8,0.7);border-radius:28px}
        .error-msg,.success-msg{padding:14px;border-radius:24px;margin-top:16px;text-align:center;font-weight:600;animation:slideDown .3s ease}
        @keyframes slideDown{from{opacity:0;transform:translateY(-10px)}to{opacity:1;transform:translateY(0)}}
        .error-msg{background:rgba(80,40,20,0.9);color:#e0a860;border-left:4px solid #e0a860}
        .success-msg{background:rgba(30,70,20,0.9);color:#a0e080;border-left:4px solid #a0e080}
        .toast-mensagem{position:fixed;bottom:30px;right:30px;background:linear-gradient(135deg,#c9a03d,#b89040);color:#0a1a05;padding:14px 24px;border-radius:48px;font-weight:700;font-size:.9rem;z-index:10000;box-shadow:0 8px 20px rgba(0,0,0,0.3);animation:toastEntrada 0.3s ease;border:1px solid rgba(255,255,255,0.2)}
        @keyframes toastEntrada{from{opacity:0;transform:translateX(50px)}to{opacity:1;transform:translateX(0)}}
        
        /* CALCULADORA */
        .calculadora-normal{background:rgba(12,22,9,0.9);border-radius:28px;padding:25px;max-width:500px;margin:0 auto}
        .calc-tela{background:#0d1a0a;border-radius:20px;padding:20px;margin-bottom:20px;text-align:right;font-size:2rem;font-weight:700;color:#e8d8a0;border:2px solid #2a4a1a;min-height:80px;word-break:break-all}
        .calc-botoes{display:grid;grid-template-columns:repeat(4,1fr);gap:10px}
        .calc-botao-num{background:#1a2a12;border:1px solid #3a5a2a;padding:18px;border-radius:20px;font-size:1.2rem;font-weight:700;color:#d0f0c0;cursor:pointer;text-align:center;transition:all .2s}
        .calc-botao-num:hover{background:#2a4a1a;transform:scale(0.98)}
        .calc-botao-op{background:#2a4a1a;border:1px solid #c9a03d;color:#e8d8a0}
        .calc-botao-igual{background:#c9a03d;color:#0a1a05}
        .calc-botao-limpar{background:#4a2a1a;color:#e0a860}
        .calc-botao-parenteses{background:#1a3a2a;color:#a0d890}
        .btn-historico{background:linear-gradient(135deg,#1a3a12,#1a4a12);color:#d0f0c0;border:1px solid #3a6a2a;padding:12px;border-radius:44px;font-weight:700;font-size:.9rem;cursor:pointer;width:100%;margin-top:15px;transition:all .2s}
        .btn-historico:hover{background:linear-gradient(135deg,#c9a03d,#e0b854);color:#0a1a05}
        .modal-historico{position:fixed;top:0;left:0;width:100%;height:100%;background:rgba(0,0,0,0.9);z-index:20000;display:flex;align-items:center;justify-content:center}
        .modal-conteudo{background:rgba(8,18,6,0.98);border-radius:36px;width:90%;max-width:500px;max-height:80vh;padding:25px;border:1px solid #c9a03d}
        .modal-conteudo h3{color:#c9a03d;margin-bottom:20px;font-size:1.3rem}
        .lista-historico-modal{max-height:400px;overflow-y:auto;margin-bottom:20px}
        .item-historico-modal{background:#1a2a12;border-radius:16px;padding:12px;margin-bottom:10px;cursor:pointer;transition:all .2s;border-left:3px solid #c9a03d}
        .item-historico-modal:hover{background:#2a3a1a;transform:translateX(5px)}
        .item-conta{color:#a0c890;font-size:.85rem}
        .item-resultado{color:#e8d8a0;font-weight:700;font-size:1rem;margin-top:5px}
        .btn-fechar-modal{background:#4a2a1a;color:#e0a860;border:none;padding:12px;border-radius:30px;width:100%;cursor:pointer;font-weight:700}
        .btn-limpar-modal{background:#1a3a2a;color:#a0d890;border:none;padding:12px;border-radius:30px;width:100%;margin-bottom:10px;cursor:pointer;font-weight:700}
        .btn-limpar-modal:hover{background:#2a5a3a}
        .btn-fechar-modal:hover{background:#5a3a2a}
        .modal-anotacao{position:fixed;top:0;left:0;width:100%;height:100%;background:rgba(0,0,0,0.95);z-index:20000;display:flex;align-items:center;justify-content:center}
        .modal-anotacao .modal-conteudo{max-width:550px;max-height:85vh;overflow-y:auto}
        .opcao-editar{background:#1a3a2a;border:1px solid #c9a03d;color:#e8d8a0;padding:15px;border-radius:20px;margin-bottom:15px;cursor:pointer;text-align:center;font-weight:700;transition:all .2s}
        .opcao-editar:hover{background:#2a5a3a;transform:scale(1.02)}
        .opcao-excluir{background:#4a2a1a;border:1px solid #e0a860;color:#e0a860;padding:15px;border-radius:20px;margin-bottom:15px;cursor:pointer;text-align:center;font-weight:700;transition:all .2s}
        .opcao-excluir:hover{background:#5a3a2a;transform:scale(1.02)}
        .opcao-voltar{background:#1a2a12;border:1px solid #3a5a2a;color:#a0c890;padding:15px;border-radius:20px;margin-top:10px;cursor:pointer;text-align:center;font-weight:700}
        .form-editar{margin-top:20px}
        .form-editar .form-group{margin-bottom:15px}
        .form-editar input,.form-editar select,.form-editar textarea{width:100%;background:#0d1a0a;border:1px solid #2a4a1a;border-radius:16px;padding:12px;color:#d0f0c0}
        .modal-botoes{display:flex;gap:10px;margin-top:20px}
        .btn-cancelar-modal{background:#4a2a1a;color:#e0a860;border:none;padding:12px;border-radius:30px;flex:1;cursor:pointer;font-weight:700}
        .btn-salvar-modal{background:#c9a03d;color:#0a1a05;border:none;padding:12px;border-radius:30px;flex:1;cursor:pointer;font-weight:700;margin-left:10px}
        
        /* ===== CLIMA - DESIGN PADRONIZADO E BONITO ===== */
        .clima-busca {
            display: flex;
            flex-wrap: wrap;
            gap: 12px;
            margin-bottom: 28px;
        }
        .clima-busca input {
            flex: 2;
            min-width: 180px;
            padding: 14px 18px;
            background: #0d1a0a;
            border: 2px solid #1a3a12;
            border-radius: 32px;
            color: #d0f0c0;
            font-size: 0.9rem;
            font-family: inherit;
            transition: all 0.2s;
        }
        .clima-busca input:focus {
            outline: none;
            border-color: #c9a03d;
            box-shadow: 0 0 0 3px rgba(201,160,61,0.2);
        }
        .clima-busca button {
            background: linear-gradient(135deg, #1a3a12, #1a4a12);
            border: 1px solid #3a6a2a;
            padding: 12px 24px;
            border-radius: 40px;
            font-weight: 700;
            font-size: 0.85rem;
            color: #d0f0c0;
            cursor: pointer;
            transition: all 0.2s;
            font-family: inherit;
        }
        .clima-busca button:hover {
            background: linear-gradient(135deg, #c9a03d, #e0b854);
            color: #0a1a05;
            transform: translateY(-2px);
            border-color: #c9a03d;
        }
        .clima-status {
            background: rgba(20,40,15,0.7);
            border-radius: 24px;
            padding: 14px 20px;
            margin-bottom: 24px;
            text-align: center;
            font-size: 0.85rem;
            color: #a0c890;
            border-left: 4px solid #c9a03d;
        }
        .clima-atual-local {
            font-size: 1.3rem;
            font-weight: 700;
            color: #e8d8a0;
            text-align: center;
            margin-bottom: 16px;
        }
        .clima-atual-icone {
            font-size: 4rem;
            text-align: center;
            margin: 10px 0;
        }
        .clima-atual-temp {
            font-size: 3.2rem;
            font-weight: 800;
            text-align: center;
            color: #f5e6b0;
            letter-spacing: -1px;
        }
        .clima-atual-desc {
            text-align: center;
            font-size: 1rem;
            color: #b8d8a0;
            margin: 8px 0 20px;
            text-transform: capitalize;
        }
        .clima-atual-detalhes {
            display: flex;
            justify-content: space-around;
            flex-wrap: wrap;
            gap: 16px;
            background: rgba(10,25,8,0.7);
            border-radius: 28px;
            padding: 18px;
            margin-top: 12px;
        }
        .clima-detalhe {
            text-align: center;
        }
        .clima-detalhe-label {
            font-size: 0.7rem;
            color: #8ab87a;
            letter-spacing: 1px;
            margin-bottom: 6px;
        }
        .clima-detalhe-valor {
            font-size: 1.2rem;
            font-weight: 700;
            color: #e8d8a0;
        }
        .clima-previsao-titulo {
            font-size: 1rem;
            font-weight: 700;
            color: #c9a03d;
            margin: 28px 0 16px;
            padding-left: 12px;
            border-left: 3px solid #c9a03d;
        }
        .clima-previsao-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(100px, 1fr));
            gap: 12px;
        }
        .clima-dia {
            background: rgba(12,22,9,0.8);
            border-radius: 24px;
            padding: 14px 8px;
            text-align: center;
            transition: all 0.2s;
            border: 1px solid #2a4a1a;
        }
        .clima-dia:hover {
            transform: translateY(-3px);
            border-color: #c9a03d;
        }
        .clima-dia-nome {
            font-weight: 700;
            font-size: 0.8rem;
            color: #c9a03d;
            margin-bottom: 8px;
        }
        .clima-dia-icone {
            font-size: 1.8rem;
            margin: 8px 0;
        }
        .clima-dia-temp {
            font-size: 0.8rem;
            font-weight: 600;
        }
        .clima-dia-temp .max { color: #e8b860; }
        .clima-dia-temp .min { color: #a0c890; }
        .clima-dia-chuva {
            font-size: 0.7rem;
            color: #7aa87a;
            margin-top: 6px;
        }
        .clima-opcoes {
            display: flex;
            flex-direction: column;
            gap: 10px;
            margin: 15px 0;
        }
        .clima-opcao {
            background: rgba(20,40,15,0.8);
            padding: 14px 18px;
            border-radius: 28px;
            cursor: pointer;
            transition: all 0.2s;
            text-align: center;
            font-weight: 500;
            border: 1px solid #2a5a1a;
        }
        .clima-opcao:hover {
            background: #c9a03d;
            color: #0a1a05;
            transform: translateX(5px);
            border-color: #c9a03d;
        }
        
        @media(max-width:620px){
            .app-header{padding:16px 20px}
            .keep-connected{margin:16px 16px 0 16px;flex-wrap:wrap;gap:10px;text-align:center}
            .tabs-container{margin:16px 16px 0 16px}
            .tabs{flex-wrap:wrap}
            .tab-btn{flex:1 1 44%;font-size:.82rem;padding:11px 8px}
            .card{padding:22px;border-radius:28px}
            .clima-previsao-grid { grid-template-columns: repeat(2, 1fr); }
            .clima-atual-temp { font-size: 2.5rem; }
        }
    </style>
</head>
<body>
<div class="pattern-overlay"></div>
<div id="authScreen" class="auth-overlay">
    <div class="auth-card">
        <h2 id="authTitle">Acessar AgTech</h2>
        <p id="authSubtitle">Sistema de gestão para o agricultor</p>
        <div id="authMessage" class="error-msg" style="display:none"></div>
        <div id="loginFields">
            <div class="input-auth"><label>EMAIL OU TELEFONE</label><input type="text" id="authLogin" placeholder="exemplo@email.com"></div>
            <div class="input-auth"><label>SENHA</label><input type="password" id="authPassword" placeholder="mínimo 6 caracteres"><button class="password-toggle" onclick="togglePassword('authPassword',this)">👁️</button></div>
            <div class="checkbox-auth"><input type="checkbox" id="manterConectado" checked><label for="manterConectado">Manter conectado</label></div>
        </div>
        <div id="registerFields" style="display:none">
            <div class="input-auth"><label>NOME COMPLETO</label><input type="text" id="regNome" placeholder="João da Silva"></div>
            <div class="input-auth"><label>EMAIL OU TELEFONE</label><input type="text" id="regLogin" placeholder="exemplo@email.com"></div>
            <div class="input-auth"><label>SENHA (mínimo 6 dígitos)</label><input type="password" id="regPassword" placeholder="......"><button class="password-toggle" onclick="togglePassword('regPassword',this)">👁️</button></div>
            <div class="input-auth"><label>CONFIRMAR SENHA</label><input type="password" id="regConfirmPassword" placeholder="......"><button class="password-toggle" onclick="togglePassword('regConfirmPassword',this)">👁️</button></div>
        </div>
        <button class="btn-auth" id="authActionBtn">Entrar</button>
        <div class="auth-switch"><span id="switchText">Não tem conta?</span><a id="switchLink">Criar conta agora</a></div>
    </div>
</div>
<div id="dashboardApp" class="dashboard-main">
    <div class="app-header">
        <div class="logo"><h1>AGTECH</h1><p>anotações da propriedade</p></div>
        <div class="user-info"><span id="userDisplayName"></span><button class="logout-btn" id="logoutBtn">SAIR</button></div>
    </div>
    <div class="keep-connected" id="keepInfo" style="display:none"><span>Você está conectado. Seus dados estão salvos na sua conta.</span><button id="sairContaBtn">TROCAR CONTA</button></div>
    <div class="tabs-container">
        <div class="tabs">
            <button class="tab-btn active" data-tab="tab1">REGISTRAR ANOTAÇÕES</button>
            <button class="tab-btn" data-tab="tab2">ANOTAÇÕES SALVAS</button>
            <button class="tab-btn" data-tab="tabClima">CLIMA</button>
            <button class="tab-btn" data-tab="tab3">CALCULADORA</button>
        </div>
        <div id="tab1" class="tab-content active">
            <div class="main-grid"><div class="card">
                <h2>NOVAS ANOTAÇÕES</h2>
                <div class="stats-bar"><span>Total de registros: <strong id="totalRegistros">0</strong></span></div>
                <div class="form-group"><label>TIPO DE ATIVIDADE</label>
                    <select id="acaoTipo">
                        <option>Plantio</option><option>Irrigação</option><option>Adubação</option><option>Pulverização</option><option>Colheita</option><option>Controle de Pragas</option><option>Preparo do Solo</option><option>Tratamento de Sementes</option><option>Raleamento de Solo</option><option>Inspeção de Solo</option>
                    </select>
                </div>
                <div class="row-2col">
                    <div class="form-group"><label>ESPECIFICAÇÃO</label><input type="text" id="culturaInput" placeholder="Ex: Milho, Rondupe, Talhão 3, Fazenda Boa Vista..." value="Soja"></div>
                    <div class="form-group"><label>ÁREA</label><input type="text" id="areaInput" placeholder="Ex: 50 ha, 2000 m²" value=""></div>
                </div>
                <div class="form-group"><label>DATA DA ATIVIDADE</label><input type="date" id="dataAcao"></div>
                <div class="form-group"><label>OBSERVAÇÕES</label><textarea id="detalhesAcao" rows="2" placeholder="Dosagem, insumos, observações..."></textarea></div>
                <div class="form-group"><label>CUSTO (R$)</label><input type="number" id="custoAcao" step="0.01" placeholder="0,00"></div>
                <button class="btn-primary" id="btnSalvarAcao">SALVAR ANOTAÇÃO</button>
            </div></div>
        </div>
        <div id="tab2" class="tab-content">
            <div class="main-grid"><div class="card">
                <h2>TODAS AS ANOTAÇÕES</h2>
                <div class="dica-clique">💡 Clique em qualquer anotação para EDITAR ou EXCLUIR</div>
                <div id="acoesContainer" class="actions-list"><div class="empty-state">Nenhuma anotação registrada</div></div>
            </div></div>
        </div>
        <div id="tabClima" class="tab-content">
            <div class="main-grid"><div class="card">
                <h2>🌤️ PREVISÃO DO TEMPO</h2>
                <div class="clima-busca">
                    <input type="text" id="climaCidadeInput" placeholder="Buscar cidade (ex: Juiz de Fora, São Paulo)">
                    <button id="climaBuscarBtn">🔍 Buscar</button>
                    <button id="climaLocalBtn">📍 Minha localização</button>
                </div>
                <div id="climaStatus" class="clima-status">Use sua localização ou busque uma cidade para ver a previsão.</div>
                <div id="climaResultados" class="clima-opcoes"></div>
                <div id="climaAtual" class="clima-atual" style="display:none"></div>
                <div id="climaPrevisao"></div>
            </div></div>
        </div>
        <div id="tab3" class="tab-content">
            <div class="main-grid"><div class="card">
                <h2>🧮 CALCULADORA</h2>
                <div class="calculadora-normal">
                    <div class="calc-tela" id="tela">0</div>
                    <div class="calc-botoes">
                        <div class="calc-botao-num calc-botao-limpar" data-acao="limpar">C</div>
                        <div class="calc-botao-num calc-botao-parenteses" data-parenteses="(">(</div>
                        <div class="calc-botao-num calc-botao-parenteses" data-parenteses=")">)</div>
                        <div class="calc-botao-num calc-botao-op" data-op="/">÷</div>
                       
                        <div class="calc-botao-num" data-num="7">7</div>
                        <div class="calc-botao-num" data-num="8">8</div>
                        <div class="calc-botao-num" data-num="9">9</div>
                        <div class="calc-botao-num calc-botao-op" data-op="*">x</div>
                       
                        <div class="calc-botao-num" data-num="4">4</div>
                        <div class="calc-botao-num" data-num="5">5</div>
                        <div class="calc-botao-num" data-num="6">6</div>
                        <div class="calc-botao-num calc-botao-op" data-op="-">-</div>
                       
                        <div class="calc-botao-num" data-num="1">1</div>
                        <div class="calc-botao-num" data-num="2">2</div>
                        <div class="calc-botao-num" data-num="3">3</div>
                        <div class="calc-botao-num calc-botao-op" data-op="+">+</div>
                       
                        <div class="calc-botao-num" data-num="0">0</div>
                        <div class="calc-botao-num" data-num=".">.</div>
                        <div class="calc-botao-num calc-botao-op" data-acao="back">⌫</div>
                        <div class="calc-botao-num calc-botao-igual" data-acao="igual">=</div>
                    </div>
                    <button class="btn-historico" id="abrirHistoricoBtn">📋 VER HISTÓRICO</button>
                </div>
            </div></div>
        </div>
    </div>
    <footer>AGTECH - Suas anotações ficam salvas na sua conta | Calculadora integrada | Clima em tempo real</footer>
</div>
<script>
// ========== FUNÇÕES GERAIS ==========
function togglePassword(i,b){
    let e=document.getElementById(i);
    if(e.type==='password'){
        e.type='text';
        b.textContent='🙈';
    }else{
        e.type='password';
        b.textContent='👁️';
    }
}

function mostrarToast(mensagem){
    let toast=document.createElement('div');
    toast.className='toast-mensagem';
    toast.innerHTML=mensagem;
    document.body.appendChild(toast);
    setTimeout(()=>{ toast.remove(); },3000);
}

function escapeHtml(str){
    if(str===undefined||str===null) return '';
    return String(str).replace(/[&<>"']/g, m=>{
        if(m==='&') return '&amp;';
        if(m==='<') return '&lt;';
        if(m==='>') return '&gt;';
        if(m==='"') return '&quot;';
        return '&#39;';
    });
}

// ========== CALCULADORA ==========
let tela=document.getElementById('tela');
let expressao='';
let historico=[];

function carregarHistorico(){
    let salvos=localStorage.getItem('agtech_historico');
    if(salvos){
        try{ historico=JSON.parse(salvos); }catch(e){}
    }
}

function salvarHistorico(){
    localStorage.setItem('agtech_historico',JSON.stringify(historico));
}

function adicionarAoHistorico(conta,resultado){
    historico.unshift({conta:conta,resultado:resultado});
    if(historico.length>20) historico.pop();
    salvarHistorico();
}

function atualizarTela(){
    if(expressao===''){ tela.innerText='0'; }
    else{ tela.innerText=expressao; }
}

function adicionarNumero(num){
    if(num==='.' && expressao.slice(-1)==='.') return;
    expressao+=num;
    atualizarTela();
}

function adicionarOperador(op){
    if(expressao==='') return;
    let ultimo=expressao.slice(-1);
    if(['+','-','*','/','%'].includes(ultimo)){
        expressao=expressao.slice(0,-1)+op;
    }else{
        expressao+=op;
    }
    atualizarTela();
}

function adicionarParenteses(p){
    expressao+=p;
    atualizarTela();
}

function calcular(){
    try{
        let expr=expressao.replace(/x/g,'*').replace(/÷/g,'/');
        let resultado=eval(expr);
        let resultadoStr=resultado.toString();
        adicionarAoHistorico(expressao,resultadoStr);
        expressao=resultadoStr;
        atualizarTela();
        mostrarToast("Conta salva no histórico!");
    }catch(e){
        mostrarToast("Erro na conta!");
    }
}

function limpar(){
    expressao='';
    atualizarTela();
}

function apagarUltimo(){
    expressao=expressao.slice(0,-1);
    atualizarTela();
}

function abrirModalHistorico(){
    let modal=document.createElement('div');
    modal.className='modal-historico';
    let html=`
        <div class="modal-conteudo">
            <h3>📜 HISTÓRICO DE CONTAS</h3>
            <div class="lista-historico-modal" id="listaHistoricoModal"></div>
            <button class="btn-limpar-modal" id="limparHistoricoModalBtn">🗑️ LIMPAR HISTÓRICO</button>
            <button class="btn-fechar-modal" id="fecharModalBtn">FECHAR</button>
        </div>
    `;
    modal.innerHTML=html;
    document.body.appendChild(modal);
    
    function atualizarListaModal(){
        let container=document.getElementById('listaHistoricoModal');
        if(!container) return;
        if(historico.length===0){
            container.innerHTML='<div style="text-align:center;color:#6a9a4a;padding:20px;">Nenhuma conta no histórico</div>';
            return;
        }
        let htmlLista='';
        for(let i=0;i<historico.length;i++){
            let item=historico[i];
            htmlLista+=`<div class="item-historico-modal" data-index="${i}"><div class="item-conta">${escapeHtml(item.conta)}</div><div class="item-resultado">= ${escapeHtml(item.resultado)}</div></div>`;
        }
        container.innerHTML=htmlLista;
        document.querySelectorAll('.item-historico-modal').forEach(el=>{
            el.addEventListener('click',function(){
                let idx=parseInt(this.getAttribute('data-index'));
                let item=historico[idx];
                if(item){
                    expressao=item.conta;
                    atualizarTela();
                    modal.remove();
                    mostrarToast("Conta carregada: "+item.conta);
                }
            });
        });
    }
    atualizarListaModal();
    document.getElementById('fecharModalBtn').onclick=()=>modal.remove();
    document.getElementById('limparHistoricoModalBtn').onclick=()=>{
        if(confirm("Limpar todo o histórico?")){
            historico=[];
            salvarHistorico();
            atualizarListaModal();
            mostrarToast("Histórico limpo!");
        }
    };
}

document.querySelectorAll('[data-num]').forEach(btn=>{
    btn.addEventListener('click',()=>{ adicionarNumero(btn.getAttribute('data-num')); });
});
document.querySelectorAll('[data-op]').forEach(btn=>{
    btn.addEventListener('click',()=>{ adicionarOperador(btn.getAttribute('data-op')); });
});
document.querySelectorAll('[data-parenteses]').forEach(btn=>{
    btn.addEventListener('click',()=>{ adicionarParenteses(btn.getAttribute('data-parenteses')); });
});
document.querySelector('[data-acao="igual"]').addEventListener('click',()=>{ calcular(); });
document.querySelector('[data-acao="limpar"]').addEventListener('click',()=>{ limpar(); });
document.querySelector('[data-acao="back"]').addEventListener('click',()=>{ apagarUltimo(); });
document.getElementById('abrirHistoricoBtn').addEventListener('click',()=>{ abrirModalHistorico(); });

// ========== CLIMA - CORRIGIDO E PADRONIZADO ==========
const CLIMA_CODIGOS={
    0:['Céu limpo','☀️'],1:['Predominantemente limpo','🌤️'],2:['Parcialmente nublado','⛅'],3:['Nublado','☁️'],
    45:['Névoa','🌫️'],48:['Névoa com geada','🌫️'],
    51:['Garoa fraca','🌦️'],53:['Garoa moderada','🌦️'],55:['Garoa intensa','🌧️'],
    61:['Chuva fraca','🌧️'],63:['Chuva moderada','🌧️'],65:['Chuva forte','🌧️'],
    71:['Neve fraca','🌨️'],73:['Neve moderada','🌨️'],75:['Neve forte','❄️'],
    80:['Pancadas fracas','🌦️'],81:['Pancadas moderadas','🌧️'],82:['Pancadas fortes','⛈️'],
    95:['Trovoada','⛈️'],96:['Trovoada com granizo','⛈️'],99:['Trovoada com granizo forte','⛈️']
};
function climaInfo(code){ return CLIMA_CODIGOS[code]||['Condição não identificada','🌡️']; }
let climaCarregado=false;
function setClimaStatus(msg){ let el=document.getElementById('climaStatus'); if(el) el.innerText=msg; }
function salvarLocalizacaoClima(loc){ try{ localStorage.setItem('agtech_clima_local',JSON.stringify(loc)); }catch(e){} }
function carregarLocalizacaoClima(){ try{ let s=localStorage.getItem('agtech_clima_local'); return s?JSON.parse(s):null; }catch(e){ return null; } }
function montarNomeCidade(r){ let partes=[r.name]; if(r.admin1) partes.push(r.admin1); if(r.country) partes.push(r.country); return partes.join(', '); }

async function buscarClima(lat,lon,nomeLocal){
    setClimaStatus('🔄 Carregando previsão para ' + nomeLocal + '...');
    document.getElementById('climaResultados').innerHTML='';
    try{
        let url='https://api.open-meteo.com/v1/forecast?latitude='+lat+'&longitude='+lon
            +'&current=temperature_2m,relative_humidity_2m,precipitation,weather_code,wind_speed_10m'
            +'&daily=weather_code,temperature_2m_max,temperature_2m_min,precipitation_sum'
            +'&timezone=auto&forecast_days=5';
        let resp=await fetch(url);
        if(!resp.ok) throw new Error('resposta inválida');
        let dados=await resp.json();
        renderClimaAtual(dados.current,nomeLocal);
        renderPrevisao(dados.daily);
        salvarLocalizacaoClima({lat:lat,lon:lon,nome:nomeLocal});
        climaCarregado=true;
        setClimaStatus('✅ Atualizado agora • ' + nomeLocal);
    }catch(e){ setClimaStatus('❌ Não foi possível carregar a previsão.'); }
}

function renderClimaAtual(cur,nome){
    let info=climaInfo(cur.weather_code);
    let html='<div class="clima-atual-local">📍 '+escapeHtml(nome)+'</div>'
        +'<div class="clima-atual-icone">'+info[1]+'</div>'
        +'<div class="clima-atual-temp">'+Math.round(cur.temperature_2m)+'°C</div>'
        +'<div class="clima-atual-desc">'+info[0]+'</div>'
        +'<div class="clima-atual-detalhes">'
        +'<div class="clima-detalhe"><div class="clima-detalhe-label">💧 UMIDADE</div><div class="clima-detalhe-valor">'+cur.relative_humidity_2m+'%</div></div>'
        +'<div class="clima-detalhe"><div class="clima-detalhe-label">💨 VENTO</div><div class="clima-detalhe-valor">'+Math.round(cur.wind_speed_10m)+' km/h</div></div>'
        +'<div class="clima-detalhe"><div class="clima-detalhe-label">🌧️ CHUVA</div><div class="clima-detalhe-valor">'+cur.precipitation+' mm</div></div>'
        +'</div>';
    let box=document.getElementById('climaAtual');
    box.innerHTML=html;
    box.style.display='block';
}

function renderPrevisao(daily){
    let dias='';
    for(let i=0;i<daily.time.length;i++){
        let info=climaInfo(daily.weather_code[i]);
        let d=new Date(daily.time[i]+'T00:00:00');
        let nomeDia=(i===0)?'HOJE':d.toLocaleDateString('pt-BR',{weekday:'short'}).replace('.','').toUpperCase();
        dias+='<div class="clima-dia">'
            +'<div class="clima-dia-nome">'+nomeDia+'</div>'
            +'<div class="clima-dia-icone">'+info[1]+'</div>'
            +'<div class="clima-dia-temp"><span class="max">'+Math.round(daily.temperature_2m_max[i])+'°</span> / <span class="min">'+Math.round(daily.temperature_2m_min[i])+'°</span></div>'
            +'<div class="clima-dia-chuva">💧 '+daily.precipitation_sum[i]+' mm</div>'
            +'</div>';
    }
    document.getElementById('climaPrevisao').innerHTML='<div class="clima-previsao-titulo">📅 PRÓXIMOS DIAS</div><div class="clima-previsao-grid">'+dias+'</div>';
}

async function buscarCidade(nome){
    if(!nome||!nome.trim()){ setClimaStatus('Digite o nome de uma cidade para buscar.'); return; }
    setClimaStatus('🔍 Procurando "'+nome.trim()+'"...');
    document.getElementById('climaResultados').innerHTML='';
    document.getElementById('climaAtual').style.display='none';
    document.getElementById('climaPrevisao').innerHTML='';
    try{
        let url='https://geocoding-api.open-meteo.com/v1/search?name='+encodeURIComponent(nome.trim())+'&count=5&language=pt&format=json';
        let resp=await fetch(url);
        let dados=await resp.json();
        if(!dados.results||!dados.results.length){ setClimaStatus('Cidade não encontrada.'); return; }
        if(dados.results.length===1){
            let r=dados.results[0];
            buscarClima(r.latitude,r.longitude,montarNomeCidade(r));
        }else{
            mostrarOpcoesCidade(dados.results);
        }
    }catch(e){ setClimaStatus('Erro ao procurar a cidade.'); }
}

function mostrarOpcoesCidade(results){
    setClimaStatus('Encontrei mais de uma cidade. Escolha qual:');
    let html='';
    for(let i=0;i<results.length;i++){
        html+='<div class="clima-opcao" data-idx="'+i+'">📍 '+escapeHtml(montarNomeCidade(results[i]))+'</div>';
    }
    let cont=document.getElementById('climaResultados');
    cont.innerHTML=html;
    cont.querySelectorAll('.clima-opcao').forEach(el=>{
        el.addEventListener('click',function(){
            let r=results[parseInt(this.getAttribute('data-idx'))];
            buscarClima(r.latitude,r.longitude,montarNomeCidade(r));
        });
    });
}

async function nomeDaLocalizacao(lat,lon){
    try{
        let url='https://api.bigdatacloud.net/data/reverse-geocode-client?latitude='+lat+'&longitude='+lon+'&localityLanguage=pt';
        let resp=await fetch(url);
        let d=await resp.json();
        let cidade=d.city||d.locality||d.principalSubdivision;
        if(cidade&&d.principalSubdivision&&cidade!==d.principalSubdivision){ return cidade+' - '+d.principalSubdivision; }
        return cidade||'Minha localização';
    }catch(e){ return 'Minha localização'; }
}

function usarMinhaLocalizacao(){
    if(!navigator.geolocation){ setClimaStatus('Seu dispositivo não fornece localização.'); return; }
    setClimaStatus('📍 Solicitando sua localização...');
    navigator.geolocation.getCurrentPosition(
        async function(pos){
            let lat=pos.coords.latitude,lon=pos.coords.longitude;
            let nome=await nomeDaLocalizacao(lat,lon);
            buscarClima(lat,lon,nome);
        },
        function(err){
            if(err.code===1) setClimaStatus('Permissão negada. Busque pela cidade.');
            else setClimaStatus('Não consegui obter a localização.');
        }
    );
}

function abrirClima(){
    if(climaCarregado) return;
    let cache=carregarLocalizacaoClima();
    if(cache&&cache.lat){ buscarClima(cache.lat,cache.lon,cache.nome); }
    else{ setClimaStatus('🌎 Use sua localização ou busque uma cidade para ver a previsão.'); }
}

document.getElementById('climaBuscarBtn').addEventListener('click',function(){ buscarCidade(document.getElementById('climaCidadeInput').value); });
document.getElementById('climaCidadeInput').addEventListener('keypress',function(e){ if(e.key==='Enter') buscarCidade(e.target.value); });
document.getElementById('climaLocalBtn').addEventListener('click',usarMinhaLocalizacao);
document.querySelector('[data-tab="tabClima"]').addEventListener('click',abrirClima);

// ========== SISTEMA DE AUTENTICAÇÃO ==========
const DB_NAME='AgTechDB';
const DB_VERSION=1;
let db=null;
let currentUser=null;
let userActions=[];

function openDB(){
    return new Promise((resolve,reject)=>{
        let req=indexedDB.open(DB_NAME,DB_VERSION);
        req.onerror=()=>reject(req.error);
        req.onsuccess=()=>{ db=req.result; resolve(db); };
        req.onupgradeneeded=(e)=>{
            let d=e.target.result;
            if(!d.objectStoreNames.contains('users')){
                let s=d.createObjectStore('users',{keyPath:'id'});
                s.createIndex('login','login',{unique:true});
            }
            if(!d.objectStoreNames.contains('acoes')){
                d.createObjectStore('acoes',{keyPath:'id'}).createIndex('userId','userId',{unique:false});
            }
        };
    });
}

async function loginExists(login){
    let s=db.transaction('users','readonly').objectStore('users');
    let idx=s.index('login');
    return new Promise(resolve=>{
        let req=idx.get(login.trim().toLowerCase());
        req.onsuccess=()=>resolve(!!req.result);
    });
}

async function createUser(nome,login,password){
    let ll=login.trim().toLowerCase();
    if(await loginExists(ll)) throw new Error("Email/telefone já cadastrado");
    if(password.length<6) throw new Error("Senha mínimo 6 caracteres");
    if(!nome.trim()) throw new Error("Informe seu nome");
    let newUser={id:Date.now(),nome:nome.trim(),login:ll,password:btoa(password)};
    let s=db.transaction('users','readwrite').objectStore('users');
    await new Promise((resolve,reject)=>{
        let req=s.add(newUser);
        req.onsuccess=()=>resolve();
        req.onerror=()=>reject(req.error);
    });
    return newUser;
}

async function authenticateUser(login,password){
    let ll=login.trim().toLowerCase();
    let s=db.transaction('users','readonly').objectStore('users');
    let idx=s.index('login');
    return new Promise(resolve=>{
        let req=idx.get(ll);
        req.onsuccess=()=>{
            let u=req.result;
            if(u && u.password===btoa(password)){ resolve(u); }
            else{ resolve(null); }
        };
    });
}

async function getUserById(uid){
    let s=db.transaction('users','readonly').objectStore('users');
    return new Promise(resolve=>{
        let req=s.get(uid);
        req.onsuccess=()=>resolve(req.result);
    });
}

async function loadUserActions(uid){
    let s=db.transaction('acoes','readonly').objectStore('acoes');
    let idx=s.index('userId');
    return new Promise(resolve=>{
        let items=[];
        let req=idx.openCursor(IDBKeyRange.only(uid));
        req.onsuccess=e=>{
            let c=e.target.result;
            if(c){
                items.push(c.value);
                c.continue();
            }else{
                items.sort((a,b)=>new Date(a.data)-new Date(b.data));
                resolve(items);
            }
        };
    });
}

async function saveActionToDB(uid, acao){
    let s=db.transaction('acoes','readwrite').objectStore('acoes');
    let newAction={...acao, userId:uid, id:Date.now()};
    await new Promise((resolve,reject)=>{
        let req=s.add(newAction);
        req.onsuccess=()=>resolve(newAction);
        req.onerror=()=>reject(req.error);
    });
    return newAction;
}

async function deleteAnotacao(id){
    return new Promise((resolve,reject)=>{
        let s=db.transaction('acoes','readwrite').objectStore('acoes');
        let req=s.delete(id);
        req.onsuccess=()=>resolve();
        req.onerror=()=>reject(req.error);
    });
}

async function updateAnotacao(anotacao){
    let s=db.transaction('acoes','readwrite').objectStore('acoes');
    return new Promise((resolve,reject)=>{
        let req=s.put(anotacao);
        req.onsuccess=()=>resolve();
        req.onerror=()=>reject(req.error);
    });
}

function formatarDataBr(dataISO){
    if(!dataISO) return "";
    let p=dataISO.split('-');
    return p[2]+'/'+p[1]+'/'+p[0];
}

async function atualizarInterface(){
    if(!currentUser) return;
    userActions=await loadUserActions(currentUser.id);
    renderizarAcoes();
    document.getElementById('totalRegistros').innerText=userActions.length;
}

function renderizarAcoes(){
    let container=document.getElementById('acoesContainer');
    if(!userActions.length){
        container.innerHTML='<div class="empty-state">Nenhuma anotação registrada</div>';
        return;
    }
    let html='';
    for(let i=0;i<userActions.length;i++){
        let a=userActions[i];
        html+=`<div class="action-item" data-id="${a.id}">
            <div class="action-header">
                <span class="action-type">${escapeHtml(a.tipo)}</span>
                <span>${escapeHtml(a.data)}</span>
            </div>
            <div style="font-weight:600;color:#c8e6b5">${escapeHtml(a.cultura)}${a.area?' | '+escapeHtml(a.area):''}</div>
            <div style="font-size:.8rem;color:#a0c890">${escapeHtml(a.detalhes||"Sem observações")}</div>
            <div style="font-size:.7rem;color:#c9a03d">${a.custo?('R$ '+parseFloat(a.custo).toFixed(2)):''}</div>
        </div>`;
    }
    container.innerHTML=html;
    let items=document.querySelectorAll('.action-item');
    for(let i=0;i<items.length;i++){
        items[i].addEventListener('click',function(){
            let id=parseInt(this.getAttribute('data-id'));
            let anotacao=userActions.find(act=>act.id===id);
            if(anotacao) abrirModalAnotacao(anotacao);
        });
    }
}

function abrirModalAnotacao(anotacao){
    let modal=document.createElement('div');
    modal.className='modal-anotacao';
    let html=`<div class="modal-conteudo">
        <h3>${escapeHtml(anotacao.tipo)} - ${escapeHtml(anotacao.cultura)}</h3>
        <div class="opcao-editar" id="editarAnotacaoBtn">✏️ EDITAR ANOTAÇÃO</div>
        <div class="opcao-excluir" id="excluirAnotacaoBtn">🗑️ EXCLUIR ANOTAÇÃO</div>
        <div class="opcao-voltar" id="fecharModalAnotacaoBtn">VOLTAR</div>
    </div>`;
    modal.innerHTML=html;
    document.body.appendChild(modal);
    document.getElementById('fecharModalAnotacaoBtn').onclick=()=>modal.remove();
    document.getElementById('editarAnotacaoBtn').onclick=()=>{ abrirModalEdicao(anotacao); modal.remove(); };
    document.getElementById('excluirAnotacaoBtn').onclick=async()=>{
        if(confirm("Tem certeza que deseja excluir esta anotação?")){
            await deleteAnotacao(anotacao.id);
            modal.remove();
            await atualizarInterface();
            mostrarToast("Anotação excluída!");
        }
    };
}

function abrirModalEdicao(anotacao){
    let modal=document.createElement('div');
    modal.className='modal-anotacao';
    let opcoesTipo=['Plantio','Irrigação','Adubação','Pulverização','Colheita','Controle de Pragas','Preparo do Solo','Tratamento de Sementes','Raleamento de Solo','Inspeção de Solo'];
    let opcoesHtml='';
    for(let i=0;i<opcoesTipo.length;i++){
        let selected=(opcoesTipo[i]===anotacao.tipo)?'selected':'';
        opcoesHtml+=`<option ${selected}>${opcoesTipo[i]}</option>`;
    }
    let html=`<div class="modal-conteudo">
        <h3>EDITAR ANOTAÇÃO</h3>
        <div class="form-editar">
            <div class="form-group"><label>TIPO DE ATIVIDADE</label><select id="editTipo">${opcoesHtml}</select></div>
            <div class="form-group"><label>ESPECIFICAÇÃO</label><input type="text" id="editCultura" value="${escapeHtml(anotacao.cultura)}"></div>
            <div class="form-group"><label>ÁREA</label><input type="text" id="editArea" value="${escapeHtml(anotacao.area||'')}"></div>
            <div class="form-group"><label>DATA</label><input type="date" id="editData" value="${anotacao.data}"></div>
            <div class="form-group"><label>OBSERVAÇÕES</label><textarea id="editDetalhes" rows="4" style="min-height:100px;">${escapeHtml(anotacao.detalhes||'')}</textarea></div>
            <div class="form-group"><label>CUSTO (R$)</label><input type="number" id="editCusto" step="0.01" value="${anotacao.custo||0}"></div>
            <div class="modal-botoes">
                <button class="btn-cancelar-modal" id="btnCancelarEdicao">CANCELAR</button>
                <button class="btn-salvar-modal" id="btnSalvarEdicao">SALVAR</button>
            </div>
        </div>
    </div>`;
    modal.innerHTML=html;
    document.body.appendChild(modal);
    document.getElementById('btnCancelarEdicao').onclick=()=>modal.remove();
    document.getElementById('btnSalvarEdicao').onclick=async()=>{
        let novoTipo=document.getElementById('editTipo').value;
        let novaCultura=document.getElementById('editCultura').value.trim();
        let novaArea=document.getElementById('editArea').value.trim();
        let novaData=document.getElementById('editData').value;
        let novosDetalhes=document.getElementById('editDetalhes').value.trim();
        let novoCusto=parseFloat(document.getElementById('editCusto').value)||0;
        if(!novaCultura||!novaData){ alert("Preencha especificação e data"); return; }
        let anotacaoAtualizada={...anotacao, tipo:novoTipo, cultura:novaCultura, area:novaArea, data:novaData, detalhes:novosDetalhes, custo:novoCusto, id:anotacao.id, userId:anotacao.userId};
        await updateAnotacao(anotacaoAtualizada);
        modal.remove();
        await atualizarInterface();
        mostrarToast("Anotação atualizada!");
    };
}

async function registrarAcao(){
    if(!currentUser) return;
    let tipo=document.getElementById('acaoTipo').value;
    let especificacao=document.getElementById('culturaInput').value.trim();
    let area=document.getElementById('areaInput').value.trim();
    let data=document.getElementById('dataAcao').value;
    let detalhes=document.getElementById('detalhesAcao').value.trim();
    let custo=parseFloat(document.getElementById('custoAcao').value)||0;
    if(!especificacao||!data){ alert("Preencha especificação e data"); return; }
    await saveActionToDB(currentUser.id,{tipo:tipo, cultura:especificacao, area:area, data:data, detalhes:detalhes, custo:custo});
    await atualizarInterface();
    document.getElementById('detalhesAcao').value="";
    document.getElementById('custoAcao').value="";
    document.getElementById('areaInput').value="";
    let amanha=new Date();
    amanha.setDate(amanha.getDate()+1);
    document.getElementById('dataAcao').value=amanha.toISOString().split('T')[0];
    mostrarToast("Anotação salva com sucesso!");
}

function salvarSessao(usuarioId, login, manter){
    let sessao=JSON.stringify({userId:usuarioId, login:login, timestamp:Date.now()});
    if(manter){ localStorage.setItem('agtech_session',sessao); }
    else{ sessionStorage.setItem('agtech_session',sessao); }
}

function carregarSessao(){
    let s=localStorage.getItem('agtech_session');
    if(!s) s=sessionStorage.getItem('agtech_session');
    if(s){ try{ return JSON.parse(s); }catch(e){ return null; } }
    return null;
}

function limparSessao(){
    localStorage.removeItem('agtech_session');
    sessionStorage.removeItem('agtech_session');
}

async function fazerLogin(login,password,manter){
    let u=await authenticateUser(login,password);
    if(u){
        currentUser=u;
        document.getElementById('userDisplayName').innerHTML=currentUser.nome;
        salvarSessao(currentUser.id,currentUser.login,manter);
        await atualizarInterface();
        document.getElementById('authScreen').style.display='none';
        document.getElementById('dashboardApp').style.display='block';
        document.getElementById('keepInfo').style.display='flex';
        return true;
    }
    return false;
}

async function verificarSessao(){
    let sessao=carregarSessao();
    if(sessao&&sessao.userId){
        let user=await getUserById(sessao.userId);
        if(user){
            currentUser=user;
            document.getElementById('userDisplayName').innerHTML=currentUser.nome;
            await atualizarInterface();
            document.getElementById('authScreen').style.display='none';
            document.getElementById('dashboardApp').style.display='block';
            document.getElementById('keepInfo').style.display='flex';
            return true;
        }
    }
    return false;
}

function logoutCompleto(){
    currentUser=null;
    limparSessao();
    document.getElementById('dashboardApp').style.display='none';
    document.getElementById('authScreen').style.display='flex';
    document.getElementById('authLogin').value="";
    document.getElementById('authPassword').value="";
    document.getElementById('manterConectado').checked=true;
    isLoginMode=true;
    aplicarModoAuth();
}

// ========== EVENTOS DE AUTENTICAÇÃO ==========
let isLoginMode=true;
let as=document.getElementById('authScreen');
let dash=document.getElementById('dashboardApp');
let authTitle=document.getElementById('authTitle');
let authSubtitle=document.getElementById('authSubtitle');
let loginFields=document.getElementById('loginFields');
let registerFields=document.getElementById('registerFields');
let authActionBtn=document.getElementById('authActionBtn');
let switchLink=document.getElementById('switchLink');
let switchText=document.getElementById('switchText');
let authMessage=document.getElementById('authMessage');

function showMessage(msg,isError=true){
    authMessage.innerText=msg;
    authMessage.className=isError?'error-msg':'success-msg';
    authMessage.style.display='block';
    setTimeout(()=>authMessage.style.display='none',4000);
}

function aplicarModoAuth(){
    if(isLoginMode){
        authTitle.innerText="Acessar AgTech";
        authSubtitle.innerText="Sistema de gestão para o agricultor";
        authActionBtn.innerText="Entrar";
        switchText.innerText="Não tem conta?";
        switchLink.innerText="Criar conta";
        loginFields.style.display="block";
        registerFields.style.display="none";
    }else{
        authTitle.innerText="Criar conta";
        authSubtitle.innerText="Cadastre-se para começar";
        authActionBtn.innerText="Cadastrar";
        switchText.innerText="Já tem conta?";
        switchLink.innerText="Fazer login";
        loginFields.style.display="none";
        registerFields.style.display="block";
    }
}

switchLink.onclick=()=>{
    isLoginMode=!isLoginMode;
    aplicarModoAuth();
};

authActionBtn.onclick=async()=>{
    await openDB();
    if(isLoginMode){
        let l=document.getElementById('authLogin').value;
        let p=document.getElementById('authPassword').value;
        let manter=document.getElementById('manterConectado').checked;
        if(!l||!p){ showMessage("Preencha todos os campos"); return; }
        let sucesso=await fazerLogin(l,p,manter);
        if(!sucesso) showMessage("Usuário ou senha inválidos");
    }else{
        let n=document.getElementById('regNome').value;
        let l=document.getElementById('regLogin').value;
        let p=document.getElementById('regPassword').value;
        let c=document.getElementById('regConfirmPassword').value;
        if(!n||!l||!p){ showMessage("Preencha todos os campos"); return; }
        if(p!==c){ showMessage("Senhas não coincidem"); return; }
        if(p.length<6){ showMessage("Senha mínimo 6 caracteres"); return; }
        try{
            let nu=await createUser(n,l,p);
            currentUser=nu;
            document.getElementById('userDisplayName').innerHTML=currentUser.nome;
            await atualizarInterface();
            document.getElementById('authScreen').style.display='none';
            document.getElementById('dashboardApp').style.display='block';
            document.getElementById('keepInfo').style.display='flex';
            showMessage("Conta criada!",false);
        }catch(e){ showMessage(e.message); }
    }
};

document.getElementById('logoutBtn').onclick=()=>logoutCompleto();
document.getElementById('sairContaBtn').onclick=()=>logoutCompleto();
document.getElementById('btnSalvarAcao').addEventListener('click',registrarAcao);

window.fecharAlerta=()=>{};
window.togglePassword=togglePassword;

document.querySelectorAll('.tab-btn').forEach(btn=>{
    btn.addEventListener('click',function(){
        const tabId=this.getAttribute('data-tab');
        document.querySelectorAll('.tab-btn').forEach(b=>b.classList.remove('active'));
        document.querySelectorAll('.tab-content').forEach(c=>c.classList.remove('active'));
        this.classList.add('active');
        document.getElementById(tabId).classList.add('active');
    });
});

carregarHistorico();

(async()=>{
    await openDB();
    let amanha=new Date();
    amanha.setDate(amanha.getDate()+1);
    document.getElementById('dataAcao').value=amanha.toISOString().split('T')[0];
    await verificarSessao();
})();
</script>
</body>
</html>
