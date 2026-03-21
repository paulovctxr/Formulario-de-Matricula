# 🌟 Formulário de Matrícula — Estrelas do Amanhã

![Preview do projeto](picture.png)

Formulário web para matrícula de crianças na escola de educação infantil **Estrelas do Amanhã**. Desenvolvido com HTML e CSS puro, sem dependências externas ou frameworks.

## 📋 Seções do formulário

1. **Informações da criança** — nome completo, data de nascimento, sexo, informações médicas e upload da certidão de nascimento.
2. **Endereço residencial** — CEP, rua, número, cidade e estado (com campos preenchidos automaticamente).
3. **Informações do responsável** — nome, telefone e e-mail com validação.
4. **Opções de matrícula** — seleção de turno (Manhã/Tarde) e esporte (Futebol, Basquete, Natação, Yoga, Volley, Boxe).
5. **Termos e condições** — aceite dos termos com checkbox personalizado.

## 🗂️ Estrutura do projeto

```
├── index.html
├── assets/
│   ├── icons/          # Ícones SVG utilizados no formulário
│   └── pana.svg        # Ilustração decorativa
└── styles/
    ├── index.css       # Ponto de entrada dos estilos
    ├── global.css      # Reset, variáveis CSS e utilitários
    ├── layout.css      # Grid principal (main + aside)
    ├── forms.css       # Estilos gerais do formulário
    └── fields/
        ├── index.css   # Ponto de entrada dos campos
        ├── input.css   # Inputs, selects, textareas e labels
        ├── droparea.css # Área de upload de arquivo
        ├── radio.css   # Campos de radio customizados
        ├── checkbox.css # Checkbox customizado
        └── buttons.css # Botões
```

## 🎨 Tecnologias utilizadas

- **HTML5** semântico
- **CSS3** com Custom Properties (variáveis), CSS Nesting e Grid Layout
- **Google Fonts** — Roboto Condensed

## 🚀 Como executar

Por ser um projeto estático, basta abrir o arquivo `index.html` diretamente no navegador ou usar uma extensão como o **Live Server** no VS Code.
