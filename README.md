# MineArchitect

Escreva em português o que você quer, e o MineArchitect monta a construção para o seu Minecraft: casas, prédios,
lojas, hospitais, escolas, praças, bairros e até cidades de 96 x 96 blocos, com os interiores mobiliados.

### [⬇ Baixar o instalador para Windows](https://github.com/Perinzinho/MineArchitect-Releases/releases/latest)

Na página que abrir, vá em **Assets** e clique em **MineArchitect-Setup-….exe**. Ignore os outros arquivos:
eles são usados pelas atualizações automáticas.

![Prévia de um sobrado moderno no MineArchitect](imagens/previa.png)

**Neste guia:** [1. Instalar](#1-instalar-o-programa) · [2. Primeira construção](#2-fazer-a-primeira-construção) ·
[3. Chave de IA (opcional)](#3-conseguir-a-chave-de-ia-opcional) · [4. Levar para o Minecraft](#4-levar-para-o-minecraft) ·
[Problemas comuns](#problemas-comuns)

## O que você precisa

- Um computador com **Windows 10 ou 11** de 64 bits.
- Para construir dentro do jogo: **Minecraft Java Edition 1.20.1**. A edição Bedrock, do celular e dos consoles, não serve.

Você pode instalar e ver as construções na tela mesmo sem o Minecraft. Não precisa saber programar nem instalar Python.

## 1. Instalar o programa

1. Baixe o instalador pelo link acima e abra o arquivo.
2. O Windows pode mostrar uma tela azul dizendo **"O Windows protegeu o computador"**. Isso acontece porque o programa
   não tem um certificado pago da Microsoft. Se você baixou desta página, clique em **Mais informações** e depois em
   **Executar assim mesmo**.
3. Clique em **Sim** para instalar e em **Sim** de novo para abrir.

Depois, o **MineArchitect** fica no menu Iniciar e na área de trabalho.

## 2. Fazer a primeira construção

1. Clique em **Gerar**, no menu da esquerda.
2. Escreva o que você quer. Exemplos para copiar:
   - `Sobrado moderno 24x30 com garagem, piscina e 3 quartos`
   - `Casa popular de tijolos com dois quartos e jardim`
   - `Prédio de 8 andares com sacadas`
   - `Cidade 96x96 com hospital e escola`
3. Clique em **Gerar construção** e espere alguns segundos.
4. Na tela **Prévia**, use **Girar** para ver os outros lados e arraste **Corte** para olhar dentro de cada andar.

Os números são medidas em blocos: `24x30` quer dizer 24 de largura por 30 de profundidade. Não gostou? Volte em
**Gerar** e mude o texto. Nada vai para o Minecraft sem você mandar.

![Prévia de uma cidade](imagens/cidade.png)

## 3. Conseguir a chave de IA (opcional)

**Você pode pular esta parte.** Pedidos claros, como os exemplos acima, funcionam sem chave. A IA ajuda quando o pedido
é vago, como "um lugar para o bairro comprar pão de manhã".

A chave é um código que libera o uso da IA da NVIDIA. Para criar a sua:

1. Abra **[build.nvidia.com/settings/api-keys](https://build.nvidia.com/settings/api-keys)** no navegador.
2. Entre com a sua conta da NVIDIA. Se não tiver uma, crie ali mesmo com o seu e-mail e confirme pela mensagem que
   chegar. A NVIDIA também pode pedir para confirmar um número de celular.
3. Clique no botão para gerar uma chave (**Generate API Key**). Se pedir um nome, escreva `MineArchitect`.
4. Copie o código que aparecer. Ele começa com **`nvapi-`**. Copie na hora, porque ele pode não ser mostrado de novo.
5. No MineArchitect, abra **Configurações**. Em **Provedor**, deixe **NVIDIA NIM**.
6. Cole o código em **Chave de API** e clique em **Salvar chave**.
7. Clique em **Testar conexão**. Se aparecer "Conectado", está pronto.

![Onde colar a chave nas Configurações](imagens/chave.png)

O site da NVIDIA é em inglês e pode mudar de aparência; procure sempre por *API Key*. A conta é gratuita e tem limites de
uso definidos pela NVIDIA, que você pode conferir no site. Desconfie se algum site pedir cartão para isso.

> **A chave é como uma senha.** Não mande para ninguém e não mostre em vídeos ou prints. O MineArchitect a guarda no cofre de
> senhas do Windows e só a envia à NVIDIA. Se ela vazar, apague-a no site da NVIDIA e crie outra.

## 4. Levar para o Minecraft

### Preparar o jogo (só na primeira vez)

Você precisa do Minecraft Java 1.20.1 com o **Fabric**, um programa gratuito que permite usar mods. O jeito mais simples é
pelo [Modrinth App](https://modrinth.com/app):

1. Instale o Modrinth App e entre com a sua conta do Minecraft.
2. Crie uma instância (um perfil de jogo) com a versão **1.20.1** e o carregador **Fabric**.
3. Dentro dela, instale o mod **[Fabric API](https://modrinth.com/mod/fabric-api)**.
4. **Feche o Minecraft**. No MineArchitect, abra **Configurações**, role até **Minecraft**, encontre esse perfil na lista e
   clique em **Instalar mod**.

Já usa o launcher oficial? Instale o [Fabric](https://fabricmc.net/use/installer/) para a 1.20.1, coloque o Fabric API na
pasta `mods` e siga o passo 4.

### Construir

**Antes da primeira vez, faça uma cópia do seu mundo.** Na lista de mundos do Minecraft, selecione o mundo, clique em
**Editar** e em **Criar backup**.

1. Deixe o MineArchitect aberto e entre em um mundo de um jogador. No canto da janela do programa deve aparecer
   **Minecraft conectado**.
2. No jogo, vá até um lugar livre. A construção começa onde você está e cresce para leste e para sul.
3. Na tela **Prévia** do MineArchitect, clique em **Conferir no mundo**. O jogo marca a área com partículas, sem construir nada.
4. Marque a confirmação e clique em **Construir agora**.

Arrependeu-se? Clique em **Desfazer construção**. Isso vale para as cinco últimas, enquanto o mundo estiver aberto.

## Atualizações

O MineArchitect avisa quando sai uma versão nova. Clique em **Atualizar agora** e ele faz o resto. Suas construções,
configurações e a chave continuam lá.

## Problemas comuns

| O que aparece | O que fazer |
|---|---|
| "O MineArchitect já está aberto" | Procure a outra janela do programa e feche-a |
| "Minecraft desconectado" | Entre em um mundo; no menu inicial do jogo o mod não responde. Confira também se o mod foi instalado |
| O Minecraft não abre depois de instalar o mod | Falta o Fabric API, ou o perfil não é 1.20.1 com Fabric |
| Meu perfil não aparece na lista | Em **Configurações**, informe a **Pasta de mods** dele e salve |
| "Recusou a chave" ou "recusou o acesso" | Copie a chave de novo, sem espaços, ou gere outra |
| "Limite de requisições" | Espere um minuto e tente de novo |
| A IA demora | De 20 a 40 segundos é normal |
| "Sem IA" ou "IA sem chave" no canto | Não é erro: o programa está usando as regras próprias |
| Outro problema | Veja a tela **Diagnóstico** |

## Desinstalar

Abra as Configurações do Windows > **Aplicativos** > **MineArchitect** > **Desinstalar**. Suas construções ficam guardadas em
`C:\Users\SEU_USUARIO\.minearchitect`; apague essa pasta se não quiser mais nada.

---

O MineArchitect não é um produto oficial do Minecraft e não é aprovado pela Mojang, pela Microsoft nem pela NVIDIA.
