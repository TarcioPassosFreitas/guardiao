# Guardião

**Monitor local de violência na tela do computador.** Reconhece cenas de briga entre pessoas no que aparece na tela, guarda a evidência no próprio computador e avisa o responsável por e-mail, sem enviar imagem nenhuma.

### [⬇ Baixar para Windows](../../releases/latest/download/Guardiao-Instalar.exe)

Windows 10 ou 11, 64 bits · não precisa de placa de vídeo · gratuito · [página do projeto](https://tarciopassosfreitas.github.io/guardiao/) · [todas as versões](../../releases)

---

## Como usar

1. **Baixe e abra** `Guardiao-Instalar.exe`. Ele instala só para o seu usuário, sem pedir senha de administrador, e cria os atalhos.
2. **Configure o aviso.** O instalador abre a configuração no fim: ela pergunta o e-mail que vai receber os avisos e a conta que vai enviá-los, guarda a senha cifrada no próprio computador e manda uma mensagem de teste. Só termina se o teste chegar.
3. **Inicie** pelo atalho **Guardião** na área de trabalho e deixe a janela aberta. Para parar, feche a janela.

Prefere sem instalador? Baixe [`Guardiao-windows.zip`](../../releases/latest/download/Guardiao-windows.zip), extraia a pasta e use `1-CONFIGURAR.bat` e `2-INICIAR.bat`.

> **Gmail:** a senha comum é recusada. Crie uma *senha de aplicativo* em [myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords) e use essa.

> **Aviso do Windows:** o programa não tem assinatura digital paga, então o Windows pode mostrar "O Windows protegeu o computador". Clique em *Mais informações* e em *Executar assim mesmo*. Cada versão traz o SHA-256 do arquivo na página de download, para quem quiser conferir.

## O que acontece no computador

```mermaid
flowchart LR
    A[Tela<br/>3 capturas por segundo] --> B[Classificador<br/>EfficientNet-B0 em CPU]
    B --> C{5 capturas suspeitas<br/>em 10 segundos?}
    C -- não --> A
    C -- sim --> D[Evidência gravada<br/>em Documentos]
    D --> E[E-mail ao responsável<br/>sem imagem]
```

- **Nenhuma imagem sai do computador.** A análise é feita ali mesmo; não há servidor.
- O e-mail informa a categoria, o horário e onde o arquivo ficou. Para ver a imagem, o responsável vai até o computador.
- Quando o vídeo é pequeno na tela, a imagem é examinada em 25 regiões, para não perder conteúdo em janela.
- Toda decisão fica registrada (modelo, versão, nota e ação) e pode ser conferida depois.

## O que foi medido

Avaliação com 285 clipes de teste reproduzidos na tela em cinco tamanhos, em um notebook comum (Intel Core i5-1335U, sem placa de vídeo dedicada):

| Situação | Resultado |
|---|---|
| Cena violenta em tela cheia gera aviso | 84% (78 de 93) |
| Cena violenta com o vídeo em 30% da largura | 73% (61 de 83) |
| Tempo até o aviso | cerca de 2 segundos |
| Cena sem violência gera aviso indevido | 1,5% (6 de 406) |
| Tela parada gera aviso indevido | 4,7% (14 de 300) |

## Leia antes de usar

- **Ele erra.** Trate cada aviso como motivo para conversar, e não como prova.
- **Só violência física em imagem.** Não lê conversas, não ouve áudio e não detecta aliciamento. Conteúdo de teor sexual fica para uma segunda versão.
- **Vídeo muito pequeno é difícil:** com o vídeo em 12% da largura da tela, só uma em cada cinco cenas gera aviso.
- **A pessoa acompanhada fica sabendo.** O programa mostra uma notificação ao iniciar e a cada evento. Converse com ela antes de instalar.
- **As evidências não são cifradas.** Ficam em `Documentos\Guardiao`, e quem usa aquela conta do Windows consegue abrir e apagar.
- **Use apenas em computador seu** ou de menor sob sua responsabilidade.

Para remover, feche a janela e apague a pasta do programa e `Documentos\Guardiao`.

## Sobre o projeto

Trabalho de Conclusão de Curso em Engenharia de Computação na Universidade Estadual de Feira de Santana (UEFS), 2026.

- **Autor:** Tárcio Passos Freitas
- **Orientadora:** Pâmela Michele Cândida Cortez

Este repositório distribui o programa pronto e é atualizado automaticamente a cada nova versão. O código-fonte fica em repositório separado, que será aberto após a entrega do trabalho e a submissão do artigo.

O programa é oferecido gratuitamente, como está, sem garantia de funcionamento. Dúvidas e problemas: abra uma [issue](../../issues).
