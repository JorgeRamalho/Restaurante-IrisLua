# Restaurante Íris Lua

Site do restaurante Íris Lua para quem pede em casa ou visita o salão com a família.

🌐 **Site:** [https://restaurante-iris-lua.vercel.app/](https://restaurante-iris-lua.vercel.app/)  
📂 **Repositório:** [github.com/JorgeRamalho/Restaurante-IrisLua](https://github.com/JorgeRamalho/Restaurante-IrisLua)

## Sobre

O Íris Lua é um restaurante de cozinha contemporânea, na Vila Madalena, com cardápio pensado para o salão e para a entrega. A página junta pratos, pagamentos (incluindo vale-refeição e vale-alimentação), cupons e um espaço kids, no mesmo ritmo de um pedido por aplicativo.

## Funcionalidades

- Cardápio digital por categorias (destaques, entradas, pratos, doces e bebidas), com foto, descrição e preço
- Sacola com quantidade, subtotal, taxa de entrega e total
- Escolha entre entrega e retirada no balcão
- Cupons de percentual, valor fixo e frete grátis, salvos no navegador e aplicados na sacola
- Pagamentos em Pix, cartão de crédito, cartão de débito, dinheiro e no aplicativo, além dos tickets de refeição e alimentação
- Carrossel de momentos do restaurante, galeria de fotos e seção do Espaço Kids
- Atalhos para iFood, 99Food, Uber Eats e WhatsApp
- Menu para celular e barra de navegação na parte de baixo da tela

## Tecnologias

- HTML, CSS e JavaScript — página publicada em `index.html`, estilos em `css/` e comportamento em `js/app.js`
- React e TypeScript — interface em `src/`, com Vite, Framer Motion e Lucide React (não é a página montada pelo `index.html` atual)
- Vite — servidor local e geração dos arquivos publicados

## Como executar

É preciso ter Node.js e npm instalados.

```bash
git clone https://github.com/JorgeRamalho/Restaurante-IrisLua.git
cd Restaurante-IrisLua
npm install
npm run dev
```

O site abre em `http://localhost:5173`.

Esse comando sobe a página de `index.html`. A interface React em `src/` continua no repositório, mas não é a página aberta por esse comando. Como a página publicada é HTML estático, também dá para abri-la pelo arquivo `index.html` ou por um servidor local na raiz do projeto.

## Estrutura do projeto

| Pasta ou arquivo | Função |
| --- | --- |
| `index.html` | Página do restaurante |
| `css/` | Estilos da página |
| `js/app.js` | Cardápio, sacola, cupons e navegação |
| `src/` | Interface em React e TypeScript |
| `public/` | Ícones servidos pelo Vite |

## Autor

**Jorge R. Barbosa**  
💼 LinkedIn: [jorge-ramalho-barbosa-aabb0417b](https://www.linkedin.com/in/jorge-ramalho-barbosa-aabb0417b/)  
👾 GitHub: [JorgeRamalho](https://github.com/JorgeRamalho)  
☎️ Contato: (41) 99143-4153

## Licença

Este projeto está sob a licença MIT.
