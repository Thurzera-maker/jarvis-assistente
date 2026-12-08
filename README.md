# JARVIS: assistente de voz local para Windows

Assistente de voz em português que roda no próprio PC. Ele ouve, entende o pedido, executa a ação no Windows e responde falando. Reconhecimento de fala, IA e voz rodam localmente: o áudio não vai para a nuvem e não há API paga.

O JARVIS também funciona **fora do PC**. Pelo celular, mando comandos de qualquer lugar. Dentro do óculos de realidade virtual (Meta Quest 3), ele continua me ouvindo e respondendo pelo próprio óculos.

> **Sobre o código:** este repositório apresenta o projeto. O código-fonte é privado. Se você quiser ver o código, [abra um pedido aqui no GitHub](https://github.com/Thurzera-maker/jarvis-assistente/issues/new?title=Pedido%20de%20acesso%20ao%20c%C3%B3digo) dizendo quem você é e para que precisa.
>
> Também mostro e explico o código em entrevistas e demonstrações.

<p align="center">
  <img src="prints/10-gif-conversa.gif" width="560" alt="JARVIS ouvindo, processando e falando">
</p>

![Tela principal do JARVIS](prints/03-tela-principal-completa.png)

## O que ele faz

### No PC
- **Conversa por voz** com palavra de ativação ("Jarvis"). Posso interromper no meio da fala, e a resposta começa a sair enquanto a IA ainda está gerando o texto.
- **Ações no Windows conferidas de verdade:** abrir, fechar e focar programas (confirmando que a janela abriu), controlar música e volume, mudar resolução de tela, bloquear o PC.
- **Timers e lembretes** por voz, que continuam valendo depois de reiniciar o PC.
- **Memória:** guarda preferências ditas em conversa ("prefiro respostas curtas") e permite apagar.
- **Clima**, resumo do dia e **luzes inteligentes** (API da Tuya), com cenas montadas em um editor visual.
- **Tarefas de programação por voz:** envia pedidos ao Claude Code em segundo plano, com fila, limites e confirmação antes de ações sensíveis.
- **Modo Gamer:** libera memória de vídeo descarregando a IA e não rouba o foco do jogo.

### No celular, de qualquer lugar
- **Painel de controle** que abre no celular e fala com o PC por uma **VPN privada (Tailscale)**. Nada fica exposto na internet.
- Pelo celular dá para abrir e fechar programas no PC, controlar as luzes, ditar tarefas, aprovar ou negar ações e ver o que o JARVIS está fazendo.
- **App Android companheiro** que lê as notificações do celular (com permissão) e avisa quando uma tarefa termina.
- Integração pelo `adb`: nível de bateria, aviso de carga completa, tela do celular no PC e troca de textos copiados entre PC e celular.
- **Segurança:** o celular é pareado com um PIN de uso único, recebe uma chave própria e **assina cada pedido (HMAC)**.

### Dentro da realidade virtual (Meta Quest 3)
- **Modo VR automático:** quando o streaming do PC abre no óculos, o JARVIS prepara o computador (pausa a música, fecha programas pesados e coloca o celular em "não perturbe"). Quando o VR fecha, ele desfaz tudo.
- **Microfone e som seguem o óculos:** o JARVIS troca o microfone do Windows para o do Quest. No VR ele me ouve pelo óculos e responde no óculos.
- "Jarvis, VR na tela": mostra numa janela do PC o que estou vendo no óculos.
- Prints e vídeos do Quest são copiados para o PC automaticamente.

## Como funciona

```
microfone ─► detector de voz (Silero VAD) ─► palavra de ativação ─► faster-whisper (fala → texto)
                                                                          │
                                                                          ▼
                                                     roteador (HybridBrain)
                                        1. comandos diretos: apps, mídia, luzes, timers, memória
                                        2. IA local (Ollama, qwen3 4B) para conversa e ferramentas
                                                                          │
                                 integrações (Windows, luzes, celular, VR) ◄┘
                                                                          │
alto-falante / óculos ◄── XTTS-v2 (voz principal, GPU) / Piper (reserva) ◄─ resposta
```

- **Comandos comuns não passam pela IA.** "Abre o YouTube" ou "pausa a música" são resolvidos direto, em milissegundos. A IA cuida só da conversa.
- **A IA nunca diz que fez algo que não fez.** Quem responde é o componente que executou a ação. Um modelo pequeno às vezes "finge" que executou uma ação, e filtros bloqueiam esse tipo de resposta.
- **Duas vozes:** a voz leve (Piper) fica pronta em segundos, e a principal (XTTS-v2, na placa de vídeo) assume quando termina de carregar.

## Interface

Janela própria em **PySide6 (Qt)**. A esfera central reage ao estado real do assistente e ao nível do microfone e da voz. A faixa **OUVE · PENSA · EXECUTA · RESPONDE** acende conforme a etapa do pedido.

<p align="center">
  <img src="prints/10-gif-acao.gif" width="420" alt="Executando uma ação no PC">
  <img src="prints/10-gif-temas.gif" width="420" alt="Trocando de tema ao vivo">
</p>

### Temas e cores

Seis temas prontos, mais uma cor personalizada escolhida num seletor. A prévia muda a interface inteira na hora.

| Iron Man | Cyber Blue | Phantom |
|---|---|---|
| ![Iron Man](prints/01-tema-iron-man.png) | ![Cyber Blue](prints/01-tema-cyber-blue.png) | ![Phantom](prints/01-tema-phantom.png) |
| **Solar** | **Ghost** | **Matrix** |
| ![Solar](prints/01-tema-solar.png) | ![Ghost](prints/01-tema-ghost.png) | ![Matrix](prints/01-tema-matrix.png) |
| **Vinho & Orquídea** | **Rosa neon (personalizada)** | **Verde-água (personalizada)** |
| ![Vinho e Orquídea](prints/01-tema-vinho-orquidea.png) | ![Rosa neon](prints/01-cor-personalizada-rosa-neon.png) | ![Verde-água](prints/01-cor-personalizada-verde-agua.png) |

<p align="center"><img src="prints/01-cor-personalizada-laranja.png" width="32%" alt="Laranja (personalizada)"><br><sub>Laranja (personalizada)</sub></p>

### Estados da esfera

| Aguardando | Despertar | Ouvindo |
|---|---|---|
| ![Aguardando](prints/02-estado-aguardando.png) | ![Despertar](prints/02-estado-despertar.png) | ![Ouvindo](prints/02-estado-ouvindo.png) |
| **Processando** | **Executando ação** | **Concluído** |
| ![Processando](prints/02-estado-processando.png) | ![Executando ação](prints/02-estado-executando-acao.png) | ![Concluído](prints/02-estado-concluido.png) |
| **Falando** | **Interrompido na fala** | **Em espera** |
| ![Falando](prints/02-estado-falando.png) | ![Interrompido na fala](prints/02-estado-interrompido-na-fala.png) | ![Em espera](prints/02-estado-em-espera.png) |
| **Inicializando** | **Desativado** | **PARAR TUDO / RETOMAR** |
| ![Inicializando](prints/02-estado-inicializando.png) | ![Desativado](prints/02-estado-desativado.png) | ![Parar tudo](prints/06-parar-tudo-retomar.png) |

### Janela larga e estreita

| Larga: todos os painéis | Estreita: só a esfera | Modo Gamer |
|---|---|---|
| ![Janela larga](prints/09-janela-larga.png) | ![Janela estreita](prints/09-janela-estreita.png) | ![Modo Gamer](prints/06-modo-gamer.png) |

### Configurações

| Aparência | Voz |
|---|---|
| ![Aparência](prints/04-config-aparencia.png) | ![Voz](prints/04-config-voz.png) |
| **IA local** | **Personalidade** |
| ![IA](prints/04-config-ia.png) | ![Personalidade](prints/04-config-personalidade.png) |
| **Palavra de ativação** | **Diagnóstico de recursos** |
| ![Ativação](prints/04-config-ativacao.png) | ![Diagnóstico](prints/05-diagnostico-recursos.png) |

| Editor de cenas das luzes |
|---|
| ![Editor de cenas](prints/07-editor-de-cenas.png) |

### No celular

| Conversa com o PC | Pareamento por PIN |
|---|---|
| <img src="prints/08-celular-painel.png" width="300" alt="Painel no celular"> | <img src="prints/08-celular-pareamento.png" width="300" alt="Pareamento no celular"> |

<details>
<summary>Primeira versão da interface</summary>

| Ouvindo | Processando | Falando |
|---|---|---|
| ![Ouvindo](capturas/ouvindo.png) | ![Processando](capturas/processando.png) | ![Falando](capturas/falando.png) |

| Em espera | Interrompido | Janela vertical |
|---|---|---|
| ![Em espera](capturas/em_espera.png) | ![Interrompido](capturas/interrompido.png) | ![Interface](capturas/interface.png) |

</details>

## Segurança e privacidade

- Voz e conversas processadas no PC. Só o nome da cidade sai, para a previsão do tempo (Open-Meteo).
- Chaves e tokens guardados cifrados com a proteção do próprio Windows (**DPAPI**), nunca no código. Os logs escondem qualquer chave que apareça.
- Acesso remoto só dentro da VPN privada, com pareamento por PIN e pedidos assinados com HMAC.
- Ações perigosas (desligar o PC, tarefas de programação) pedem confirmação.

## Tecnologias

**Python** · **PySide6 (Qt)** · **faster-whisper** · **Silero VAD** · **Ollama (qwen3 4B)** · **Coqui XTTS-v2** · **Piper TTS** · sounddevice · API Tuya Cloud · Claude Code CLI · Windows API (ctypes, DPAPI) · Tailscale · adb · Kotlin (app Android) · **pytest (mais de 1000 testes automatizados)**

---

Feito por **Thurzera** · [github.com/Thurzera-maker](https://github.com/Thurzera-maker)
