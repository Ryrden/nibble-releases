<div align="center">

<img src="images/cover.png" width="900" alt="DiskLens: veja o que encheu seu disco" />

# DiskLens: veja o que encheu seu disco no Windows

**Mostra qual app ou jogo ocupou seu espaço e quando, e limpa o que é seguro limpar. Para Windows 10 e 11.**

### [⬇ Baixar o DiskLens para Windows](https://github.com/Ryrden/disklens-releases/releases/latest/download/DiskLens-win-x64.zip)

[Instalar](#instalar) · [Privacidade](#privacidade) · [Perguntas](#perguntas) · [English](README.md)

<img src="images/what-filled-it.png" width="900" alt="DiskLens mostrando quanto espaço cada jogo e app ocupou em cada dia" />

<sub>A janela real em modo de demonstração. Este disco é inventado. Por enquanto, o app está em inglês.</sub>

</div>

## O que ele faz

- **O que encheu, e quando.** Veja quais jogos e apps cresceram, dia a dia. Funciona desde o primeiro escaneamento.
- **Um mapa do disco.** Cada pasta é uma caixa: quanto maior a caixa, mais espaço ela ocupa.
- **Limpeza sem medo.** Só caches e sobras que os apps criam de novo. Você vê a lista antes, e tudo vai para a Lixeira.
- **Um escaneamento por dia.** Ao lado do relógio, ele mantém o histórico em dia e avisa quando muito espaço some.
- **Atualização em um clique.** Seu histórico e suas configurações continuam como estão.

<img src="images/clean-up.png" width="900" alt="A página de limpeza do DiskLens, com arquivos temporários, caches de shaders e de navegadores" />

## Instalar

1. **[Baixe o DiskLens](https://github.com/Ryrden/disklens-releases/releases/latest/download/DiskLens-win-x64.zip)** (cerca de 70 MB) e descompacte onde quiser. Não tem instalador.
2. Abra o `DiskLens.exe`. Ele não pede permissão de administrador.

Precisa de Windows 10 ou 11, 64 bits.

> [!NOTE]
> O DiskLens ainda não tem assinatura digital, então o Windows pode mostrar "O Windows protegeu o computador". Se você baixou desta
> página, clique em **Mais informações** e depois em **Executar assim mesmo**.

## Privacidade

O DiskLens lê os nomes, tamanhos e datas dos arquivos, nunca o conteúdo. Tudo fica no seu PC. Ele só usa a internet para perguntar
ao GitHub se há uma versão nova, e dá para desligar isso.

## Perguntas

### O que ele apaga?

Nada até você apertar o botão. Depois, só o que você marcou: temporários parados há 2 dias, caches de shaders, de navegadores e de
apps, relatórios de erro e caches de pacotes. Nunca documentos, jogos salvos, senhas ou o registro.

### Limpei e o espaço livre não mudou. Por quê?

O que você limpa vai para a Lixeira. O espaço fica livre quando você a esvazia.

### Como ele sabe o passado no primeiro escaneamento?

Pelas datas dos arquivos que ainda estão no disco, então esses dias são uma estimativa. Dali em diante, ele compara um escaneamento
com o seguinte.

## Achou um problema?

[Abra uma issue](https://github.com/Ryrden/disklens-releases/issues/new). As issues são públicas, então não coloque dados pessoais nem
nomes de pastas.
