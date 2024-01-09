# Resumo:

O projeto visa implementar uma solução de bloqueio de sites / domínios a nível de DNS nas escolas, além de também servir de cache DNS melhorando levemente o desempenho da rede.

## Por que DNS ?

Bloqueios via DNS são mais estáveis e práticos do que pelo próprio painel do Google pois temos a possibilidade de utilizar REGEX, cache de DNS e sincronização entre escolas, além de que essas regras são aplicadas a qualquer dispositivo conectado na rede.

## Como o DNS funciona ?

De forma simplificada o cliente (Chromebook / Celular / ETC) quer resolver o domínio 'google.com' para poder chegar até ele, como o stack de rede por baixo trabalha com endereços numéricos (IPs), essa conversão é necessária, e quem faz é o DNS, após implementado o projeto, o funcionamento seria o seguinte:

1. A requisição chega no CloudPrint local da unidade e é processada e devolvida ao cliente.
2. Em caso de falha, a requisição é reenviada pelo cliente para o CloudPrint fallback configurado (em outra unidade).
3. Se for um **domínio permitido**, o cliente navega normalmente
4. Se for um **domínio bloqueado**, o cliente recebe o IP 127.0.0.1 que fará com que o site não carregue.

## Por quê o ADGuard ?

> Via "ChatGPT"
>> O ADGuard é um software que bloqueia anúncios, protege contra rastreamento online e proporciona uma navegação mais limpa e segura. Utilizando técnicas avançadas de filtragem, remove anúncios indesejados e bloqueia ameaças potenciais. Além disso, oferece aos usuários controle para configurar seus próprios bloqueios.

## E se o DNS cair ?

Por conta de DNS ser um serviço essencial, é necessário que haja redundância e para isso a ideia é que uma unidade se comunique de certa forma com outra "formando pares" exemplo:

*EMECE <----> ÍTALO*

*MD_SP <----> MDSJC*

*CLÁRITAS <-> CRIEM*

### [Próxima página: Exemplos de configuração](https://github.com/weducation/ADGuard/wiki/Exemplos-de-configura%C3%A7%C3%A3o)