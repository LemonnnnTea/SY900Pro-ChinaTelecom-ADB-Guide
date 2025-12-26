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

# 🛠 Tutoriel pratique (SY900Pro – Version China Telecom, sans flash)

> Appareil cible : SY900Pro (RK3528) – Version China Telecom  
> Principe : utiliser **Dangbei Launcher pour remplacer l’interface par défaut + activer ADB + geler les applications système**

---

## 🚀 Version simplifiée (pour utilisateurs avancés)

1. Installer **Dangbei Launcher** → lancer → activer « démarrage automatique » pour remplacer l’interface China Telecom  
2. Installer **ZNAdbSettings** → activer ADB  
3. Via ADB, geler l’interface China Telecom et les services de mise à jour  
4. Terminé, la box est complètement débloquée  

---

## 📦 Versions de l’appareil

Le SY900Pro XuanYing QingYun est disponible en deux variantes :

| Version | RAM | Stockage | Flash possible |
|---------|-----|----------|----------------|
| Version Mobile | 2G | 16G | Oui |
| Version China Telecom | 2G | 8G | ❌ Non (flasher la version Mobile provoque un redémarrage infini) |

👉 Ce tutoriel **s’applique uniquement à la version China Telecom**

---

## ⚠️ Recommandations réseau (très important)

Lors de la première utilisation :

> **Connectez la box à un réseau Wi-Fi sans Internet**

Raisons :

- Pas de connexion : le système affichera constamment un message « Connectez-vous à Internet », ce qui gêne l’installation  
- Avec connexion : le système peut télécharger des mises à jour automatiques et bloquer cette méthode  

Conseil : utiliser un hotspot mobile avec les données désactivées.

---

## 🖥 Étape 1 : Installer Dangbei Launcher (étape clé)

Version testée et fonctionnelle :

> Matériel v2.0 / App v1.7.5  

Copiez l’APK **Dangbei Launcher** sur une clé USB et insérez-la dans la box.

Dans l’interface China Telecom d’origine :

```

Appuyer sur la touche 【Paramètres】 de la télécommande
→ Informations de l’appareil
→ Média local
→ Ouvrir la clé USB
→ Sélectionner DangbeiLauncher.apk
→ Installer

```

### ⚠️ Très important !

Après l’installation :

> **Vous devez cliquer sur « Ouvrir »**  
> **Ne cliquez pas sur « Terminé »**  

Si vous avez cliqué sur « Terminé », réinstallez simplement l’application.

---

## 🧩 Définir Dangbei comme lanceur au démarrage

Après avoir ouvert Dangbei Launcher :

```

Dangbei Launcher → Paramètres → Démarrage automatique → Activer

```

Redémarrez la box et vérifiez :

> La box démarre directement sur Dangbei Launcher, et non plus sur l’interface China Telecom

---

## 🔧 Étape 2 : Activer ADB

L’option ADB n’est pas disponible dans les paramètres système.  
Il faut utiliser un outil tiers.

Installer l’APK :

> **ZNAdbSettings**

Ouvrez l’application et cochez :

```

Activer le mode debug ADB

```

La box peut maintenant être contrôlée via ADB.

---

## 🧑‍💻 Outils ADB disponibles

- Sur smartphone : **甲壳虫 ADB Assistant**  
- Sur PC : **Happy TV Assistant**

Connectez-vous à l’adresse IP de la box.

---

## ❄ Étape 3 : Geler les applications système China Telecom (essentiel)

Après connexion via ADB, geler les applications suivantes :

---

### 1️⃣ Lanceur par défaut China Telecom

| Élément | Valeur |
|---------|-------|
| Nom de l’application | IPTV-SC |
| Package | `com.staryea.sclauncher` |
| Activity | `com.staryea.sclauncher.SplashActivity` |
| Chemin | `/system/app/S_IPTV_Launcher_1.7.2_202403221940_sign/...apk` |

👉 C’est le lanceur China Telecom, il doit être gelé.

---

### 2️⃣ Assistant de démarrage

| Élément | Valeur |
|---------|-------|
| Package | `com.android.amt.setupwizard` |
| Activity | `com.android.amt.setupwizard.MainActivity` |

---

### 3️⃣ Mise à jour en ligne

| Élément | Valeur |
|---------|-------|
| Package | `com.changhong.selfupdate` |
| Activity | `com.changhong.selfupdate.MainActivity` |

👉 Empêche le système de mettre à jour automatiquement et de verrouiller la box.

---

### 4️⃣ Gestion à distance TR-069

| Élément | Valeur |
|---------|-------|
| Package | `com.amt.itms` |
| Nom de l’application | tr069 |

👉 Service de gestion à distance de l’opérateur, doit être désactivé.

---

Ces applications peuvent être gelées temporairement et désinstallées après vérification de la stabilité du système.

---

## ✅ Résultat final

Votre SY900Pro :

- Ne démarre plus sur l’interface China Telecom  
- Permet l’installation libre d’APK  
- Compatible Google TV / Kodi / TVBox  
- Contrôlable via ADB  
- Devient une véritable Android TV Box standard  

---

## 📌 Tutoriel de référence (post de la communauté)
https://www.znds.com/tv-1259858-24-1.html
