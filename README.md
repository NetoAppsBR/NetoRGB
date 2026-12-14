# NetoRGB
Controle leve e simples para os LEDs RGB do seu PC no Windows.
<div align="center">

# Neto RGB

**Controle leve, simples e unificado para os LEDs RGB do seu PC no Windows.**

[![Versão](https://img.shields.io/badge/vers%C3%A3o-9.1.0-7c3aed?style=for-the-badge)](../../releases/latest)
[![Plataforma](https://img.shields.io/badge/Windows-64--bit-0078D6?style=for-the-badge&logo=windows&logoColor=white)](../../releases/latest)
[![Downloads](https://img.shields.io/github/downloads/NetoAppsBR/NetoRGB/total?style=for-the-badge&label=downloads&color=16a34a)](../../releases)

[Baixar agora](#-download) • [Recursos](#-recursos) • [Como usar](#-como-usar) • [Dúvidas comuns](#-dúvidas-comuns) • [Apoie o projeto](#-apoie-o-projeto)

<!--
  DICA: Tire um print bonito da tela do Neto RGB, suba a imagem no GitHub
  e troque o link abaixo para o programa aparecer logo na capa!
  ![Captura de tela do Neto RGB](link-da-sua-imagem.png)
-->

</div>

---

## ✨ Recursos

- **Pronto para usar:** já vem com o **OpenRGB 1.1** embutido rodando em segundo plano (sem abrir janelas extras).
- **15 efeitos de iluminação:** controle cores, brilho e animações com facilidade.
- **Sincronizado ou individual:** aplique o mesmo visual em tudo de uma vez ou configure cada dispositivo separado na barra lateral.
- **Atalho rápido na bandeja do Windows:** desligue ou restaure os LEDs com um clique perto do relógio.
- **Seguro para periféricos USB:** funciona sem precisar de permissão de administrador para teclados, mouses, headsets e controladoras USB.
- **Feedback com privacidade:** gere relatórios de teste direto pelo programa — seu nome de usuário, nome do PC, caminhos de pastas e IP são ocultados automaticamente.

---

## 📥 Download

Baixe a versão mais recente na aba **[Releases](../../releases/latest)**:

| Versão | Arquivo | Recomendado para |
| :--- | :--- | :--- |
| **Instalador (Windows 64-bit)** | `NetoRGB9-Setup-9.1.0-x64.exe` | Quem quer instalar normalmente com atalho pronto |
| **Portátil (ZIP)** | `NetoRGB9-Tester.zip` | Quem prefere só extrair e abrir, sem instalar nada |

> **Aviso do Windows (SmartScreen):** como o programa ainda é independente e não possui certificado digital pago, o Windows pode exibir a tela *"O Windows protegeu o computador"*. Basta clicar em **Mais informações** → **Executar assim mesmo**.

---

## 🚀 Como usar

### Opção 1: Instalador (`.exe`)
1. Baixe `NetoRGB9-Setup-9.1.0-x64.exe` na aba **[Releases](../../releases/latest)**.
2. Execute o instalador e siga os passos na tela.
3. Abra o **Neto RGB** pelo atalho criado.

### Opção 2: Versão Portátil (`.zip`)
1. Baixe `NetoRGB9-Tester.zip` na aba **[Releases](../../releases/latest)**.
2. **Antes de extrair:** clique com o botão direito no arquivo `.zip` → **Propriedades** → marque **Desbloquear** → **OK** *(evita que o Windows bloqueie os arquivos do programa)*.
3. Clique com o botão direito no `.zip` e escolha **Extrair tudo…** para uma pasta comum (ex.: `Documentos` ou `Área de Trabalho`).
   > ⚠️ Não abra o programa de dentro do ZIP sem extrair antes.
4. Entre na pasta extraída e abra o executável do Neto RGB.

### Configuração inicial recomendada (Modo OpenRGB)
1. Na janela do Neto RGB, clique em **Configurações**.
2. Em **Modo de controle**, selecione **OpenRGB**.
3. Deixe marcada a opção **Iniciar automaticamente o OpenRGB incluído**.
4. Clique em **Salvar** e aguarde cerca de **4 a 6 segundos** — seus dispositivos RGB serão detectados automaticamente.

---

## ❓ Dúvidas comuns

<details>
<summary><b>Meus periféricos USB apareceram, mas minha memória RAM ou placa-mãe não</b></summary>

Por segurança, o Neto RGB roda sem permissão de administrador — o que já funciona para teclados, mouses, headsets, controladoras USB e placas-mãe com controlador ARGB via USB.

Memórias RAM RGB e placas-mãe mais antigas usam comunicação interna (`SMBus/I2C`), que no Windows exige permissão de administrador e o driver **PawnIO**:
1. Instale o [PawnIO](https://pawnio.eu).
2. Abra o OpenRGB manualmente como **Administrador** com a opção **SDK Server** ativada (porta `6742`).
3. O Neto RGB detectará o OpenRGB aberto automaticamente.

</details>

<details>
<summary><b>Os LEDs estão piscando ou não obedecem às cores</b></summary>

Feche outros programas de controle RGB antes de usar o Neto RGB (como **iCUE**, **Armoury Crate**, **RGB Fusion**, **NGENUITY**, **SignalRGB**, etc.) para evitar conflito no controle dos LEDs.

</details>

<details>
<summary><b>Como enviar sugestões ou relatar um problema?</b></summary>

1. Clique com o botão direito no ícone do **Neto RGB** na bandeja do Windows (perto do relógio).
2. Escolha **Relatório de teste e feedback…**
3. Escreva o que funcionou ou o problema encontrado, salve o relatório e envie abrindo uma nova discussão na aba **[Issues](../../issues)** aqui no GitHub.

</details>

<details>
<summary><b>Como desinstalar?</b></summary>

- **Versão portátil:** feche o Neto RGB (botão direito na bandeja → **Sair**) e apague a pasta extraída.
- **Versão instalada:** desinstale normalmente pelo Windows em *Aplicativos instalados*.
- Se quiser remover também as configurações salvas, apague a pasta `%APPDATA%\NetoRGB9`.

</details>

---

## ❤️ Apoie o projeto

O **Neto RGB** é gratuito e feito de forma independente. Se o programa te ajudou e você quiser apoiar o desenvolvimento de novas versões e melhorias, qualquer contribuição faz diferença!

<!--
  Troque os links abaixo pelos seus (ou apague as linhas que não for usar):
-->

[![Apoiar via Pix / LivePix](https://img.shields.io/badge/Apoiar_via-Pix-32BCAD?style=for-the-badge&logo=pix&logoColor=white)](https://SEU-LINK-DO-PIX-OU-LIVEPIX)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Pague_um_caf%C3%A9-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/SEU-USUARIO)

> ⭐ **Não pode doar agora?** Deixar uma **Estrela (Star)** lá no topo da página já ajuda muito a divulgar o projeto!

---

## 📄 Créditos e OpenRGB

O **Neto RGB** é um projeto independente e não é afiliado nem oficial do OpenRGB.

Este pacote inclui o **OpenRGB 1.1** portátil oficial, sem modificações, na subpasta `openrgb\`, executado como processo separado e acessado pelo Neto RGB apenas via comunicação local (`127.0.0.1:6742`).

- **Licença do OpenRGB:** GPL-2.0 (consulte `openrgb\LICENSE` e `openrgb\LEIA-ME-OPENRGB.txt` dentro do pacote).
- **Código-fonte do OpenRGB 1.1:** disponível para download direto na nossa aba **[Releases](../../releases/latest)** junto com os arquivos do programa, além do [repositório oficial do OpenRGB](https://gitlab.com/CalcProgrammer1/OpenRGB).
