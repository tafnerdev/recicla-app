# Roteiro do vídeo · Recicla Slide · Demo Day Link 4Schools

Para o Claude Code montar no Remotion, com narração da ElevenLabs.

## 1. O que é

- **Duração:** de 50 a 55 segundos, no máximo 60.
- **Formato:** 1920 × 1080, 30 fps, MP4 (H.264 + AAC).
- **Base:** o vídeo original `recicla-lancamento.mp4` (26 s). Este vídeo é uma versão mais longa e narrada dele, com o mesmo visual.
- **Tom:** apresentar a empresa. Não pede investimento e não fala de dinheiro.
- **Arquivo final:** `video-elevenlabs.mp4`, na pasta `demoday`. Não apagar nem substituir os outros vídeos.

## 2. Visual (igual ao vídeo original)

| Elemento | Como é no original |
|---|---|
| Fundo | Verde escuro com vinheta suave (`#0F3A2A` no centro, `#0A2219` nas bordas) |
| Texto | Rubik, peso 700 a 800, branco `#F1F5F2`. Entra palavra por palavra, com leve subida e desfoque saindo |
| Destaques | Verde claro `#8BD17C` (recicláveis, números), laranja `#F2A541` (orgânicos) |
| Imagens | Renders da lixeira branca com tampa verde, prédio em linhas (wireframe), corte do andar com os tubos verdes e laranjas |
| Assinatura | Linha verde que desce e vira o logo "Recicla Slide" com a frase de baixo |

Regra de ritmo: cada plano dura de 2 a 4 segundos, e todo texto na tela aparece junto com a palavra falada.

## 3. Narração (ElevenLabs)

- **Modelo:** `eleven_multilingual_v2`.
- **Voz:** masculina, jovem e confiante, em português do Brasil. Procurar na Voice Library por "Brazilian Portuguese" e testar 2 ou 3 vozes antes de gerar tudo.
- **Ajustes de partida:** stability 0.45, similarity 0.80, style 0.20, speed 1.0.
- **Sincronia:** gerar pelo endpoint `with-timestamps`, que devolve o tempo de cada caractere. Usar esses tempos para fazer o texto entrar junto com a fala.
- **Pronúncia:**
  - Testar "Recicla Slide" escrito assim. Se a voz falar errado, trocar por "Recicla Sláide" só no texto enviado à ElevenLabs (na tela continua "Recicla Slide").
  - Os números vão escritos por extenso no texto da voz.
- **Chave da API:** pedir ao Artur na hora. Usar só em variável de ambiente; não salvar em nenhum arquivo do projeto e não fazer commit.

Gerar a narração inteira de uma vez, ouvir e só depois montar o vídeo.

## 4. Roteiro cena a cena

Os tempos são aproximados: quem manda é o tempo real da fala. O "Trecho do original" indica de onde tirar as imagens em `recicla-lancamento.mp4`.

| # | Tempo | Narração (texto para a ElevenLabs) | Texto na tela | Imagem | Trecho do original |
|---|---|---|---|---|---|
| 1 | 0–6 s | Só oito vírgula sete por cento do lixo do Brasil chega à reciclagem. | **8,7%** contando de 0 · "do lixo urbano vai para a reciclagem" · fonte pequena: Abrema 2025 | Prédio em linhas com os sacos caindo | 0–5 s |
| 2 | 6–10 s | O resto se mistura no caminho: na cozinha, no corredor, no elevador. | "cozinha" · "corredor" · "elevador", uma palavra de cada vez | Sacos verdes e laranjas se misturando no prédio em linhas | 4–5 s, com animação nova |
| 3 | 10–14 s | Por isso, a gente redesenhou o caminho do lixo. | "Redesenhamos o caminho do lixo." | Lixeira com a luz verde na tampa | 7–8 s |
| 4 | 14–19 s | Em cada andar, duas lixeiras: uma de recicláveis e uma de orgânicos. | "Uma para **recicláveis**." (verde) · "Uma para **orgânicos**." (laranja) | Corte do andar com as duas lixeiras | 9 s e 13 s |
| 5 | 19–23 s | Passa o pé, e a tampa abre sozinha. | "Passa o pé." · "Abre sozinha." | Pé no sensor e tampa abrindo | 10–12 s |
| 6 | 23–31 s | Cada lixeira tem o seu tubo-tobogã. O saco desce pela gravidade, em espiral, devagar, até o térreo. | "Um tubo para cada lixeira." · "Desce devagar, pela gravidade." | Tubos no corte do andar; depois a queda em espiral do modelo 3D | 13–15 s + gravação do modelo 3D |
| 7 | 31–36 s | Lá embaixo, cada resíduo cai no seu lugar. Nada se mistura. | "Cada um no seu lugar." | Centrais verde e laranja no térreo | 14 s, 16–17 s |
| 8 | 36–43 s | E o prédio vira um campeonato: cada descarte vale ponto para o andar, ao vivo, no app. | "Cada descarte vale ponto." · "+10" subindo | Tela do app com o ranking dos andares | gravação do app |
| 9 | 43–47 s | Sem descer uma sacola. Sem misturar nada. | "Sem descer uma sacola." | Lixeira de frente | 18–19 s |
| 10 | 47–54 s | Recicla Slide. Em todo prédio, a gravidade já trabalha de graça. Faltava o tubo. | Linha verde vira o logo · "Coleta de recicláveis e orgânicos por tubo para prédios residenciais." | Fundo verde | 20–25 s |

