<div align="center">

<img src="apps/desktop/public/icon.svg" alt="cd-ai" width="88">

# cd-ai

**Um agente de código que roda no seu computador, com modelos locais pelo Ollama.**

Núcleo em Rust · Tauri e Next.js · pede aprovação antes de escrever ou rodar qualquer coisa · confere o próprio trabalho antes de dar a tarefa por feita

[Rodando](#rodando) · [CLI](#cli) · [Especificação](SPEC.md) · [Decisões](docs/decisions/)

**Português (Brasil)** · [English](README.en.md)

<br>

<picture>
  <source media="(prefers-color-scheme: light)" srcset=".github/assets/cd-ai-approval-light.png">
  <img src=".github/assets/cd-ai-approval-dark.png" alt="O cd-ai perguntando se aplica uma edição em src/soma.ts, com o diff e os botões Aprovar e Negar" width="100%">
</picture>

</div>

<br>

Coding agent local-first para desenvolvimento de software. Ele roda no seu próprio computador, usa modelos locais via Ollama e executa o ciclo completo de entendimento, planejamento, implementação, execução, validação e correção sem depender de uma API de IA externa.

App desktop em Tauri, com interface em Next.js e núcleo em Rust.

Tokens não possuem custo financeiro para o cd-ai: a inferência acontece localmente no hardware do usuário. Os limites existentes são exclusivamente operacionais e de segurança, como memória disponível, tempo de execução, número de iterações e prevenção de loops.

A especificação completa está em [SPEC.md](SPEC.md) e as decisões de arquitetura estão em [docs/decisions/](docs/decisions/).

## Visão geral

As capturas vêm do modo de demonstração da interface (`?demo`), que mostra sessões de exemplo.

### 1. Cada passo à vista

Cada leitura, busca, edição e comando aparece na hora, com a fase em que a tarefa está (explorar, implementar, validar, revisar) e quanto do contexto do modelo já foi usado.

<picture>
  <source media="(prefers-color-scheme: light)" srcset=".github/assets/cd-ai-running-light.png">
  <img src=".github/assets/cd-ai-running-dark.png" alt="Uma tarefa em andamento: dois arquivos explorados, um arquivo que não existe, duas edições com contagem de linhas e o cargo test rodando, com a barra de fases em Validar" width="100%">
</picture>

### 2. Pronto é validado

Antes de dar a tarefa como validada, o agente roda lint, testes e o próprio resultado. Na captura, um teste que falhava foi corrigido no código, não afrouxado. As mudanças da tarefa podem ser revertidas num clique.

<picture>
  <source media="(prefers-color-scheme: light)" srcset=".github/assets/cd-ai-done-light.png">
  <img src=".github/assets/cd-ai-done-dark.png" alt="Uma tarefa concluída: um teste que falhava corrigido atualizando o texto de ajuda, depois lint, testes e execução passando, com o botão para reverter as mudanças da tarefa" width="100%">
</picture>

## Pré-requisitos

- [Bun](https://bun.sh)
- [Rust](https://rustup.rs) (toolchain estável, com suporte à edition 2024 — rustc 1.85+)
- Os [pré-requisitos do Tauri](https://tauri.app/start/prerequisites/) pro seu sistema. No Windows são o WebView2 e o Microsoft C++ Build Tools. No Linux, WebKitGTK 4.1 + GTK 3 (detalhe em [docs/release.md](docs/release.md)).
- [Ollama](https://ollama.com) para tarefas ao vivo (o eval `--scripted` não precisa).

Confira se `cargo --version` funciona no terminal. Se o Rust estiver instalado mas o comando não for encontrado, adicione `%USERPROFILE%\.cargo\bin` (Windows) ou `~/.cargo/bin` (Linux/macOS) ao PATH e abra o terminal de novo.

## Instalar (Linux x86_64)

Pacotes da [página de releases](https://github.com/di0rio/cd-ai/releases) ou gerados com `bun scripts/build-linux-release.ts`. Sem Rust nem Tauri na máquina de uso.

### .deb (Debian / Ubuntu)

```bash
sudo apt install ./cd-ai_0.1.0_amd64.deb
cd-ai --version
cd-ai-desktop &
```

A CLI (`cd-ai`) e a GUI (`cd-ai-desktop`) vêm no mesmo pacote. A suíte de eval fica em `/usr/share/cd-ai/evals`.

### AppImage

```bash
chmod +x cd-ai_0.1.0_amd64.AppImage
./cd-ai_0.1.0_amd64.AppImage
```

Passo a passo, glibc, eval numa máquina limpa e o que ficou para depois (Flatpak, RPM, Windows, macOS): [docs/release.md](docs/release.md).

## Desenvolvimento

```bash
bun install
```

## Rodando

### App desktop completo (Tauri + Next.js)

```bash
bun run dev
```

Esse é o comando do app de verdade. Ele:

1. Sobe o servidor Next.js (dev) em `http://localhost:1420` (via `beforeDevCommand` do Tauri).
2. Compila o `src-tauri` em Rust — a primeira compilação demora alguns minutos.
3. Abre a janela nativa do Tauri apontando pra `http://localhost:1420`.

A janela do Tauri é o lugar onde o app funciona por inteiro: é por ela que os *commands* do núcleo em Rust (workspace, Ollama, tools) são acessíveis. O servidor do Next.js sozinho não tem acesso a eles.

### Só a interface no navegador (sem o Tauri)

```bash
bun run --cwd apps/desktop dev
```

Abra `http://localhost:1420`. Esse modo é mais rápido pra mexer no visual, mas o que depende do núcleo em Rust (via Tauri) não funciona aqui.

Pra ver a interface com sessões de exemplo, abra `http://localhost:1420/?demo`. Isso só funciona em desenvolvimento.

### CLI

```bash
cargo run -p cd-ai-cli -- --version
```

Com o Ollama rodando, o `task` resolve uma tarefa de ponta a ponta no terminal:

```bash
cargo run -p cd-ai-cli -- task --model <modelo> [--workspace <pasta>] [--mode ask|auto|full-access] "<pedido>"
```

Cada escrita e cada comando que não seja leitura pedem aprovação no terminal (`Aprovar? [s/N]`),
no modo padrão ASK. Sem terminal interativo a ação é negada — não existe `--yes`.
`--mode auto` edita sozinho e, com sandbox (Linux, macOS ou Windows), também corre comandos de escrita. No Windows o sandbox pede, uma vez, `cd-ai sandbox-setup` num terminal de administrador.
`--mode full-access` só existe com sandbox ativo (Linux, macOS ou Windows já preparado). Rede, destrutivo e secrets sempre
pedem aprovação. Uma tarefa interrompida volta com `--resume <id>`, e o Ctrl+C cancela a
tarefa e os processos filhos.

A suíte de eval (Fase 6) é outro comando, headless, sobre cópias das fixtures:

```bash
cargo run -p cd-ai-cli -- eval --scripted
cargo run -p cd-ai-cli -- eval --model <modelo>
```

`--scripted` não fala com o Ollama (usa o campo `script` de cada tarefa). O eval aprova sozinho
porque só edita a cópia descartável. Detalhes em [evals/README.md](evals/README.md).

### Pacotes de release (Linux x86_64)

```bash
bun scripts/build-linux-release.ts
```

Gera `.deb`, AppImage e a CLI em `dist/linux/`. Equivale a `bun run build` (`tauri build`) mais cópia e hashes. O `beforeBuildCommand` do Tauri também compila a CLI.

### Binário de release (sem instalador)

```bash
bun tauri build --no-bundle
```

Gera o executável da GUI sem criar instalador — útil pra testar o app de produção em qualquer SO, inclusive Windows/macOS, onde este release ainda não empacota.

### Benchmark de modelos (com o Ollama rodando)

```bash
bun scripts/bench-models.ts <modelo> [modelo...]
```

## Outros comandos

| Comando | O que faz |
| --- | --- |
| `bun run verify` | Roda todos os checks: Biome, typecheck, testes do frontend, metadados de release, `cargo fmt`, clippy e testes do Rust |
| `bun run build` | Gera o app desktop de produção (`tauri build`: `.deb` + AppImage no Linux) |
| `bun scripts/build-linux-release.ts` | Idem, e copia artefatos + SHA256 para `dist/linux/` |
| `bun tauri build --no-bundle` | Gera só o binário da GUI de produção, sem instalador |
| `bun run check` | Lint e formatação com Biome |
| `bun run format` | Formata o código com Biome |
| `bun run --cwd apps/desktop typecheck` | Checagem de tipos do TypeScript |
| `bun run --cwd apps/desktop test` | Testes do frontend |
| `cargo test` | Testes do Rust |
| `cargo run -p cd-ai-cli -- eval --scripted` | Roda a suíte de eval sem Ollama (Fase 6) |

Os formatos de instalador ficam em `bundle.targets`, no [src-tauri/tauri.conf.json](src-tauri/tauri.conf.json). O primeiro release só empacota `deb` e `appimage` (Linux x86_64). Flatpak, RPM, Windows (`msi`/`nsis`) e macOS (`.dmg`) são follow-ups — ver [docs/release.md](docs/release.md).

## Estrutura

```text
apps/desktop/       interface (Next.js + Tailwind)
apps/cli/           binário de linha de comando `cd-ai`
crates/agent-core/  núcleo do agente em Rust
src-tauri/          shell desktop Tauri
evals/              suíte de eval (Fase 6): tasks, fixtures, results
docs/decisions/     registros de decisão (ADRs)
docs/release.md     instalação Linux (.deb / AppImage)
plans/              planos de implementação
scripts/            scripts auxiliares (benchmark, release Linux)
.github/workflows/  CI de pacotes Linux (Ubuntu 22.04)
```
