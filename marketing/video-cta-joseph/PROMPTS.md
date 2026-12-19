# Prompts: 10 vídeos de CTA com o Joseph

Prompts em inglês, prontos para colar. A cena e a direção em português estão em [ROTEIRO.md](ROTEIRO.md).

## Mapa de assets

| Item | Quantidade | Serve a quais vídeos |
|---|---|---|
| Still S1 (Joseph, base neutro) | **1 imagem** | Todos (1 a 10) |
| Áudio (mp3 da voz) | 10 arquivos | Um por vídeo (`v01.mp3` a `v10.mp3`) |
| Clipe de vídeo | 10 gerações | Um por vídeo |

Só existe 1 still porque o que muda entre os vídeos é movimento (emoção, olhar, boca, gesto), nunca textura. Rubor, suor ou mudança de ângulo exigiriam still próprio, e nenhum vídeo pede isso.

## Referências do rosto do Joseph

Imagens geradas no Gemini e aprovadas em 20/11/2026. **Anexe todas ao gerar o S1** (e, se der, também nos clipes). O prompt do S1 descreve o rosto em texto, mas sem as fotos o gerador inventa outro homem.

| Arquivo | Ângulo | Status |
|---|---|---|
| [joseph-3x4-referencia.png](joseph-3x4-referencia.png) | Frontal, foto 3x4 | Aprovada |
| [joseph-3x4-34-esquerda.png](joseph-3x4-34-esquerda.png) | 3/4 de uns 15 a 20 graus para a esquerda (ângulo do S1) | Aprovada |
| [joseph-3x4-40-esquerda.png](joseph-3x4-40-esquerda.png) | 3/4 de uns 40 graus para a esquerda (olhar de relance para o celular, vídeos 4 e 9) | Aprovada |

Prompt usado nas referências 3/4 (troque `[ANGLE]` por `about 15 to 20 degrees` ou `about 40 degrees`):

```text
Use the attached image as the face and identity reference: keep exactly the same man, same face, same gray-flecked beard, same hair, same skin tone, same polo and lanyard.

Vertical 3:4 portrait, ID-photo style, head and shoulders, camera at eye level. His body and face are turned [ANGLE] toward the left of the frame, eyes still looking into the lens. Gentle closed-mouth smile. Plain flat cream (#f7f3ea) studio background, soft even diffused light, 85mm portrait lens look, sharp focus on the eyes. Photographic realism, natural skin texture, no retouching. No text, no logos, no watermark, no glasses, no hat, no extra people, no hands in frame.
```

## Still S1

**Status: aprovado em 20/11/2026** → [joseph-s1-base.png](joseph-s1-base.png). Esta é a imagem que entra nos 10 clipes. O Gemini acrescentou por conta própria crucifixo na parede, caneca com medalha de São Bento e um soldadinho templário; o Fabricio decidiu manter. Uma tentativa de adicionar crachá ficou artificial e foi descartada. O prompt abaixo é o registro de como a imagem foi gerada; não precisa rodar de novo.

```text
Use the 3 attached photos as the face and identity reference: keep exactly the same man in all of them. Do not copy their plain cream background or their framing.
Vertical 9:16 photograph, shot on a 35mm lens at f/2, medium close-up from mid-chest up, camera at eye level, slightly off-axis. Joseph, a 40-year-old Brazilian man with olive-brown skin, thick dark eyebrows, deep-set dark brown eyes, short wavy dark hair with slight gray at the temples, and a short neatly trimmed salt-and-pepper beard that is grayer on the chin, with visible skin pores and faint tiredness under the eyes, looks straight into the lens with a neutral, mouth-closed, relaxed expression. He wears a dark forest-green cotton polo with a folded collar, slightly creased,. No badge or lanyard visible. His body is turned about 15 degrees toward the left of the frame while his face is turned to the lens, positioned in the left-center of the frame. His right hand holds a smartphone near his chest with the screen angled toward himself, the screen glowing soft green with stacked chat bubbles and no readable text. His left hand rests flat on a cluttered wooden desk, five natural fingers.
Setting: a small improvised event-registration office in Brazil in the late afternoon. The desk is buried under printed registration lists, orange and yellow sticky notes, rubber bands, a roll of masking tape, a coffee-stained ceramic mug and a steel thermos. Behind him, a cork board covered in overlapping paper sheets and notes, slightly out of focus. On top of the paper stack at the right edge, a small toy soldier figurine stands at attention, as if standing guard.
Light: warm low-angle sunlight from a window at camera-left, plus a soft emerald-green glow from the phone on his chin and collar. Practical lighting, no studio lights.
Look: photographic realism, natural film grain, imperfect asymmetric composition, lived-in clutter, real skin texture, not a stock photo, not a corporate ad.
No text, no logos, no watermark, no subtitles, no extra people, no extra fingers.
```

## Prompts de vídeo