Texto completo para colar na ElevenLabs (cerca de 120 palavras):

> Só oito vírgula sete por cento do lixo do Brasil chega à reciclagem. O resto se mistura no caminho: na cozinha, no corredor, no elevador. Por isso, a gente redesenhou o caminho do lixo. Em cada andar, duas lixeiras: uma de recicláveis e uma de orgânicos. Passa o pé, e a tampa abre sozinha. Cada lixeira tem o seu tubo-tobogã. O saco desce pela gravidade, em espiral, devagar, até o térreo. Lá embaixo, cada resíduo cai no seu lugar. Nada se mistura. E o prédio vira um campeonato: cada descarte vale ponto para o andar, ao vivo, no app. Sem descer uma sacola. Sem misturar nada. Recicla Slide. Em todo prédio, a gravidade já trabalha de graça. Faltava o tubo.

## 5. Imagens que faltam gravar

- **Queda em espiral (cena 6):** abrir `modelo-3d.html`, ir até a parada da queda e clicar em soltar. Gravar uns 12 s em 1920 × 1080, sem os painéis da tela (há um botão de olho que esconde a interface).
- **App (cena 8):** abrir `https://tafnerdev.github.io/recicla-app/app/?predio=9E7VTE&entrar=1` em tamanho de celular, registrar 2 ou 3 descartes e gravar o ranking subindo.
- **Mistura (cena 2):** animação nova no Remotion, com pontos verdes e laranjas girando e se misturando sobre o prédio em linhas.

## 6. Som

- **Música:** instrumental, animada, sem letra, uns 110 a 120 BPM. Pode reaproveitar a trilha do vídeo original, se ela der para esticar.
- **Ducking:** a música abaixa uns 10 dB sempre que a voz fala.
- **Efeitos discretos:** um "whoosh" nos cortes, um clique quando a tampa abre e um impacto leve quando o logo aparece.
- **Volume final:** em torno de −14 LUFS, com pico abaixo de −1 dB.

## 7. Estrutura no Remotion

- Uma composição `ReciclaVideo` de 1920 × 1080 a 30 fps, com uma `<Sequence>` por cena.
- A duração de cada cena sai dos timestamps da ElevenLabs, não deste roteiro.
- Cada texto entra no frame da primeira letra da palavra correspondente.
- Os trechos do vídeo original entram com `<OffthreadVideo>` e `startFrom`/`endAt` nos tempos da tabela.
- No fim, renderizar e conferir com o Artur antes de dar o vídeo como pronto.

## 8. Antes de entregar

- [ ] A voz fala "Recicla Slide" direito
- [ ] Nenhum texto na tela aparece antes da fala
- [ ] O vídeo tem de 50 a 60 segundos
- [ ] Não há pedido de investimento nem valores em dinheiro
- [ ] A chave da ElevenLabs não está em nenhum arquivo
- [ ] O arquivo é `demoday/video-elevenlabs.mp4`, e os outros vídeos continuam na pasta
