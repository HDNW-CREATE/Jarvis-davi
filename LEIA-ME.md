# Jarvis em português

Assistente pessoal que roda no seu computador, baseado no [OpenJarvis](https://github.com/open-jarvis/OpenJarvis) (licença Apache 2.0). A voz é o [Kokoro](https://huggingface.co/hexgrad/Kokoro-82M), gratuito e local, sem cadastro e sem chave de API.

## Instalar

Antes, instale estes quatro programas:

- [Git](https://git-scm.com/downloads)
- [uv](https://docs.astral.sh/uv/getting-started/installation/), que cuida do Python
- [Ollama](https://ollama.com/download), que roda o "cérebro" do Jarvis
- [Node.js 22.22 ou mais novo](https://nodejs.org/), só para a interface no navegador

Depois, no terminal:

```bash
git clone https://github.com/HDNW-CREATE/Jarvis-davi.git
cd Jarvis-davi
uv sync --extra desktop --extra voice
ollama pull qwen3.5:4b
uv run jarvis init --preset jarvis-pt-br --force
```

O `--force` substitui o arquivo `~/.openjarvis/config.toml`, se você já tiver um.

Se o PC tiver 8 GB de RAM, baixe `qwen3.5:2b` e troque o `default_model` no mesmo arquivo.

## Usar

```bash
uv run jarvis chat --voice   # conversar falando
uv run jarvis gui            # abrir no navegador
uv run jarvis doctor         # conferir se está tudo certo
```

Na primeira vez ele baixa os modelos de voz, então demora mais.

## Trocar a voz

Em `~/.openjarvis/config.toml`, na parte `[speech]`, mude o `voice_id`:

| `voice_id` | Voz |
|---|---|
| `pm_alex` | masculina (padrão) |
| `pm_santa` | masculina |
| `pf_dora` | feminina |

## Cuidado: este repositório é público

Não coloque aqui senhas, chaves, e-mail nem telefone. As configurações pessoais ficam em `~/.openjarvis`, fora desta pasta.
