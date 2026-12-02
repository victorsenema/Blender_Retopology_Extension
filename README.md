# Blender Retopology Extension

Addon para Blender 5.0 de retopologia facial semiautomática. A partir de 27
pontos de referência marcados sobre um modelo esculpido, deforma um template
de topologia limpa até o rosto do modelo usando *Thin Plate Spline*, e entrega
uma malha pronta para animação.

Autor: Victor Gava Senema — Universidade Federal de Uberlândia (UFU).

## Como funciona, em uma linha

Marcação dos pontos → TPS (deformação global) → Shrinkwrap → Subdivision →
Shrinkwrap → retoque fino manual (*Nudge Vertex*) → Apply Modifiers.

O template fica em `assets/VG_Template.blend`. A ordem canônica dos modifiers
está em `core/fitting/modifier_stack.py`.

## Resultados, modelos de teste e medições

**Nada disso vive neste repositório.** Este repositório é só o código do addon.
Os artefatos — que são saída, não fonte, e pesam dezenas de megabytes por
rodada — ficam em repositório próprio:

→ **https://github.com/victorsenema/Blender_Retopology_Extesion_Results**

O que está lá:

| Conteúdo | Descrição |
| --- | --- |
| Modelos riggados | `.blend` de cada modelo depois do pipeline completo, já com rigging aplicado (Goblin, Man, Woman) |
| Vídeos de resultado | Comparação lado a lado da animação sobre a malha retopologizada e sobre a malha esculpida original |
| Modelos de teste | Os `.blend` esculpidos usados como entrada (Frankstein, Goblin, Woman_Zombie) |
| Planilhas de distância | Medições de erro entre a malha retopologizada e a esculpida original — a avaliação quantitativa do addon |

A única exceção neste repositório é `test_models/Man1.blend`: é o modelo usado
no dia a dia do desenvolvimento, pequeno o bastante para ficar versionado junto
ao código. Os outros modelos de teste e a pasta `Addon Results/` continuam
existindo no disco, mas estão no `.gitignore` — veja os comentários lá.

## Estrutura

```
__init__.py                 registro do addon, propriedades da cena
ui/panel.py                 painel na N-panel (aba do addon)
operators/                  um arquivo por operador; ver OPERATORS.TXT
core/
  session.py                estado da sessão (template, pontos, mesh alvo)
  template_manager.py       importa o template de assets/
  scene_collections.py      hierarquia de collections do addon
  fitting/
    tps.py                  Thin Plate Spline -- o núcleo matemático
    symmetry.py             espelhamento de pontos (livre de bpy, testável)
    modifier_stack.py       ordem canônica dos modifiers
    surface_snap.py         projeção no ponto mais próximo da superfície
    vertex_control.py       geodésicas e pesos de falloff do Nudge
tools/                      verificação offline, roda sem abrir o Blender
assets/VG_Template.blend    o template de topologia limpa
```

## Notas de desenvolvimento

`Notes.txt` e `Pipeline.txt` ficam no disco e são mantidos — são a memória do
projeto — mas fora do versionamento: são anotações internas, informais, que não
fazem parte do que se publica.
