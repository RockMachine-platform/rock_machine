<h1 align="center">🎸 Rock Machine</h1>

<p align="center">
  <img src="images/logo-rock-machine.png" alt="Logo da Rock Machine" width="220" />
</p>

<p align="center"><em>Onde cada interação vira música.</em></p>

<p align="center">Projeto de <strong>Iniciação Científica</strong> desenvolvido na <strong>FIAP</strong></p>

---

## 📑 Sumário

[Sobre](#-sobre-o-projeto) · [Experiência](#-a-experiência) · [Recursos](#-recursos) · [Tecnologias](#-tecnologias) · [Arquitetura](#-arquitetura) · [Áudio](#-motor-de-áudio) · [Hardware](#-hardware) · [Estrutura](#-estrutura-do-repositório) · [Como executar](#-como-executar) · [API](#-api) · [Stems](#-preparação-dos-stems) · [Problemas](#-solução-de-problemas) · [Próximos passos](#-limitações-e-próximos-passos) · [Equipe](#-equipe)

## 📖 Sobre o projeto

A **Rock Machine** é uma vitrola interativa em que qualquer pessoa pode criar a própria música. O usuário posiciona **tags NFC** em faixas diferentes, combinando instrumentos de várias músicas. Depois, grava a criação e a publica em uma **playlist pública**, onde todos podem ouvir as músicas feitas durante a experiência.

## ✨ A experiência

1. **Escolha** uma tag, que representa uma música.
2. **Posicione** a tag em uma faixa: bateria, outros instrumentos ou vocal.
3. **Combine** até três tags em loop sincronizado.
4. **Grave** a composição pela tela da máquina.
5. **Publique** com o nome da música e o autor.
6. **Ouça** na playlist, pelo link ou QR Code.

## 🚀 Recursos

**Máquina física**
- Três leitores, cada um com um instrumento fixo.
- Tela local que mostra o estado da sessão, o tempo e as camadas ativas.
- Seleção manual de faixas pela interface, como alternativa às tags.
- Modo híbrido com tags e teclado.
- Tags de efeito sonoro, tocadas fora do loop.
- Reconexão automática dos Arduinos.

**Gravação e publicação**
- Gravação de até 64 compassos (cerca de 2min11s).
- Reconstrução do WAV a partir dos eventos da sessão.
- Tela de publicação com nome e autor.
- Publicação manual de arquivos WAV.

**Web**
- Página do estúdio, apresentando o projeto e o ciclo musical.
- Mixer com faixas de bateria, baixo, melodia e voz.
- Detecção de BPM e tom, com ajuste de andamento e tonalidade.
- Playlist pública com reprodução no navegador e QR Code.

## 🛠 Tecnologias

| Camada | Tecnologias |
|---|---|
| Hardware | Tags NFC, leitores MFRC522, Arduino |
| Comunicação | Serial via USB (`pyserial`) |
| Motor de áudio | Python, NumPy, SoundDevice, SoundFile |
| Processamento | Librosa, SciPy, Rubber Band, Demucs, Audacity |
| Backend | FastAPI, Uvicorn |
| Dados e arquivos | MongoDB Atlas e Supabase Storage |
| Frontend | HTML, JavaScript, Web Audio API, Tailwind CSS |
| Hospedagem | Render |

## 🏗 Arquitetura

```mermaid
flowchart TD
    T[Tags NFC] --> L[3 leitores MFRC522 + Arduinos]
    L -->|Serial USB| G[gravar_sessao.py<br/>porta 8001]
    UI[Tela /maquina] <--> G
    G --> M[Motor de áudio]
    M --> S[Alto-falantes]
    G -->|WAV + nome e autor| API[src/main.py no Render]
    API --> SB[(Supabase Storage)]
    API --> DB[(MongoDB Atlas)]
    API --> PL[Playlist pública]
```

| Parte | Onde roda | Arquivo principal |
|---|---|---|
| Máquina física e sessão | Computador com os Arduinos, porta 8001 | `gravar_sessao.py` |
| Site e playlist | Render, ou local na porta 8000 | `src/main.py` |
| Processamento do mixer (DSP) | Local, porta 8000 | `server.py` |

## 🎚 Motor de áudio

| Posição | Instrumento | Stem |
|---|---|---|
| 0 | Bateria | `drums.wav` |
| 1 | Outros instrumentos | `other.wav` |
| 2 | Vocal | `vocals.wav` |

- Andamento de **117 BPM**, em compassos de 4 tempos.
- Loop de **16 compassos** (cerca de 32,8 s), repetido durante a gravação.
- Áudio convertido para **44,1 kHz estéreo**.
- O baixo não tem posição própria na máquina.

A gravação não captura o som da placa de áudio. Ela registra qual tag foi colocada ou retirada, em qual posição e quando, e reconstrói o WAV a partir desses eventos.

## 🔌 Hardware

Cada leitor é ligado a um Arduino, em uma porta USB própria. A posição é definida no firmware, então a ordem das portas não importa.

| Mensagem serial (9600 baud) | Significado |
|---|---|
| `READY` | Arduino pronto |
| `ON:<posição>:<UID>` | Tag colocada |
| `OFF:<posição>` | Tag retirada |

> O firmware dos Arduinos não está neste repositório.

**Músicas com tags cadastradas** (5 tags cada): Billie Jean, Numb, Paparazzi, Tudo Que Ela Gosta De Escutar e Get Lucky. Há também tags de efeito.

Para cadastrar outra, adicione o UID em `UID_PARA_MUSICA` ou `UID_PARA_EFEITO`, em `ponte_serial.py`. A pasta da música precisa existir em `stems_prontos/`.

## 📁 Estrutura do repositório

```text
rock_machine/
├── frontend/
│   ├── studio.html           # Página inicial do site
│   ├── index.html            # Mixer
│   ├── maquina.html          # Tela da máquina física
│   ├── publicar.html         # Publicação da sessão
│   ├── publicar_manual.html  # Envio manual de WAV
│   ├── playlist.html         # Playlist pública
│   └── js/app.js             # Lógica do mixer
├── src/
│   ├── main.py               # API do site e da playlist
│   ├── database.py           # Conexão com o MongoDB
│   ├── dsp_engine.py         # BPM, tom, time stretch e pitch shift
│   └── player.py             # Utilitário de áudios processados
├── images/                   # Logos e QR Code
├── stems_prontos/            # Áudios usados pela máquina
├── stems_brutos/             # Áudios originais
├── docs/README_PLAYLIST.md   # Detalhes da playlist
├── gravar_sessao.py          # Servidor da máquina física
├── rockmachine_motor.py      # Motor de áudio
├── ponte_serial.py           # Arduinos e mapa de tags
├── player_hibrido.py         # Tags + teclado no terminal
├── maquina_local.py          # Servidor local alternativo
├── player_tempo_real.py      # Player anterior
├── server.py                 # API de processamento (DSP)
├── gerar_biblioteca_final.py # Preparação dos stems
├── gerar_qrcode.py           # QR Code da playlist
├── teste_publicar.py         # Teste de publicação
└── requirements.txt
```

## ▶ Como executar

**Pré-requisitos:** Python 3 (3.11 ou 3.12 recomendado), MongoDB Atlas, Supabase e, para a máquina física, três Arduinos com leitores.

```bash
git clone https://github.com/RockMachine-platform/rock_machine.git
cd rock_machine
git checkout feature-sessão   # enquanto não houver merge na main
python -m venv .venv
.venv\Scripts\activate        # Windows
pip install -r requirements.txt
```

> O `requirements.txt` lista `serial` e `pyserial`, que disputam o mesmo nome de importação. Se `serial.Serial` falhar, rode `pip uninstall -y serial pyserial` e depois `pip install pyserial`.

### Configuração

Crie um `.env` na raiz. **Não envie esse arquivo ao GitHub.**

```env
MONGO_URI=sua_string_de_conexao
SUPABASE_URL=https://seu-projeto.supabase.co
SUPABASE_KEY=sua_chave
SUPABASE_BUCKET=rock-machine_audios
URL_BACKEND=https://rock-machine.onrender.com
```

`URL_BACKEND` define para onde a máquina envia as músicas. Para testes locais, use `http://127.0.0.1:8000`.

### Máquina física

1. Conecte os Arduinos e ajuste `PORTAS_SERIAIS` em `ponte_serial.py`.
2. Inicie o servidor:
   ```bash
   python gravar_sessao.py
   ```
3. Abra <http://127.0.0.1:8001/maquina>.

**Modo terminal (somente Windows):** `python player_hibrido.py`

| Tecla | Ação |
|---|---|
| `1` a `5` | Bateria |
| `q` `w` `e` `r` `t` | Posição 1 (outros) |
| `a` `s` `d` `f` `g` | Posição 2 (vocal) |
| `i` | Gravar e publicar |
| `c` | Cancelar |
| `ESC` | Sair |

### Site e playlist

```bash
uvicorn src.main:app --reload
```

Acesse <http://127.0.0.1:8000>. Versão publicada: <https://rock-machine.onrender.com/playlist>.

### Processamento do mixer

```bash
python server.py
```

Fornece as rotas `/api/` usadas pelo mixer. Usa a porta 8000, a mesma do site local.

## 🔗 API

**Site (`src/main.py`)**

| Método | Rota | Descrição |
|---|---|---|
| GET | `/` e `/studio` | Página do estúdio |
| GET | `/mixer` | Mixer |
| GET | `/playlist` | Playlist pública |
| GET | `/publicar` | Publicação da sessão |
| GET | `/publicar_manual` | Envio manual |
| GET | `/musicas` | Lista as músicas |
| POST | `/musicas/upload` | Publica um WAV (`nome`, `autor`, `arquivo`) |

**Máquina (`gravar_sessao.py`)**

| Método | Rota | Descrição |
|---|---|---|
| GET | `/maquina`, `/publicar` | Telas locais |
| GET | `/sessao/status`, `/sessao/finalizada` | Estado da sessão |
| POST | `/sessao/iniciar`, `/sessao/finalizar`, `/sessao/cancelar` | Controle da gravação |
| POST | `/sessao/publicar` | Envia a música |
| POST | `/simulacao/adicionar`, `/simulacao/remover` | Seleção manual |
| GET | `/fichas/disponiveis` | Tags cadastradas |

**Processamento (`server.py`)**

| Método | Rota | Descrição |
|---|---|---|
| GET | `/health` | Status |
| POST | `/api/analyze-track` | BPM e tom |
| POST | `/api/process-track` | Ajusta andamento e tom |

## 🎛 Preparação dos stems

1. Recorte o trecho no **Audacity**.
2. Separe os instrumentos com o **Demucs**.
3. Informe BPM e tom em `MUSICAS`, no `gerar_biblioteca_final.py`.
4. Rode o script para alinhar, recortar o loop, ajustar andamento e tom e nivelar o volume.

```bash
# Requer o Rubber Band instalado no sistema
pip install librosa soundfile numpy scipy
python gerar_biblioteca_final.py
```

## 🧯 Solução de problemas

| Problema | O que verificar |
|---|---|
| Porta serial não abre | Número da `COM` e se o Monitor Serial está fechado |
| Tag desconhecida | Cadastro em `ponte_serial.py` |
| Áudio não encontrado | Nome da pasta em `stems_prontos/` |
| Música não aparece na playlist | `URL_BACKEND`, internet e serviço no Render |

`teste_publicar.py` envia um áudio de teste para o backend configurado. Remova-o da playlist depois, se necessário.

## 🔭 Limitações e próximos passos

- [ ] Adicionar o firmware dos Arduinos.
- [ ] Corrigir os caminhos das páginas em `server.py`.
- [ ] Permitir o mixer fora do ambiente local.
- [ ] Proteger o upload e limitar o tamanho dos arquivos.
- [ ] Remover `serial` do `requirements.txt`.
- [ ] Reduzir o peso do repositório.

## 👥 Equipe

- Daniel Castro
- Esther Tozzo
- Leo Tanaka

Projeto de Iniciação Científica, **FIAP**.
