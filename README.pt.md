
<p align="center">
  🌐 <b>Language</b>:
  <a href="README.md">English</a> |
  <a href="README.cn.md">简体中文</a> |
  <a href="README.tw.md">繁體中文</a> |
  <a href="README.ja.md">日本語</a> |
  <a href="README.ko.md">한국어</a> |
  <a href="README.fr.md">Français</a> |
  <a href="README.pt.md">Português</a>
</p>

---

# 🛠 Tutorial Prático (SY900Pro – Versão China Telecom, sem flash)

> Dispositivo alvo: SY900Pro (RK3528) – Versão China Telecom  
> Conceito principal: **Substituir o launcher padrão pelo Dangbei Launcher + Ativar ADB + Congelar aplicativos do sistema**

---

## 🚀 Versão resumida (para usuários avançados)

1. Instale o **Dangbei Launcher** → Abra → Ative “Inicialização Automática” para substituir o launcher da China Telecom  
2. Instale o **ZNAdbSettings** → Ative o ADB  
3. Use o ADB para congelar o launcher da China Telecom e os serviços de atualização  
4. Concluído, a TV Box está totalmente desbloqueada  

---

## 📦 Versões do dispositivo

O SY900Pro XuanYing QingYun possui duas versões:

| Versão | RAM | Armazenamento | Suporte a flash |
|--------|-----|---------------|----------------|
| Versão Mobile | 2G  | 16G           | Sim             |
| Versão China Telecom | 2G  | 8G            | ❌ Não (flash da versão Mobile causa reinicialização infinita) |

👉 Este tutorial **é apenas para a versão China Telecom**

---

## ⚠️ Recomendações de rede (muito importante)

Na primeira utilização:

> **Conecte a box a uma rede Wi-Fi sem internet**

Razões:

- Sem conexão: o sistema exibirá constantemente “Conecte-se à Internet”, interferindo na instalação  
- Com conexão: o sistema pode baixar atualizações automaticamente e bloquear este método  

Sugestão: use um hotspot de celular com dados móveis desligados.

---

## 🖥 Passo 1: Instalar Dangbei Launcher (passo crítico)

Versão testada:

> Hardware v2.0 / App v1.7.5  

Copie o **APK do Dangbei Launcher** para um pen drive e insira na TV Box.

Na interface original da China Telecom:

```

Pressione o botão 【Configurações】 no controle remoto
→ Informações do dispositivo
→ Mídia local
→ Abrir USB
→ Selecionar DangbeiLauncher.apk
→ Instalar

```

### ⚠️ Muito importante

Após a instalação:

> **Clique em “Abrir” obrigatoriamente**  
> **Não clique em “Concluir”**  

Se clicou em “Concluir”, reinstale o app.

---

## 🧩 Definir Dangbei como launcher padrão

Abra o Dangbei Launcher:

```

Dangbei Launcher → Configurações → Inicialização Automática → Ativar

```

Reinicie a box e verifique:

> A box inicia diretamente no Dangbei Launcher, não na interface da China Telecom

---

## 🔧 Passo 2: Ativar ADB

O sistema não possui opção ADB nos ajustes.  
É necessário um app de terceiros.

Instale o APK:

> **ZNAdbSettings**

Abra e marque:

```

Ativar modo de depuração ADB

```

A TV Box agora pode ser controlada via ADB.

---

## 🧑‍💻 Ferramentas ADB disponíveis

- Celular: **甲壳虫 ADB Assistant**  
- PC: **Happy TV Assistant**

Conecte ao endereço IP da TV Box.

---

## ❄ Passo 3: Congelar aplicativos do sistema China Telecom (essencial)

Após conectar via ADB, congele os seguintes apps:

---

### 1️⃣ Launcher padrão China Telecom

| Item | Valor |
|------|-------|
| Nome do app | IPTV-SC |
| Pacote | `com.staryea.sclauncher` |
| Activity | `com.staryea.sclauncher.SplashActivity` |
| Caminho | `/system/app/S_IPTV_Launcher_1.7.2_202403221940_sign/...apk` |

👉 É o launcher da China Telecom, deve ser congelado

---

### 2️⃣ Assistente de configuração inicial

| Item | Valor |
|------|-------|
| Pacote | `com.android.amt.setupwizard` |
| Activity | `com.android.amt.setupwizard.MainActivity` |

---

### 3️⃣ Atualização online

| Item | Valor |
|------|-------|
| Pacote | `com.changhong.selfupdate` |
| Activity | `com.changhong.selfupdate.MainActivity` |

👉 Evita atualização automática que poderia bloquear a box

---

### 4️⃣ TR-069 Gestão Remota

| Item | Valor |
|------|-------|
| Pacote | `com.amt.itms` |
| Nome do app | tr069 |

👉 Serviço de gerenciamento remoto do operador, deve ser desativado

---

Esses apps podem ser congelados primeiro e removidos após verificar a estabilidade do sistema.

---

## ✅ Resultado final

Sua SY900Pro:

- Não inicia mais na interface China Telecom  
- Permite instalação livre de APKs  
- Compatível com Google TV / Kodi / TVBox  
- Controlável via ADB  
- Funciona como uma Android TV Box padrão  

---

## 📌 Tutorial de referência (post da comunidade)
https://www.znds.com/tv-1259858-24-1.html
