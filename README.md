# 🌐 Microsite Web Summit 2026 em HTML e CSS

- Este projeto consiste num microsite de várias páginas sobre a Web Summit 2026 (Lisboa, 9 a 12 de novembro), desenvolvido em HTML e CSS com a biblioteca Bootstrap. O site permite ao visitante conhecer o evento, consultar o programa, ver alguns oradores e fazer a inscrição.

## 🔧 Páginas

- O site é composto pelas seguintes páginas:
- Início (index.html): Apresenta o evento com título, datas, imagem e uma breve introdução. Tem um botão que leva diretamente ao programa.
- Programa (programa.html): Mostra algumas das sessões de cada dia (9, 10, 11 e 12 de novembro), com horário e descrição. Cada dia está num acordeão que se abre e fecha ao clicar.
- Oradores (oradores.html): Apresenta 4 oradores (Nick Durkin, Eric Jing, Nicholas Johnston e Holger Stark) em cartões com foto, descrição e cargo.
- Contactos (contacto.html): Contém o formulário de inscrição com email, palavra-passe, tipo de participante (lista de escolha) e caixa para aceitar os termos. No final tem um mapa do Google Maps com a localização do evento (MEO Arena).

## 🧠 Funcionamento

- Todas as páginas têm um menu de navegação no topo, que indica a página atual e liga às restantes.
- O Bootstrap é carregado através de uma ligação à internet (CDN), por isso é preciso ligação à internet para o site aparecer com o estilo completo.
- O ficheiro css/estilo.css personaliza o aspeto do site: cor roxa nos títulos, menu, cartões e acordeões, fundo cinzento claro e tamanhos de texto.
- A pasta images contém a imagem principal da Web Summit e as fotografias dos 4 oradores.
- O formulário de inscrição é apenas visual: ainda não envia nem guarda os dados.

## 📁 Estrutura

- index.html, programa.html, oradores.html e contacto.html: as 4 páginas do site.
- css/estilo.css: estilos personalizados.
- images/: imagens usadas no site.

## ▶️ Como executar

- Não é preciso instalar nada.
- Abre o ficheiro index.html no browser (duplo clique ou botão direito, "Abrir com").
- Navega pelo menu para ver as restantes páginas.
