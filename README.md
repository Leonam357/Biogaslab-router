<div align="center">

# Biogaslab Router

**Um ESP32-S3 que coloca os equipamentos da sua rede local no Tailscale, sem manter um computador ligado.**

[![Licença: MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-blue.svg)](LICENSE)
[![Firmware](https://github.com/Leonam357/Biogaslab-router/actions/workflows/firmware.yml/badge.svg)](https://github.com/Leonam357/Biogaslab-router/actions/workflows/firmware.yml)

<img src="docs/images/status_v3.png" alt="Painel de status na interface web" width="88%">

</div>

A placa entra no seu Wi-Fi e na sua conta do Tailscale e serve de ponte. De qualquer lugar, você abre no navegador a página de um equipamento que está na rede do laboratório. Não é preciso instalar nada no equipamento, abrir portas no roteador nem ter IP público.

Este projeto é um fork do [esp32-tailscale-subnet-router](https://github.com/Csontikka/esp32-tailscale-subnet-router), de Csontikka.

> **Estado:** em validação. As mudanças deste fork ainda não foram testadas em uso contínuo. Não use como único acesso a um equipamento crítico.

## Para que serve

| Serve para                                   | Não serve para                              |
| -------------------------------------------- | -------------------------------------------- |
| Equipamentos de laboratório com página web | Câmeras e vídeo                            |
| Sensores, medidores e relés                 | Transferir arquivos grandes                  |
| Controladores de luz e automação           | Internet do dia a dia de celular ou notebook |

A velocidade pelo túnel fica entre **0,3 e 1,4 Mbit/s**, segundo as medições do projeto original.

## O que muda em relação ao original

- **Sem telemetria.** O envio diário de dados ao autor original foi desativado.
- **Atualizações deste repositório.** A placa procura versões novas aqui, uma vez por dia.
- **Volta automática.** Se a conexão que funcionava antes da atualização não voltar em 10 minutos, a placa retorna sozinha à versão anterior.
- **Proteção da senha.** Depois de 5 senhas erradas, o mesmo endereço precisa esperar para tentar de novo, de 30 segundos a 15 minutos.

## Hardware

- **Placa:** ESP32-S3 com 8 MB de PSRAM octal. A referência é a **ESP32-S3-DevKitC-1 N16R8**.
- **Alimentação:** um carregador USB comum.
- **Rede:** Wi-Fi de 2,4 GHz.

Evite os clones "YD-ESP32-S3": há relatos de que a rede Wi-Fi criada por eles não aparece, e a configuração inicial depende dela.

## Instalação

> ⚠️ Gravar este firmware **apaga o que estiver na placa**. Use uma placa dedicada, e não a do próprio equipamento.

### Opção 1: arquivo pronto

Baixe `factory-full.bin` da [versão mais recente](https://github.com/Leonam357/Biogaslab-router/releases/latest) e grave com o [esptool](https://docs.espressif.com/projects/esptool/):

```bash
pip install esptool
esptool --chip esp32s3 write_flash 0x0 factory-full.bin
```

### Opção 2: compilar

É preciso ter o [PlatformIO](https://platformio.org/). No Windows, use uma pasta **sem espaços no caminho**, como `C:\esp`, ou a compilação falha.

```bash
git clone --recurse-submodules https://github.com/Leonam357/Biogaslab-router.git
cd Biogaslab-router
pio run -e esp32-s3 -t upload
```

## Configuração

### 1. Primeiro acesso

1. Conecte-se à rede Wi-Fi **`Biogaslab-Router`**, senha **`mypassword`**.
2. Abra **http://192.168.4.1** e crie a senha de administrador.
3. Na aba **Network**, troque o nome e a senha dessa rede Wi-Fi. A senha inicial é pública.
4. Na mesma aba, informe o Wi-Fi do local.

### 2. Tailscale

1. No painel do Tailscale, em [Settings → Keys](https://login.tailscale.com/admin/settings/keys), gere uma chave com **Ephemeral desligado**.
2. Na aba **Tailscale** da placa, cole a chave e escolha um nome.
3. Escolha como os equipamentos serão alcançados:
   - **Ligados ao Wi-Fi da placa:** nada a fazer, essa rede já é anunciada.
   - **Na rede do local:** anuncie essa rede (por exemplo, `192.168.1.0/24`) e ligue **Source-NAT advertised routes**. Sem isso, os equipamentos não conseguem responder.
4. No painel do Tailscale, em [Machines](https://login.tailscale.com/admin/machines), abra a placa e **aprove a rota**.
5. No menu `⋯` da placa, use **Disable key expiry**. Sem isso, ela sai da rede depois de cerca de 180 dias.
6. Reinicie a placa.

Para testar, desligue o Wi-Fi do celular, ligue o Tailscale nele e abra o IP do equipamento.

### 3. Ajustes recomendados

- **Resposta mais rápida:** na aba **System**, desligue **WiFi power save**. Nas medições do projeto original, o ping médio na rede local caiu de cerca de 50 ms para 8 ms, com um pouco mais de consumo.
- **Cópia de segurança:** na aba **System**, baixe um backup criptografado da configuração.

A [referência de configuração](docs/CONFIGURATION.md) (em inglês) descreve todos os campos.

## Atualização

Quando há uma versão nova, a aba **Status** avisa. A instalação automática vem desligada e pode ser ativada na aba **System**. Também é possível enviar o `firmware.bin` manualmente por essa aba.

Depois de atualizar, **deixe a placa ligada por alguns minutos**. Se ela perder energia antes de confirmar a conexão, volta para a versão anterior.

## Problemas comuns

| Sintoma                                                   | O que verificar                                                     |
| --------------------------------------------------------- | ------------------------------------------------------------------- |
| A placa aparece no Tailscale, mas o equipamento não abre | A rota foi aprovada no painel? O **Source-NAT** está ligado? |
| Funcionou por meses e parou                               | A validade da chave foi desativada (**Disable key expiry**)?  |
| A rede `Biogaslab-Router` não aparece                  | A placa é um clone "YD-ESP32-S3"?                                  |
| Não entra no Wi-Fi do local                              | A rede é de 2,4 GHz?                                               |
| "Too many wrong passwords"                                | Espere o tempo indicado ou entre por outro dispositivo.             |

## Segurança

- O painel usa HTTP, sem criptografia própria. A distância, acesse **somente pelo Tailscale** e nunca abra a porta da placa para a internet.
- Use as regras de acesso do Tailscale para limitar quem chega à rede do laboratório.
- Falhas de segurança: veja [SECURITY.md](SECURITY.md).

## Desenvolvimento

| Pasta                   | Conteúdo                                           |
| ----------------------- | --------------------------------------------------- |
| `main/`               | Firmware, servidor web e a página (`index.html`) |
| `components/`         | Firewall, DNS, DHCP, logs, SNMP                     |
| `external/microlink/` | Cliente Tailscale (submódulo)                      |
| `docs/`               | Referência de configuração e testes              |

**Para publicar uma versão:**

1. Altere `PROJECT_VER` em `CMakeLists.txt` e registre a mudança no [CHANGELOG](CHANGELOG.md).
2. Teste na placa o `firmware.bin` gerado pelo GitHub Actions.
3. Crie uma tag com o mesmo número:

```bash
git tag v0.1.45
git push origin v0.1.45
```

O GitHub compila e publica a versão, que passa a ser oferecida às placas. Uma tag como `v0.1.45-beta1` só chega às placas com o canal beta ligado.

## Créditos e licença

- **[esp32-tailscale-subnet-router](https://github.com/Csontikka/esp32-tailscale-subnet-router)**, de Csontikka: o projeto original. Se este firmware for útil, considere [apoiar o autor](https://buymeacoffee.com/csontikka).
- **[microlink](https://github.com/Csontikka/microlink)**: cliente Tailscale para ESP32, baseado no [projeto de CamM2325](https://github.com/CamM2325/microlink).

Distribuído sob a [licença MIT](LICENSE). Os demais componentes estão em [NOTICE.md](NOTICE.md).

Tailscale é marca de seus respectivos donos. Este projeto é independente e não tem vínculo com a Tailscale Inc.
