# AdGuard

## Instalação

1. Abra o terminal no seu CloudPrint ou uma sessão SSH.

2. Eleve para root:

```bash
sudo su
```

3. Rode o comando abaixo para fazer a instalação automáticamente:

```bash
sudo wget -q https://raw.githubusercontent.com/weducation/ADGuard/main/Instalar.sh -O /dev/shm/inst.sh && sudo bash /dev/shm/inst.sh
```

4. Atente-se ao comando pois ele irá pedir o token da sua unidade ( pergunte ao seu supervisor ).

![Token da unidade](https://github.com/weducation/ADGuard/assets/153825945/06951b3a-caee-4e4a-8851-41ade8a273ab)

5. Ao final da execução, as 3 últimas linhas deverão ser parecidas com essas:

```
[+] Running 3/3
 ✔ Network adguard_default  Created
 ✔ Container adguard        Started
 ✔ Container watchtower     Started
```

6. Instalação realizada com sucesso.

## Acessando a Dashboard

1. Acesse o IP do seu CloudPrint direto no navegador usando a porta 5353 ( http://ip_do_seu_cloudprint:5353 )
2. Entre com o usuário e senha
3. Acesso realizado

## Compilando o container ( Super Admins )

Caso seja necessário atualizar o adGuard ou alterar algo que é padrão entre os containers como por exemplo a porta de acesso a dashboard ou o login e senha, basta seguir os passos abaixo:

1. Vá no drive compartilhado da Weducation[TI]
2. Entre na pasta Docker/ADGuardHome
3. Baixe aquele conteúdo
4. Faça login no docker usando um token R/W ( Necessário apenas a primeira vez que for compilar ou caso troque de máquina ):

```bash
sudo docker login -u weducation
```

5. Altere o que precisar
6. Rode o script 'compilar.sh' como root:

```bash
sudo bash ./compilar.sh
```

# pfSense

## Configuração local

Acesse a DashBoard do seu pfSense.

Vá até a guia _Services_ e clique em _DHCP Server_

![Services -> DHCP Server](https://github.com/weducation/ADGuard/assets/153825945/071b2a63-d507-4ef6-82d7-cad6e412abf0)

Lá escolha a interface que "distribuí a internet" para os alunos (Seja ela a LAN ou alguma VLAN configurada)

Localize o separador _Server Options_ e na parte _DNS Servers_ preencha:

em _DNS Server 1_ o IP do CloudPrint da sua unidade.

em _DNS Server 2_ o **IP Externo** da unidade de fallback (o link mais estável).

em _DNS Server 3_ opicionalmente o **Outro IP Externo** da unidade de fallback.

![Server Options -> DNS Servers](https://github.com/weducation/ADGuard/assets/153825945/2ce30cbc-a31b-4712-8ee8-26f2862df4e9)

Obs: Caso sua unidade possua VLANs, é necessário criar mais uma regra que permita o tráfego de DNS da VLAN em questão até o CloudPrint localizado na outra VLAN ( Normalmente na LAN ).

Essa regra deverá ser criada na interface da VLAN, como source coloque "Network <NOME_DA_VLAN>, e como destino coloque "Single host", e insira o IP do cloudprint, em "port" coloque "DNS".

Caso a outra unidade que você fará par ainda não tenha feito a instalação e configuração, como DNS secundário coloque: 94.140.14.15

## Configuração de Fallback

Na hora de configurar o pfSense para ser fallback de alguma unidade, idealmente deverá ser criada **4 regras**.

O exemplo abaixo foi extraído do Emece.

Acesse a guia _Firewall_ e clique em _ALIASES_

![FWAliases](https://github.com/weducation/ADGuard/assets/153825945/36094c09-8878-4f56-a128-7cf62f61f33b)

Clique no botão _Add_ na inferior direita da página

![Alias_Add](https://github.com/weducation/ADGuard/assets/153825945/9bed843a-1d63-413b-9810-7b9838698ee5)

Preencha conforme exemplo abaixo

![ExemploAlias](https://github.com/weducation/ADGuard/assets/153825945/c46b6f39-d5af-40c8-b20a-0ee3c83b7348)

**Obs:**

1. O campo verde é o **primeiro IP** da outra unidade.
2. O campo azul é o **segundo IP** da outra unidade.

Após salvar, acesse a guia _Firewall_ e clique em _NAT_

![Firewall -> NAT](https://github.com/weducation/ADGuard/assets/153825945/a76dd319-a4df-45ab-85fa-e338539bf860)

Agora crie _duas_ regras de entrada que permitam o tráfego da unidade par na porta 53 sendo os protocolos _TCP/UDP_ e seja encaminhado para o seu _CloudPrint_

Para adicionar o _ALIAS_ recém criado da unidade par, clique em _Display Advanced_ e em _Source_ deixe conforme exemplo abaixo, alterando o nome do _ALIAS_ que está em _Address/mask_

![RulesAlias](https://github.com/weducation/ADGuard/assets/153825945/83e2d9ae-03c0-479c-bd82-502466ad9372)

O resultado do _Port Forwarding_ deve parecer com o **exemplo** abaixo

![ExemploRules](https://github.com/weducation/ADGuard/assets/153825945/ac9db2bd-ba44-414c-9849-f51e74573e9b)

**Obs:**

1. Ao todo você irá configurar duas regras sendo uma para cada WAN

### [Próxima página: Como realizar desbloqueios](https://github.com/weducation/ADGuard/wiki/Como-realizar-desbloqueios)
