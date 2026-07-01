# Primland Devis Traiteur - Lançamentos Oficiais

Este repositório é público e destinado exclusivamente para hospedar os arquivos de instalação (Releases) do aplicativo **Primland Devis Traiteur**. 

## Como funciona?
O código-fonte do aplicativo é proprietário (fechado) e reside em um repositório privado. No entanto, para que o sistema de atualização automática (Tauri Updater) funcione perfeitamente e sem bloqueios na máquina dos clientes finais, os arquivos instaladores (`.dmg`, `.msi`, `.exe`, `.tar.gz`) e suas respectivas assinaturas de segurança (`.sig`) são automaticamente enviados para cá através de CI/CD sempre que uma nova versão é aprovada e gerada.

A API principal que coordena o fluxo de versões verifica a última *Release* postada aqui para saber se deve liberar o download automático dentro do aplicativo.

## Baixando a Última Versão

Para baixar a versão mais recente manualmente, acesse a aba **[Releases](../../releases/latest)** neste repositório e selecione o arquivo compatível com seu computador:

- **macOS (Processadores M1/M2/M3 - ARM):** `Primland_Devis_Traiteur_mac_arm_vX.X.X.dmg`
- **macOS (Processadores Intel):** `Primland_Devis_Traiteur_mac_x64_vX.X.X.dmg`
- **Windows (64-bits):** `Primland_Devis_Traiteur_win64_vX.X.X.msi` (Recomendado) ou `.exe`

---

## Solução de Problemas na Instalação (macOS)

Como as versões distribuídas aqui não passam pelas assinaturas comerciais e revisões formais da App Store da Apple, o sistema de proteção nativo do macOS (Gatekeeper) adicionará uma etiqueta de "quarentena" no arquivo baixado pela internet.

Ao tentar abrir o aplicativo pela primeira vez, o Mac poderá exibir a seguinte mensagem genérica de erro:
> *"Primland Devis Traiteur" is damaged and can’t be opened. You should eject the disk image.*

Isso é apenas um aviso de segurança por falta de certificado *Apple Developer*. Para resolver isso permanentemente em sua máquina e permitir a execução do aplicativo, siga os 3 passos abaixo:

1. Mova o aplicativo normalmente para dentro da sua pasta **Aplicativos** (`Applications`).
2. Abra o aplicativo **Terminal** (pesquise no Spotlight).
3. Cole o comando abaixo e aperte `Enter`:
   ```bash
   xattr -cr "/Applications/Primland Devis Traiteur.app"
   ```

Pronto! Agora o aplicativo abrirá normalmente e poderá fazer atualizações *in-app* de forma transparente no futuro.
