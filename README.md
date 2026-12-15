<div align="center">

# NetoRGB

**Controle leve, simples e unificado para os LEDs RGB do seu PC no Windows.**

🇧🇷 **Português** | 🇺🇸 [English](README.en.md)

[![Versão](https://img.shields.io/badge/vers%C3%A3o-9.2.1-7c3aed?style=for-the-badge)](../../releases/latest)
[![Plataforma](https://img.shields.io/badge/Windows-64--bit-0078D6?style=for-the-badge&logo=windows&logoColor=white)](../../releases/latest)
[![Downloads](https://img.shields.io/github/downloads/NetoAppsBR/NetoRGB/total?style=for-the-badge&label=downloads&color=16a34a&v=2)](../../releases)

[Baixar agora](#-download) • [Recursos](#-recursos) • [Por que eu criei](#-por-que-eu-criei-o-netorgb) • [Como usar](#-como-usar) • [Dúvidas comuns](#-dúvidas-comuns) • [Site](https://netoappsbr.github.io/NetoRGB/)

<br><br>
<img src="preview.png?v=2" alt="Tela do NetoRGB" width="850">

</div>

---

## ✨ Recursos

- **Pronto para usar ao abrir:** já vem no modo **Unificado (OpenRGB + Nativo)** como padrão, com o **OpenRGB 1.1** portátil embutido iniciando automaticamente em segundo plano — seus dispositivos aparecem em poucos segundos, sem precisar ativar nada nas Configurações.
- **15 efeitos de iluminação:** Cor fixa, Respiração, Noite estrelada, Apagado, Ciclo suave, Onda arco-íris, Aurora, Cometa, Visor, Tempestade, Chuva, Brasa, Batimento, Gradiente fixo e Modo Cinema.
- **Perfis personalizáveis:** salve suas combinações favoritas e ative **"Restaurar último perfil ao abrir"** para voltar tudo automático ao iniciar.
- **Sincronizado ou individual:** aplique o mesmo visual em tudo de uma vez ou configure cada dispositivo separado na barra lateral.
- **Aviso automático de conflitos:** ao abrir, o NetoRGB detecta e avisa se houver outros softwares RGB rodando (iCUE, Armoury Crate, SignalRGB, MSI Center, RGB Fusion, NGENUITY, entre outros).
- **Português e Inglês:** detecta automaticamente o idioma do Windows, com opção para trocar manualmente em **Configurações**.
- **Atalho rápido na bandeja do Windows:** desligue ou restaure os LEDs com um clique perto do relógio.
- **Sem pedir administrador:** o NetoRGB roda como usuário comum para periféricos USB e placas-mãe USB.
- **Feedback com privacidade:** gere relatórios de teste direto pelo programa — seu nome de usuário, nome do PC, caminhos de pastas e IP são ocultados automaticamente.

---

## 💬 Por que eu criei o NetoRGB

Oi, eu sou o Neto. Não sou uma empresa nem programador: sou um amador entusiasta de IA e tecnologia. Cansei de ter vários aplicativos só para configurar os LEDs do meu PC e resolvi criar o meu. A ideia, as decisões e os testes no meu PC são meus; o código foi escrito com ajuda de IAs. O NetoRGB nasceu disso: um programa só, simples e em português. Se algo não funcionar, [me conte](../../issues) que eu tento melhorar.

---

## 📥 Download

Baixe a versão mais recente na aba **[Releases](../../releases/latest)**:

| Versão | Arquivo | Recomendado para |
| :--- | :--- | :--- |
| **Instalador (Windows 64-bit)** | `NetoRGB-Setup-9.2.1-x64.exe` | Quem quer instalar normalmente com atalho pronto e suporte opcional à memória RAM RGB |
| **Portátil (ZIP)** | `NetoRGB-9.2.1-Portatil-x64.zip` | Quem prefere só extrair e abrir, sem instalar nada |

> **Aviso do Windows (SmartScreen):** como o programa ainda é independente e não possui certificado digital pago, o Windows pode exibir a tela *"O Windows protegeu o computador"*. Basta clicar em **Mais informações** → **Executar assim mesmo**.

---

## 🚀 Como usar

### Opção 1: Instalador (`.exe`)
1. Baixe `NetoRGB-Setup-9.2.1-x64.exe` na aba **[Releases](../../releases/latest)**.
2. Execute o instalador e siga os passos na tela.
3. Abra o **NetoRGB** pelo atalho criado e aguarde alguns segundos — o OpenRGB incluído inicia sozinho e detecta seus dispositivos automaticamente.

### Opção 2: Versão Portátil (`.zip`)
1. Baixe `NetoRGB-9.2.1-Portatil-x64.zip` na aba **[Releases](../../releases/latest)**.
2. **Antes de extrair:** clique com o botão direito no arquivo `.zip` → **Propriedades** → marque **Desbloquear** → **OK** *(evita que o Windows bloqueie os arquivos do programa)*.
3. Clique com o botão direito no `.zip` e escolha **Extrair tudo…** para uma pasta comum (ex.: `Documentos` ou `Área de Trabalho`).
   > ⚠️ Não abra o programa de dentro do ZIP sem extrair antes.
4. Entre na pasta extraída, abra `NetoRGB9.exe` e aguarde alguns segundos para os dispositivos aparecerem automaticamente.

---

## ❓ Dúvidas comuns

<details>
<summary><b>Meus periféricos USB apareceram, mas minha memória RAM RGB não</b></summary>

O NetoRGB nunca pede para você executar o programa como administrador — periféricos USB e placas-mãe com controlador ARGB via USB funcionam direto.

Para controlar **memória RAM RGB** (que usa o barramento interno `SMBus/I2C` do Windows):
- **Pelo instalador:** marque a opção **"Ativar controle da memória RAM RGB"** durante a instalação. O instalador baixa e instala o driver **PawnIO** (com verificação SHA-256) e cria automaticamente uma tarefa do Windows para a RAM.
- **Depois de instalar:** você também pode ativar o suporte à memória RAM RGB a qualquer momento direto pelo próprio aplicativo.
- **Versão portátil (`.zip`):** a versão portátil não ativa a memória RAM sozinha. Se você usa RAM RGB, prefira o instalador `.exe`.

</details>

<details>
<summary><b>Por que não usar só o OpenRGB?</b></summary>

O OpenRGB é ótimo e é ele que conversa com a maior parte do hardware por baixo do NetoRGB. A diferença é o jeito de usar: o NetoRGB já traz o OpenRGB 1.1 e inicia ele sozinho em segundo plano, tem uma tela mais simples em português, 15 efeitos prontos, perfis, atalho na bandeja para apagar ou restaurar os LEDs e aviso quando outro programa de RGB está rodando. Também controla alguns aparelhos que o OpenRGB não controla, por drivers próprios.

Se você gosta de ajustar tudo em detalhe, o OpenRGB sozinho pode ser melhor para você. Se quer abrir e usar, o NetoRGB foi feito para isso.

</details>

<details>
<summary><b>Os LEDs estão piscando ou não obedecem às cores</b></summary>

Outros programas de controle RGB (como **iCUE**, **Armoury Crate**, **SignalRGB**, **MSI Center**, **RGB Fusion**, **NGENUITY**, etc.) podem disputar o controle dos LEDs. O próprio NetoRGB já avisa ao abrir quando encontra algum deles rodando — feche-os antes de usar o NetoRGB.

</details>

<details>
<summary><b>Como enviar sugestões ou relatar um problema?</b></summary>

1. Clique com o botão direito no ícone do **NetoRGB** na bandeja do Windows (perto do relógio).
2. Escolha **Relatório de teste e feedback…**
3. Escreva o que funcionou ou o problema encontrado, salve o relatório e envie abrindo uma nova discussão na aba **[Issues](../../issues)** aqui no GitHub.

</details>

<details>
<summary><b>Como desinstalar?</b></summary>

- **Versão instalada:** desinstale normalmente pelo Windows em *Aplicativos instalados*.
- **Versão portátil:** feche o NetoRGB (botão direito na bandeja → **Sair**) e apague a pasta extraída.
- Se quiser remover também as configurações e perfis salvos, apague a pasta `%APPDATA%\NetoRGB9`.

</details>

---

## ❤️ Apoie o projeto

O **NetoRGB** é grátis para uso pessoal e feito de forma independente. Se o programa te ajudou e você quiser apoiar o desenvolvimento de novas versões e melhorias, qualquer contribuição faz diferença!

![Pix](https://img.shields.io/badge/Apoiar_via-Pix-32BCAD?style=for-the-badge&logo=pix&logoColor=white)

**Chave Pix (aleatória — clique no ícone à direita para copiar):**
```text
969c9844-a6cc-426d-a8fd-e718f8aabb32
```

> ⭐ **Não pode doar agora?** Deixar uma **Estrela (Star)** lá no topo da página já ajuda muito a divulgar o projeto!

---

## 📄 Licença, Créditos e OpenRGB

- **Licença do NetoRGB:** consulte o arquivo [`LICENSE`](LICENSE).
- O **NetoRGB** é um projeto independente e não é afiliado nem oficial do OpenRGB.
- Este pacote inclui o **OpenRGB 1.1** portátil oficial, sem modificações, na subpasta `openrgb\`, executado como processo separado e acessado pelo NetoRGB apenas via comunicação local (`127.0.0.1:6742`).
- **Licença do OpenRGB:** GPL-2.0 (consulte `openrgb\LICENSE` e `openrgb\LEIA-ME-OPENRGB.txt` dentro do pacote).
- **Código-fonte do OpenRGB 1.1:** disponível para download direto na nossa aba **[Releases](../../releases/latest)** junto com os arquivos do programa, além do [repositório oficial do OpenRGB](https://gitlab.com/CalcProgrammer1/OpenRGB).
