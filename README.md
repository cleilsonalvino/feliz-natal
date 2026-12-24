# Feliz Natal

Cartão interativo de Natal com uma árvore 3D, abertura em tela cheia, mensagens bíblicas e trilha sonora.

O projeto foi criado como uma página web estática e pode ser compartilhado diretamente ou publicado em um servidor.

## Recursos

- Árvore de Natal 3D criada com Three.js.
- Rotação da árvore por arraste ou por movimento automático.
- Alternância entre luzes douradas e luzes coloridas.
- Abertura cinematográfica em tela cheia.
- Mensagens de Natal para navegação por botões ou teclado.
- Personalização do nome pelo parâmetro `nome` na URL.
- Música de fundo com controle de ligar e desligar som.
- Efeito de clique sonoro nos avanços da apresentação.
- Layout responsivo e suporte à preferência de movimento reduzido.

## Estrutura

```text
arvoreNatal/
├── index.html
├── musica-fundo.mp3
├── clique.mp3
└── README.md
```

## Como executar

1. Mantenha todos os arquivos na mesma pasta.
2. Abra `index.html` em um navegador moderno.

Para servir em um endereço local, por exemplo com Python:

```powershell
py -m http.server 8000
```

Depois, acesse `http://localhost:8000`.

Uma alternativa com Node.js e o pacote `npx`:

```powershell
npx serve .
```

## Personalizacao

Para exibir um nome no cartão, adicione o parâmetro `nome` ao endereço:

```text
index.html?nome=Maria
```

Com um servidor local:

```text
http://localhost:8000/?nome=Maria
```

O nome pode ter até 40 caracteres. Quando o parâmetro não for informado, a página exibirá "Para você".

## Controles

- Use os botoes **Continuar**, **Anterior** e **Rever a abertura** para navegar.
- Use as teclas de seta para avancar ou voltar durante a abertura.
- Use `Esc` para fechar a abertura.
- Arraste a árvore para girá-la.
- Use **Trocar as luzes** para alternar o esquema de cores.
- Use **Desligar som** ou **Ligar som** para controlar o audio.

## Dependencias

A pagina utiliza recursos carregados pela internet:

- [Three.js r128](https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js)
- [Google Fonts](https://fonts.google.com/) com as fontes Cinzel e Inter

Os arquivos locais `musica-fundo.mp3` e `clique.mp3` devem permanecer junto de `index.html`.

## Compatibilidade

Requer um navegador com suporte a JavaScript, HTML5 Audio e WebGL. O navegador pode solicitar uma primeira interacao do usuario antes de liberar o audio automaticamente.
