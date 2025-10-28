# DZ Server Installer

Instalador automatizado para servidores **DZ** (baseado em DayZ Server).  
Desenvolvido para simplificar toda a configuração do servidor local, incluindo:
- Instalação do SteamCMD diretamente na pasta do servidor
- Download automático de mods essenciais (CF, VPPAdminTools)
- Criação automática do arquivo `start_server.bat`
- Sistema de licença reforçado, vinculado ao hardware apenas após a instalação
- Interface moderna feita com Python (CustomTkinter)

---

## ⚙️ Requisitos
- Windows 10 ou superior
- Python 3.12+
- Módulos: `customtkinter`, `cryptography`

---

## 🧭 Como usar
1. Execute o arquivo **`DZServerInstaller_2.6.exe`**
2. Ative sua licença `.lic`
3. Escolha a pasta de instalação e configure as opções do servidor
4. Aguarde a instalação completa
5. O sistema criará o atalho do servidor e vinculará sua licença automaticamente

---

## 📦 Estrutura do projeto