Cada geração recebe o **S1 + o mp3 do vídeo**. Aspecto 9:16. Duração: a do mp3 mais cerca de 1 segundo, arredondada para cima (tabela do ROTEIRO.md é só estimativa). O prompt não repete a cena e não repete a fala.

Bloco fixo no fim de todo prompt (já incluído abaixo): trava de quadro, sincronia labial, sem texto, sem música, sem outras vozes.

### V01

```text
Joseph's phone buzzes silently in his hand and his face is exhausted. As he starts speaking, he exhales and his shoulders drop; a relieved smile grows on the word "guardian" and he ends confident with one short nod. Very slow push-in on the camera, about 3 percent. Lip-sync exactly to the supplied audio. Keep the framing, subject, set and light of the image unchanged. Single person only. No on-screen text, no added music, no other voices.
```

### V02

```text
Joseph starts with one eyebrow raised, slightly skeptical, then a surprised smile appears. He ends animated and turns an open palm toward the camera for a moment. Very slow push-in on the camera, about 3 percent. Lip-sync exactly to the supplied audio. Keep the framing, subject, set and light of the image unchanged. Single person only. No on-screen text, no added music, no other voices.
```

### V03

```text
The phone stops buzzing. Joseph lowers it to the desk, opens both hands as if there is nothing left for him to do, and his shoulders relax. Calm, unhurried delivery. Very slow push-in on the camera, about 3 percent. Lip-sync exactly to the supplied audio. Keep the framing, subject, set and light of the image unchanged. Single person only. No on-screen text, no added music, no other voices.
```

### V04

```text
Joseph glances down at the phone screen, which flashes green once. He smiles with satisfaction and brings his eyes back to the camera. Firm, practical delivery. Very slow push-in on the camera, about 3 percent. Lip-sync exactly to the supplied audio. Keep the framing, subject, set and light of the image unchanged. Single person only. No on-screen text, no added music, no other voices.
```

### V05

```text
Joseph starts with a tired face, mimicking someone who repeats the same question all day long. He rolls his eyes once, then relaxes and smiles at the camera. Very slow push-in on the camera, about 3 percent. Lip-sync exactly to the supplied audio. Keep the framing, subject, set and light of the image unchanged. Single person only. No on-screen text, no added music, no other voices.
```

### V06

```text
Joseph tilts the phone toward the camera, its screen giving off a soft green glow, like someone sharing good news. A discreet smile appears in the second half. Very slow push-in on the camera, about 3 percent. Lip-sync exactly to the supplied audio. Keep the framing, subject, set and light of the image unchanged. Single person only. No on-screen text, no added music, no other voices.
```

### V07

```text
Joseph speaks with rising energy and gives a small head bounce on each item of the list. His eyebrows rise on the last phrase and he ends with a half smile. Very slow push-in on the camera, about 3 percent. Lip-sync exactly to the supplied audio. Keep the framing, subject, set and light of the image unchanged. Single person only. No on-screen text, no added music, no other voices.
```

### V08

```text
Joseph is more serious and honest, like someone explaining something important. Midway he opens his free hand with the palm up and smiles with satisfaction, then ends with a small nod. Very slow push-in on the camera, about 3 percent. Lip-sync exactly to the supplied audio. Keep the framing, subject, set and light of the image unchanged. Single person only. No on-screen text, no added music, no other voices.
```

### V09

```text
Joseph glances quickly down at the phone, then returns to the camera with a clear, in-control delivery. He ends with a firm smile. Very slow push-in on the camera, about 3 percent. Lip-sync exactly to the supplied audio. Keep the framing, subject, set and light of the image unchanged. Single person only. No on-screen text, no added music, no other voices.
```

### V10

```text
Joseph opens with a tired sigh while the paper clutter stays behind him. He shakes his head slowly, amused, then turns to a warm smile. Very slow push-in on the camera, about 3 percent. Lip-sync exactly to the supplied audio. Keep the framing, subject, set and light of the image unchanged. Single person only. No on-screen text, no added music, no other voices.
```

## Ordem de produção

1. Referências de rosto: prontas (3 fotos aprovadas).
2. Escolher a voz e gerar os 10 mp3. Anotar a duração real de cada um em `ROTEIRO.md`.
3. Gerar o S1 (1 imagem) com as referências de rosto anexadas e **conferir** rosto, mãos, tela do celular e soldadinho. Refazer se precisar.
4. Gerar 1 clipe de teste (V06) e conferir sincronia labial, rosto estável e quadro fixo.
5. Se o teste passar, gerar os outros 9.
6. Montagem fora da IA: legenda na tela, versão 4:5 e trilha, se houver.

A ferramenta de vídeo ainda não foi escolhida (o Higgsfield está fora por enquanto). Qualquer ferramenta que aceite imagem + áudio e devolva o clipe já sincronizado serve. **Nada é gerado sem o OK do Fabricio**, e antes de cada lote se mostra o custo.
