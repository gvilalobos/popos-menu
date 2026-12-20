# Pop!_OS Menu

Menu interativo em Bash (`whiptail`) para facilitar tarefas de manutenção no Pop!_OS. Pode funcionar noutras distros baseadas em Ubuntu, só testei no Pop!_OS.

## Funcionalidades

- **Atualizar sistema:** `apt update`, `apt full-upgrade` e `flatpak update`
- **Limpeza do sistema (submenu):** espaço ocupado em disco, `autoremove`/`autoclean`, cache completa do APT (`apt clean`), logs antigos (`journalctl` com escolha do número de dias), Flatpaks/runtimes não utilizados (`--unused`) e miniaturas com mais de 30 dias
- **Drivers NVIDIA:** mostra o driver ativo (`nvidia-smi`), pacotes instalados, atualizações pendentes no APT e séries mais recentes nos repositórios do Pop!_OS
- **Pop!_OS upgrade:** consulta `pop-upgrade release check`
- **Tailscale:** ligar e desligar a ligação

## Requisitos

- Bash e `whiptail` (normalmente já pré-instalado no Pop!_OS; caso contrário, `sudo apt install whiptail`)
- Algumas opções usam ferramentas específicas (`flatpak`, `nvidia-smi`, `pop-upgrade`, `tailscale`) apenas quando as selecionas

## Instalação

1. Clona o repositório e entra na pasta:

```bash
git clone [https://github.com/HSxD19/popos-menu.git](https://github.com/HSxD19/popos-menu.git)
cd popos-menu
```

2. Cria a pasta `~/.local/bin` (caso ainda não exista), dá permissão de execução e cria a ligação simbólica:

```bash
mkdir -p ~/.local/bin
chmod +x menu
ln -sf "$(pwd)/menu" ~/.local/bin/menu
```

> **Nota:** se ao escrever `menu` num terminal novo surgir *comando não encontrado*, experimenta fechar e voltar a abrir o terminal; 
Se continuar, confirma que `~/.local/bin` está no teu `$PATH` (ou adiciona `alias menu="$HOME/.local/bin/menu"` ao `~/.bashrc`).

## Utilização

```bash
menu
```

Usa as setas `↑`/`↓` e `Enter` para navegar (`Esc` para voltar ou sair).

## Atualizar

Dentro da pasta onde clonaste o repositório:

```bash
cd ~/popos-menu
git pull
```

Como `~/.local/bin/menu` é uma ligação simbólica para o ficheiro no repositório, não é preciso repetir a instalação.

## Desinstalar

```bash
rm ~/.local/bin/menu
```

Depois, se já não precisares dos ficheiros, apaga também a pasta `popos-menu`.
