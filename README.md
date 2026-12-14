# XôAds 🚫

**Bloqueador de anúncios para a casa toda, rodando em um ESP32.**

O XôAds funciona como um servidor DNS na sua rede: quando um aparelho pede o endereço de um domínio de anúncio ou rastreamento, ele barra. A ideia é a mesma do [Pi-hole](https://pi-hole.net/), sem precisar de um Raspberry Pi.

> Projeto baseado no [DáUmBlock](https://github.com/celobytes/DaUmBlock), de celobytes.

## Recursos

- Bloqueio por DNS com listas no formato hosts, AdGuard ou lista de domínios
- AdGuard DNS Filter e URLHaus ativados por padrão
- DNS criptografado (DNS-over-HTTPS) nas consultas externas
- Controle dos pais: YouTube restrito, SafeSearch, categorias e horários
- Painel web com identificação dos aparelhos da rede

## Placas compatíveis

ESP32, ESP32-C3, ESP32-S2, ESP32-S3 ou ESP32-C6, com pelo menos 4 MB de flash.
Não funciona em ESP8266 nem em ESP32-H2.

## Como instalar pelo navegador (sem Arduino IDE)

1. Em um computador, abra `https://SEU-USUARIO.github.io/XoAds/` no **Google Chrome** ou **Microsoft Edge**.
2. Conecte o ESP32 com um cabo USB **de dados**.
3. Clique no botão de instalar, escolha a porta serial e aguarde terminar.
4. Siga a [primeira configuração](#primeira-configuração).

### Publicando o instalador (para quem mantém o projeto)

1. No Windows, com o Arduino IDE 2.x e o pacote esp32 instalados, execute `build-web-installer.bat` para gerar os binários em `docs/firmware/`.
2. Envie as alterações para o GitHub.
3. No repositório, vá em **Settings → Pages**, escolha **Deploy from a branch**, branch `main`, pasta `/docs`.

## Acessando o painel

Com o aparelho já no seu Wi-Fi, abra no navegador o IP fixo que você definiu, por exemplo `http://192.168.1.53`, e entre com seu usuário e senha.

## Como instalar (Arduino IDE)

1. Instale o pacote de placas **esp32 by Espressif Systems**. Não há outras bibliotecas externas.
2. Abra `XoAds.ino` (a pasta do sketch precisa se chamar `XoAds`).
3. Em **Tools**, escolha:
   - **Board:** a sua placa
   - **USB CDC On Boot:** `Enabled` (C3, S2, S3 e C6)
   - **Flash Mode:** `DIO`
   - **Flash Size:** `4MB` ou maior
   - **Partition Scheme:** `No OTA (2MB APP/2MB SPIFFS)`
4. Clique em **Upload**.

## Primeira configuração

1. No celular, conecte na rede Wi-Fi `XoAds-Setup`.
2. Acesse `http://192.168.4.1`.
3. Crie o usuário e a senha de administrador.
4. Escolha o seu Wi-Fi (2,4 GHz) e ative o **IP fixo** (exemplo: `192.168.1.53`).
5. No roteador, coloque esse IP como **DNS primário** e não deixe um DNS secundário externo, para os aparelhos não escaparem do bloqueio.

## Problemas comuns

- **A porta serial não aparece:** use um cabo USB de dados e feche o Monitor Serial.
- **Anúncios continuam aparecendo:** desative o "DNS privado" do Android e o "DNS seguro" do navegador.
- **Esqueceu a senha:** segure o botão BOOT por 5 segundos com a placa ligada.

## Limitações

Bloqueio por DNS não remove anúncios servidos pelo mesmo domínio do conteúdo, como a maioria dos anúncios do YouTube.

## Créditos

- [DáUmBlock](https://github.com/celobytes/DaUmBlock): código original
- [Pi-hole](https://pi-hole.net/): inspiração
- AdGuard, URLHaus e HaGeZi: listas de bloqueio
