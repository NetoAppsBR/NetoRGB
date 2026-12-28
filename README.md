<div align="center">

# NetoRGB

**Controle leve, simples e unificado para os LEDs RGB do seu PC no Windows.**

🇧🇷 **Português** | 🇺🇸 [English](README.en.md)

[![Versão](https://img.shields.io/github/v/release/NetoAppsBR/NetoRGB?style=for-the-badge&label=vers%C3%A3o&color=7c3aed)](../../releases/latest)
[![Plataforma](https://img.shields.io/badge/Windows-64--bit-0078D6?style=for-the-badge&logo=windows&logoColor=white)](../../releases/latest)
[![Licença](https://img.shields.io/badge/licen%C3%A7a-gr%C3%A1tis_para_uso_pessoal-16a34a?style=for-the-badge)](LICENSE)

[Baixar agora](#-download) • [Novidades](#-novidades-da-versão-1020) • [Recursos](#-recursos) • [Por que eu criei](#-por-que-eu-criei-o-netorgb) • [Como usar](#-como-usar) • [Dúvidas comuns](#-dúvidas-comuns) • [Site](https://netoappsbr.github.io/NetoRGB/)

<br><br>
<img src="preview.png?v=3" alt="Tela do NetoRGB" width="850">

</div>

---

## 🆕 Novidades da versão 10.2.0

- **2ª cor em todos os efeitos compatíveis:** abas **Principal** e **2ª cor** com modo **Automático** ou **Personalizado**, transição suave (OkLab) e botão **⇄ Inverter**. Perfis antigos continuam funcionando normalmente.
- **8 novos efeitos (agora são 23 no total):** **Dividido**, **Onda dupla**, **Pulso central**, **Matrix**, **Chama**, **Alternado**, **Confete** e **Radar duplo**. Todos funcionam também em dispositivos de 1 LED.
- **Seletor mais limpo e grade ampliada:** as duas abas compartilham a paleta de cores e o campo `#HEX`, e a grade de efeitos extras (**•••**) foi ampliada para 4×5 refletindo as duas cores ao vivo.
- **Sincronia entre dispositivos:** todos os efeitos mantêm consistência visual entre teclado, memória RAM, SSD e ventoinhas.

---

## ✨ Recursos

- **Pronto para usar ao abrir:** já vem no modo **Unificado (OpenRGB + Nativo)** como padrão, com o **OpenRGB 1.1** portátil embutido iniciando automaticamente em segundo plano — seus dispositivos aparecem em poucos segundos, sem precisar ativar nada nas Configurações.
- **23 efeitos de iluminação (com suporte a 2ª cor):** Cor fixa, Respiração, Noite estrelada, Apagado, Ciclo suave, Onda arco-íris, Aurora, Cometa, Visor, Tempestade, Chuva, Brasa, Batimento, Gradiente fixo, Modo Cinema, Dividido, Onda dupla, Pulso central, Matrix, Chama, Alternado, Confete e Radar duplo.
- **Perfis personalizáveis:** salve suas combinações favoritas — o último perfil utilizado é restaurado automaticamente sempre que o NetoRGB abre.
- **Automações:** escolha um perfil para cada jogo ou programa e defina um horário para apagar os LEDs ou trocar de perfil.
- **Controle por voz com Alexa (opcional):** integração via **Sinric Pro** (desligada por padrão) para ligar, desligar, mudar cor e brilho dos LEDs por voz. Suas chaves ficam criptografadas apenas no seu PC usando Windows DPAPI.
- **Atualizador integrado:** verifica 1 vez por dia se há versão nova (dá para desligar nas **Configurações**). Cada atualização é validada com assinatura digital **RSA-3072** e hash **SHA-256**, e nada é baixado ou instalado sem sua confirmação.
- **Sincronizado ou individual:** aplique o mesmo visual em tudo de uma vez ou configure cada dispositivo separado na barra lateral.
- **Aviso automático de conflitos:** ao abrir, o NetoRGB detecta e avisa se houver outros softwares RGB rodando (iCUE, Armoury Crate, SignalRGB, MSI Center, RGB Fusion, Razer Synapse, G HUB, NGENUITY, entre outros).
- **Português e Inglês:** detecta automaticamente o idioma do Windows, com opção para trocar manualmente em **Configurações**.
- **Atalho rápido na bandeja do Windows:** desligue ou restaure os LEDs com um clique perto do relógio.
- **Uso como usuário comum:** o NetoRGB roda como usuário comum para controlar dispositivos USB; apenas o instalador e a ativação opcional do controle de memória RAM RGB (que instala o driver PawnIO e cria a tarefa do Windows) pedem autorização de administrador (UAC).
- **Feedback com privacidade:** gere relatórios de teste direto pelo programa — seu nome de usuário, nome do PC, caminhos de pastas e IP são ocultados automaticamente.

---

## 💬 Por que eu criei o NetoRGB

Oi, eu sou o Neto. Criei este projeto porque queria controlar a iluminação do meu PC sem depender de vários aplicativos. Eu cuido da ideia, das decisões e dos testes no meu próprio PC, e desenvolvi o código com a ajuda de ferramentas de IA. Se algo não funcionar, [conte para mim](../../issues) — vou tentar melhorar.

---

## 📥 Download

Baixe a versão mais recente na aba **[Releases](../../releases/latest)**:

| Versão | Arquivo | Recomendado para |
| :--- | :--- | :--- |
| **Instalador (Windows 64-bit)** | `NetoRGB-Setup-10.2.0-x64.exe` | Quem quer instalar normalmente com atalho pronto e suporte opcional à memória RAM RGB |
| **Portátil (ZIP)** | `NetoRGB-10.2.0-Portatil-x64.zip` | Quem prefere só extrair e abrir, sem instalar nada |

### Conferindo a integridade (SHA-256)
Todo Release inclui o arquivo `SHA256SUMS.txt`. Para conferir o hash do arquivo baixado no PowerShell:

```powershell
Get-FileHash .\NetoRGB-Setup-10.2.0-x64.exe -Algorithm SHA256
```

Compare o código exibido com o valor listado em `SHA256SUMS.txt`. Os códigos da v10.2.0 são:

| Arquivo | SHA-256 |
| :--- | :--- |
| `NetoRGB-Setup-10.2.0-x64.exe` | `82a22e1f80c12a2f3fc8d11d44e5fee374b702b416d9a4f588c14e20881eb2a6` |
| `NetoRGB-10.2.0-Portatil-x64.zip` | `bc6bd1e3711b469adaa13f020fa564af2aeb5594f32fd5f0a8b0e85287f9be27` |

> **Aviso do Windows (SmartScreen e Smart App Control):** baixe o NetoRGB apenas pela página oficial de **[Releases](../../releases/latest)** e confira o hash **SHA-256** antes de executar. Como o programa é grátis, independente e não possui certificado digital pago, o Windows pode exibir a tela *"O Windows protegeu o computador"* — após confirmar que o arquivo veio da fonte oficial e que o SHA-256 bate, você pode clicar em **Mais informações** → **Executar assim mesmo**. Em PCs com o **Smart App Control** do Windows 11 ligado no modo de imposição, o Windows pode bloquear aplicativos sem certificado pago por completo.

---

## 🚀 Como usar

> **Antes de abrir, feche os outros programas de RGB.** Dois programas mandando cor ao mesmo tempo fazem os LEDs piscarem ou voltarem para outra cor. Feche iCUE, Armoury Crate, SignalRGB, MSI Center, RGB Fusion, Razer Synapse, G HUB, NGENUITY e parecidos. O NetoRGB avisa se encontrar algum aberto.
>
> **Usa memória RAM RGB?** HWiNFO, AIDA64, FanControl e CPU-Z também atrapalham. O NetoRGB pausa só a RAM e retoma quando você os fecha.

### Opção 1: Instalador (`.exe`)
1. Baixe `NetoRGB-Setup-10.2.0-x64.exe` na aba **[Releases](../../releases/latest)**.
2. Execute o instalador e siga os passos na tela.
3. Abra o **NetoRGB** pelo atalho criado e aguarde alguns segundos — o OpenRGB incluído inicia sozinho e detecta seus dispositivos automaticamente.

### Opção 2: Versão Portátil (`.zip`)
1. Baixe `NetoRGB-10.2.0-Portatil-x64.zip` na página oficial de **[Releases](../../releases/latest)**.
2. Confira o hash **SHA-256** do arquivo baixado (comparando com a tabela acima ou com `SHA256SUMS.txt`).
3. Se o Windows bloquear o arquivo baixado, clique com o botão direito no `.zip` → **Propriedades** → marque **Desbloquear** → **OK**.
4. Extraia tudo para uma pasta comum (ex.: `Documentos` ou `Área de Trabalho`) e abra `NetoRGB9.exe` *(não abra de dentro do ZIP sem extrair antes)*.

---

## ❓ Dúvidas comuns

<details>
<summary><b>O NetoRGB acessa a internet?</b></summary>

O controle dos seus LEDs funciona 100% offline. O NetoRGB só acessa a internet nestes três casos:
1. **Atualizador integrado (vem ligado):** verifica 1 vez por dia se há versão nova. Para desligar: **Configurações › Opções avançadas e diagnóstico › Verificar atualizações 1x por dia**. Consulta apenas `netoappsbr.github.io/NetoRGB`, valida a assinatura RSA-3072 e só baixa do GitHub após sua confirmação.
2. **Controle por voz com Alexa (opcional, desligado por padrão):** se você ativar a Alexa em **Configurações**, o programa conecta ao serviço externo **Sinric Pro** (sujeito aos termos do Sinric Pro). Suas chaves ficam salvas criptografadas apenas no seu PC (Windows DPAPI).
3. **Ativação da memória RAM RGB (opcional):** se você escolher ativar o suporte à RAM RGB, o instalador baixa o driver **PawnIO** diretamente do repositório oficial com verificação SHA-256.

</details>

<details>
<summary><b>Meus periféricos USB apareceram, mas minha memória RAM RGB não (O que é o PawnIO?)</b></summary>

O NetoRGB roda como usuário comum para controlar dispositivos USB e placas-mãe com controlador ARGB via USB. Já o instalador e a ativação opcional do controle de memória RAM RGB (que instala o driver PawnIO e cria a tarefa do Windows) pedem autorização de administrador (UAC).

Para controlar **memória RAM RGB**, o Windows exige acesso ao barramento interno `SMBus/I2C` da placa-mãe. Para isso existe o **PawnIO**, um driver de kernel assinado e de código aberto usado pelo OpenRGB para ler/escrever os LEDs da memória RAM com segurança. **Ele é 100% opcional**:
- **Pelo instalador:** marque a opção **"RAM e placas-mãe antigas (avançado) — instala o driver PawnIO"** durante a instalação. Ela vem desmarcada. O instalador baixa o PawnIO oficial (conferindo o SHA-256) e cria automaticamente uma tarefa do Windows para a RAM.
- **Depois de instalar:** você também pode ativar ou pausar o suporte à memória RAM RGB a qualquer momento direto pelo aplicativo.
- **Ao atualizar:** se você já usava a RAM e não marcar essa opção, ela fica pausada. Para religar, clique em **Ativar memória RGB** na tela principal.
- **Versão portátil (`.zip`):** a versão portátil não instala drivers nem ativa a memória RAM sozinha. Se você usa RAM RGB, prefira o instalador `.exe`.

</details>

<details>
<summary><b>O que muda em memória DDR5?</b></summary>

Com a RAM RGB ativada em DDR5, o OpenRGB continua em segundo plano depois que você fecha o NetoRGB. É de propósito: evita travamentos em uma nova detecção. Se ele for encerrado, a RAM só volta a ser controlada depois de desligar o PC por completo (segure Shift ao clicar em Desligar) e ligar de novo. Os outros aparelhos continuam funcionando.

Ainda não consegui testar em um PC com DDR5. Se você usa DDR5, conte como foi em **[Relatar problema ou sugestão](../../issues/new/choose)**, mesmo que tenha dado tudo certo.

</details>

<details>
<summary><b>Como configurar o controle por voz com a Alexa?</b></summary>

É opcional e grátis. O NetoRGB usa o serviço **Sinric Pro** como ponte entre a Alexa e o seu PC:

1. Crie uma conta grátis em [sinric.pro](https://sinric.pro).
2. No painel do Sinric Pro, em **Devices**, adicione um dispositivo do tipo **Smart Light Bulb** (lâmpada inteligente) com o nome **NetoRGB**. Copie o **DeviceId** dele.
3. Em **Credentials**, copie o **AppKey** e o **AppSecret**.
4. No NetoRGB, abra **Configurações**, ative o interruptor **"Controle por voz (Alexa)"**, clique em **"Configurar…"**, cole as três chaves, clique em **Testar conexão** e depois em **Salvar**.
5. No app da Alexa, ative a skill **Sinric Pro**, entre com a mesma conta e peça para descobrir dispositivos. Pronto: *"Alexa, ligar NetoRGB"*, *"Alexa, mudar NetoRGB para azul"*, *"Alexa, definir NetoRGB para 50 por cento"*.

As chaves ficam criptografadas pelo Windows (DPAPI) só no seu PC e nunca são exibidas de novo. **Nunca compartilhe AppKey, AppSecret ou DeviceId**, nem em Issues aqui do GitHub.

</details>

<details>
<summary><b>Por que não usar só o OpenRGB?</b></summary>

O OpenRGB é ótimo e é ele que conversa com a maior parte do hardware por baixo do NetoRGB. A diferença é o jeito de usar: o NetoRGB já traz o OpenRGB 1.1 e inicia ele sozinho em segundo plano, tem uma tela mais simples em português, 23 efeitos prontos com 2ª cor, perfis, controle por voz via Alexa, atalho na bandeja para apagar ou restaurar os LEDs e aviso quando outro programa de RGB está rodando.

Se você gosta de ajustar tudo em detalhe, o OpenRGB sozinho pode ser melhor para você. Se quer abrir e usar, o NetoRGB foi feito para isso.

</details>

<details>
<summary><b>Os LEDs estão piscando ou não obedecem às cores</b></summary>

Outros programas de controle RGB (como **iCUE**, **Armoury Crate**, **SignalRGB**, **MSI Center**, **RGB Fusion**, **Razer Synapse**, **G HUB**, **NGENUITY**, etc.) podem disputar o controle dos LEDs. O próprio NetoRGB já avisa ao abrir quando encontra algum deles rodando — feche-os antes de usar o NetoRGB.

</details>

<details>
<summary><b>Como enviar sugestões ou relatar um problema?</b></summary>

1. Clique com o botão direito no ícone do **NetoRGB** na bandeja do Windows (perto do relógio).
2. Escolha **Relatório de teste e feedback…**
3. Escreva o que funcionou ou o problema encontrado, salve o relatório e envie em **[Relatar problema ou sugestão](../../issues/new/choose)** aqui no GitHub. O formulário já mostra onde colar o relatório.
4. Para problemas de segurança, consulte [`SECURITY.md`](SECURITY.md).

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

## 📄 Licença, Aviso de Responsabilidade e Créditos

- **Aviso de responsabilidade:** o NetoRGB interage com hardware e é fornecido **"no estado em que se encontra", sem garantia de qualquer tipo, por sua conta e risco**.
- **Não afiliação:** o NetoRGB é um projeto independente e **não é afiliado, patrocinado ou oficial** de HyperX, XPG, Galax, Delux, Amazon/Alexa, Sinric Pro, PawnIO ou OpenRGB.
- **Licença do NetoRGB:** consulte o arquivo [`LICENSE`](LICENSE).
- **OpenRGB 1.1:** este pacote inclui o **OpenRGB 1.1** portátil oficial, sem modificações, na subpasta `openrgb\`, executado como processo separado e acessado pelo NetoRGB apenas via comunicação local (`127.0.0.1:6742`). Licença **GPL-2.0** (consulte `openrgb\LICENSE` e `openrgb\LEIA-ME-OPENRGB.txt` dentro do pacote).
- **Código-fonte do OpenRGB 1.1:** disponível para download direto nos anexos da nossa aba **[Releases](../../releases/latest)** junto com os arquivos do programa, além do [repositório oficial do OpenRGB](https://gitlab.com/CalcProgrammer1/OpenRGB).
