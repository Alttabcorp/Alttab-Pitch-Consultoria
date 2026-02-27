# Logos das Vertentes AlttabCorp

## Estrutura de Arquivos

Adicione as logos nesta pasta com os seguintes nomes:

```
assets/logos/
├── alttabcorp-main.png         # Logo principal AlttabCorp
├── gamedev.png                  # Vertical Game DEV
├── alttab-studio.png            # Sub: Alttab Studio
├── bodescorp-stream.png         # Sub: Bodescorp Stream
├── alttab-esports.png           # Sub: Alttab Esports
├── alttab-3d.png                # Vertical Alttab 3D
├── orcamento-3d.png             # Sub: Orçamento 3D
├── software-dev.png             # Vertical Software DEV
├── consultoria-ti.png           # Vertical Consultoria em TI
└── documents-repo.png           # Documents Repository
```

## Especificações Técnicas

### Formato
- **Formato:** PNG com transparência (alpha channel)
- **Alternativa:** SVG (vetorial, melhor qualidade)

### Tamanhos Recomendados

**Logo Principal (AlttabCorp):**
- Tamanho: 400x400px
- Fundo: Transparente
- Peso: < 100KB

**Logos Verticais:**
- Tamanho: 300x300px
- Fundo: Transparente
- Peso: < 80KB cada

**Logos Sub-projetos:**
- Tamanho: 200x200px
- Fundo: Transparente
- Peso: < 50KB cada

### Diretrizes de Design

- Use fundo transparente
- Mantenha proporção quadrada (1:1)
- Garanta boa visibilidade em fundo escuro
- Adicione padding interno (não encoste nas bordas)
- Exporte em alta qualidade

### Otimização

Após adicionar as imagens, otimize com:

```bash
# ImageMagick (redimensionar se necessário)
convert logo.png -resize 300x300 -background none logo-optimized.png

# TinyPNG (comprimir sem perda de qualidade)
# https://tinypng.com/
```

## Uso no Código

As logos são referenciadas automaticamente no HTML:

```html
<img src="assets/logos/gamedev.png" alt="Game DEV" class="branch-logo">
```
