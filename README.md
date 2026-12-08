# Dra. Camila Nutri — Nutricionista Clínica e Esportiva

Landing page estática de uma nutricionista fictícia, criada como projeto de estudo e prática de front-end.

> Apesar do nome do repositório (`clinica-medica`), o conteúdo do site é de nutrição — a página apresenta a "Dra. Camila Nutri", nutricionista clínica e esportiva. Os dados do site (nome da profissional, telefones, endereço, preços e estatísticas como "+3.000 pacientes") são fictícios e ilustrativos. Não há nenhuma profissional ou clínica real por trás desta página.

## O que a página tem

- **Hero** em tela cheia com imagem de fundo, chamada para agendamento de consulta e estatísticas
- **Sobre** a profissional, com 3 diferenciais (formação, abordagem científica, atendimento humanizado)
- **Galeria** com 5 fotos do consultório e de alimentação saudável
- **Serviços** — 6 cards: Consulta Nutricional, Emagrecimento Saudável, Nutrição Esportiva, Reeducação Alimentar, Nutrição Funcional e Acompanhamento Online
- **Benefícios** — 6 itens
- **Resultados** — 3 cards de resultados de pacientes
- **Depoimentos** — 4 depoimentos de pacientes
- **FAQ** — 7 perguntas e respostas em acordeão
- **Contato** — endereço, telefone e botão de WhatsApp (o número usado é um placeholder)

## Tecnologias

- HTML5 semântico
- CSS3 puro (sem frameworks), com 3 breakpoints responsivos (`@media`)
- JavaScript puro (sem bibliotecas), com:
  - menu mobile (hambúrguer)
  - rolagem suave para as âncoras, descontando a altura do header fixo
  - acordeão do FAQ
  - efeito de sombra no header ao rolar a página
  - animações de entrada dos cards com `IntersectionObserver`
- Imagens externas do Unsplash (não há arquivos de imagem no repositório)

Não há back-end, build nem dependências: o site é 100% estático. Também não há formulário de contato — o contato é feito pelos links de WhatsApp e telefone exibidos na página.

## Estrutura

```
clinica-medica/
├── index.html   # toda a estrutura da página
├── style.css    # toda a estilização
└── script.js    # interações (menu, FAQ, animações)
```

## Como rodar localmente

Basta abrir o arquivo `index.html` no navegador.

Ou, se preferir um servidor local simples:

```bash
python3 -m http.server 8000
```

E acessar `http://localhost:8000`.

## Demonstração

Acesse a versão publicada no GitHub Pages:

https://henrique-martinss.github.io/clinica-medica/
