# Yasmin Santana Advocacia — Site Institucional

## 🚀 Como rodar

### 1. Instalar dependências
```bash
npm install
```

### 2. Rodar em desenvolvimento
```bash
npm run dev
```
Acesse: `http://localhost:5173`

### 3. Build para produção
```bash
npm run build
```

---

## 🖼️ Imagens e Logos

Coloque todos os arquivos de imagem na pasta **`/public/images/`**.

> A pasta `public/images/` já existe no projeto. Basta arrastar os arquivos para dentro dela.

### Logos (obrigatórias)

| Nome do arquivo     | Uso                                               | Fundo recomendado |
|---------------------|---------------------------------------------------|-------------------|
| `logo-light.png`    | Navbar quando fundo é escuro / transparente       | Transparente, logo **dourada** |
| `logo-dark.png`     | Navbar após scroll (fundo branco)                 | Transparente, logo **dourada/escura** |
| `logo-circle.png`   | Menu mobile + marca d'água no Hero                | Transparente, versão circular |
| `favicon.png`       | Aba do navegador                                  | 32×32 ou 64×64px |

**Dica:** Use as 3 variações que você me enviou:
- `logo-light.png` → imagem 1 (fundo cinza com logo dourada) ou recortada sem fundo
- `logo-dark.png`  → mesma logo, mas funciona sobre branco
- `logo-circle.png` → imagem 2 (versão circular)

---

### Fotos da Yasmin (obrigatórias)

| Nome do arquivo     | Seção    | Proporção ideal          | Dica                                |
|---------------------|----------|--------------------------|-------------------------------------|
| `yasmin-hero.jpg`   | Hero     | Retrato — 800×1100px min | Fundo neutro, postura profissional  |
| `yasmin-about.jpg`  | Sobre    | Retrato — 800×1067px min | Pode ser em ambiente de escritório  |

---

## 📁 Estrutura do projeto

```
yasmin-santana/
├── public/
│   └── images/           ← Coloque TODAS as imagens aqui
│       ├── logo-light.png
│       ├── logo-dark.png
│       ├── logo-circle.png
│       ├── favicon.png
│       ├── yasmin-hero.jpg
│       └── yasmin-about.jpg
├── src/
│   ├── components/
│   │   ├── layout/
│   │   │   ├── Navbar.vue
│   │   │   └── Footer.vue
│   │   ├── sections/
│   │   │   ├── Hero.vue
│   │   │   ├── About.vue
│   │   │   ├── Services.vue
│   │   │   ├── Testimonials.vue
│   │   │   └── Contact.vue
│   │   └── ui/
│   │       └── FloatingWhatsapp.vue
│   ├── views/
│   │   └── Home.vue
│   ├── router/
│   │   └── index.js
│   ├── App.vue
│   ├── main.js
│   └── style.css
├── index.html
├── package.json
├── vite.config.js
├── tailwind.config.js
└── postcss.config.js
```

---

## ✏️ Personalizações rápidas

### Trocar número do WhatsApp
Edite os arquivos `FloatingWhatsapp.vue` e `Contact.vue`:
```js
const phone = '5571999999999' // ← coloque o número real aqui (só dígitos)
```

### Trocar e-mail e endereço
Edite `Contact.vue` e `Footer.vue` — busque por:
- `contato@yasminsantana.adv.br`
- `Salvador – BA`

### Trocar número OAB
Busque por `OAB/BA Nº XXXXX` nos arquivos e substitua pelo número real.

### Depoimentos
Edite `Testimonials.vue` — os depoimentos estão no array `testimonials`.
As fotos dos clientes são via Unsplash por padrão. Substitua pelas reais se quiser.

---

## 🎨 Paleta de cores

| Nome       | Hex       | Uso                           |
|------------|-----------|-------------------------------|
| Gold       | `#C9A84C` | Acentos, CTAs, bordas         |
| Gold Light | `#F0D080` | Degradês, destaques           |
| Charcoal   | `#1A1814` | Fundo escuro principal        |
| Ivory      | `#FAFAF8` | Fundo claro (Sobre, Depoimentos) |

---

## 📦 Dependências principais

- **Vue 3** — framework
- **Vue Router 4** — navegação
- **Vite 5** — bundler
- **Tailwind CSS 3** — estilos utilitários
- **Lucide Vue Next** — ícones
