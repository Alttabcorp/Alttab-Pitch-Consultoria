# AlttabCorp - Portfólio de Consultoria em TI

Portfólio profissional da **AlttabCorp** - Consultoria especializada em TI com foco em documentação técnica, levantamento de requisitos, low ticket e manutenção de sistemas.

## 🎯 Sobre o Portfólio

Este portfólio apresenta a AlttabCorp como consultoria em TI especializada em:
- **Documentação Técnica**: Criação de manuais, especificações e guias
- **Levantamento de Requisitos**: Análise e estruturação de requisitos para projetos
- **Low Ticket & Suporte**: Gestão de demandas simples e suporte técnico
- **Manutenção de Sistemas**: Manutenção preventiva e corretiva

### Projeto Apresentado: Documents Repository

O portfólio destaca nosso **repositório principal de documentação** como demonstração prática da metodologia:

**📚 AlttabCorp Documents** - Template de Documentação
- Sistema completo com Docker + Texlive
- Templates LaTeX e Markdown padronizados
- CI/CD automatizado com GitHub Actions
- DevContainer para ambiente consistente
- Multi-formato e versionamento eficiente

Este único projeto demonstra toda a capacidade técnica da consultoria:
- ✅ Padronização e templates
- ✅ Automação e CI/CD
- ✅ Ambiente dockerizado
- ✅ Documentação estruturada
- ✅ Best practices aplicadas

## 🚀 Estrutura do Projeto

```
Alttab-Pitch-Consultoria/
│
├── index.html              # Página HTML principal
├── css/
│   └── style.css          # Estilos CSS
├── js/
│   └── main.js            # JavaScript principal
├── assets/                # Pasta para imagens, ícones e outros recursos
├── projetos.md           # Documentação de projetos
├── LICENSE               # Licença do projeto
└── README.md             # Este arquivo
```

## 📋 Tecnologias Utilizadas

- **HTML5** - Estrutura semântica
- **CSS3** - Estilização moderna com:
  - CSS Variables (Custom Properties)
  - Flexbox e CSS Grid
  - Animações e transições
  - Design responsivo
- **JavaScript (Vanilla)** - Interatividade:
  - Scroll effects
  - Intersection Observer
  - Parallax
  - Animações dinâmicas

## ✨ Funcionalidades

### Design & UX
- ✅ Design moderno com tema dark
- ✅ Gradientes vibrantes (azul #0066FF)
- ✅ Totalmente responsivo (mobile, tablet, desktop)
- ✅ Animações suaves e interativas

### Seções
1. **Hero** - Apresentação da consultoria com foco em documentação e low ticket
2. **Sobre** - Especialidades em consultoria de TI
3. **Projeto** - **Documents Repository** como demonstração prática
4. **Soluções** - 4 serviços principais:
   - Documentação Técnica
   - Levantamento de Requisitos
   - Low Ticket & Suporte
   - Manutenção de Sistemas
5. **Estrutura de Documentação** - **Visualização em grafo** da arquitetura do repositório
6. **Processo** - Metodologia de consultoria (Requisitos → Organização → Documentação → Manutenção)
7. **CTA Final** - Chamada para orçamento
8. **Footer** - Informações e links

### Projeto Destacado: Documents Repository
- Card expandido com informações completas
- 6 características principais detalhadas
- Estrutura do repositório explicada
- Stack técnica: LaTeX, Markdown, Docker, Texlive, CI/CD
- Links para repositório e documentação
- Demonstração prática da metodologia

### Visualização em Grafo (Estrutura de Documentação)
- Arquitetura do sistema de documentação
- Núcleo central (Documents Repository) conectado a 4 componentes
- **Templates**: LaTeX, Markdown, Docs Técnicos, Manuais
- **DevOps**: Docker, DevContainer, VSCode Config
- **CI/CD**: GitHub Actions, Automação, Validação
- **Gestão**: Versionamento, Qualidade, Padrões
- Consulte [GRAFO-ECOSSISTEMA.md](GRAFO-ECOSSISTEMA.md) para detalhes técnicos

### Interatividade
- Navegação suave entre seções
- Header que muda ao fazer scroll
- Efeito parallax na seção hero
- Animações de entrada dos elementos (fade-in)
- Círculos orbitais animados na seção de experiência
- Efeitos hover nos botões, cards e projetos
- Cards de portfólio com overlay interativo
- Estatísticas animadas na seção sobre
- Grid responsivo de habilidades

## 🎯 Como Usar

### Visualização Local

1. Clone ou baixe o repositório
2. Abra o arquivo `index.html` em qualquer navegador moderno
3. Não é necessário servidor ou build

```bash
# Com Python (se quiser usar um servidor local)
python -m http.server 8000

# Com Node.js
npx http-server
```

### Personalização

#### Cores
Edite as variáveis CSS em `css/style.css`:

```css
:root {
    --primary-color: #0066FF;
    --secondary-color: #00C2FF;
    --dark-bg: #0A0E27;
    --dark-secondary: #1A1F3A;
    --text-primary: #FFFFFF;
    --text-secondary: #A8B2D1;
}
```

#### Conteúdo
- Textos: Edite diretamente no `index.html`
- Estilos: Modifique `css/style.css`
- Comportamentos: Ajuste `js/main.js`

#### Contatos
Atualize os links de contato no `index.html`:
- Email: Linha com `mailto:contato@alttabcorp.com`
- WhatsApp: Linha com `wa.me/5511999999999`
- Redes sociais: Seção footer

## 📱 Responsividade

A landing page é totalmente responsiva com breakpoints:

- **Desktop**: > 1024px
- **Tablet**: 768px - 1024px
- **Mobile**: < 768px

## 🎨 Design System

### Tipografia
- Fonte principal: Segoe UI (system font)
- Tamanhos fluidos usando `clamp()`

### Espaçamento
- Seções: `100px 5%` (desktop) / `60px 5%` (mobile)
- Grid gaps: 30px - 80px

### Animações
- Duração: 0.3s - 0.8s
- Easing: `ease`, `ease-in-out`
- Delay progressivo nos cards

## 🚀 Deploy

### GitHub Pages
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin <seu-repositorio>
git push -u origin main
```

Depois ative GitHub Pages nas configurações do repositório.

### Netlify/Vercel
Basta conectar o repositório e fazer deploy automático.

### Servidor Web
Faça upload dos arquivos para qualquer servidor web (Apache, Nginx, etc.)

## 📄 Licença

Veja o arquivo LICENSE para mais detalhes.

## 👥 Contato

**AlttabCorp Consultoria**
- 📧 Email: alttabcorp@gmail.com
- 🌐 Site: [alttabcorp.com.br](https://alttabcorp.com.br)
- 💼 LinkedIn: [AlttabCorp](https://www.linkedin.com/company/alttab-corp)
- 💻 GitHub: [@Alttabcorp](https://github.com/Alttabcorp)

---

**AlttabCorp** - Consultoria em TI • Documentação • Low Ticket

---

Desenvolvido com 💙 para AlttabCorp
