# 🦞 OpenClaw — Instalação Segura em Ambiente Local (WSL2)

Este repositório documenta o processo de **instalação e configuração segura do OpenClaw** em um PC Windows, utilizando **WSL2 (Ubuntu)**.

O objetivo é **estudo e experimentação**, mantendo:
- isolamento do sistema operacional principal
- mínimo risco de exposição
- controle total sobre dados, sessões e credenciais

---

## 🎯 Objetivos do setup

- Executar o OpenClaw de forma **local e isolada**
- Evitar exposição de portas ou serviços na rede
- Manter credenciais protegidas
- Permitir integrações (ex: WhatsApp) para estudo
- Facilitar limpeza, reset e evolução futura (cloud)

---

## 🧱 Arquitetura adotada

Windows 10/11
└── WSL2 (Ubuntu)
├── Node.js (via NVM)
├── OpenClaw Gateway (local)
├── Configurações e credenciais locais
└── Integrações (WhatsApp, etc.)


Características:
- Gateway **local**
- Bind apenas em `127.0.0.1`
- Autenticação por token
- Nenhuma exposição externa

---

## 📋 Pré-requisitos

- Windows 10 (21H2+) ou Windows 11
- Virtualização habilitada no BIOS
- Acesso de administrador no Windows
- Conta OpenAI (para uso de LLM)

---

## 1️⃣ Instalação do WSL2

No **PowerShell (Administrador)**:

```powershell
wsl --install
Após reiniciar o computador:

O Ubuntu será iniciado automaticamente

Crie um usuário e senha Linux

Verifique a instalação:

wsl --status
2️⃣ Preparação do Ubuntu (WSL)
Atualize o sistema:

sudo apt update && sudo apt upgrade -y
Instale dependências básicas:

sudo apt install -y curl ca-certificates
3️⃣ Instalação do Node.js (via NVM)
⚠️ Não utilize apt install nodejs (versão desatualizada).

Instale o NVM:

curl -fsSL https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
source ~/.bashrc
Instale o Node LTS:

nvm install --lts
nvm use --lts
Verifique:

node -v
npm -v
4️⃣ Instalação do OpenClaw
Instale o OpenClaw globalmente:

npm install -g openclaw@latest
Verifique a instalação:

openclaw --version
5️⃣ Diagnóstico inicial
Execute o diagnóstico:

openclaw doctor
Durante o wizard, sempre escolha:

Gateway: local

Bind: 127.0.0.1 (loopback)

Autenticação: token

Criar diretórios em ~/.openclaw: Yes

Ajustar permissões para 700: Yes

6️⃣ Segurança de diretórios
Garanta permissões restritas:

chmod 700 ~/.openclaw
chmod 700 ~/.openclaw/credentials
7️⃣ Instalação do Gateway como serviço (user)
Habilite o gateway como serviço do usuário:

systemctl --user daemon-reload
systemctl --user enable --now openclaw-gateway
Verifique o status:

openclaw status
Resultado esperado:

Gateway: local · reachable · loopback · auth token
8️⃣ Acesso ao Dashboard
Gere a URL do dashboard:

openclaw dashboard
Abra no navegador do Windows:

http://127.0.0.1:18789/
⚠️ Utilize a URL com token gerada pelo comando.

9️⃣ Integração com WhatsApp (uso educacional)
Adicione um canal:

openclaw channels add
Escolha:

WhatsApp (QR link)

Informe:

ID da conta (ex: main)

Número no formato E.164

Exemplo:

+5511999999999
No celular:

WhatsApp → Configurações → Dispositivos conectados → Conectar dispositivo
Escaneie o QR Code exibido no terminal.

🔐 Boas práticas de segurança
✔ Executar tudo dentro do WSL

✔ Gateway local (127.0.0.1)

✔ Não expor portas externas

✔ Não versionar ~/.openclaw

✔ Não usar WhatsApp corporativo ou crítico

✔ Utilizar apenas para estudo

❗ Comportamento esperado
PC desligado → OpenClaw para

PC ligado + abrir Ubuntu → Gateway sobe automaticamente

WhatsApp pode exigir novo QR após reinício (comportamento normal)

🧠 Observações sobre LLM (OpenAI)
Modelos Codex / Reasoning exigem organização verificada

Para estudo, utilize modelos de chat padrão

