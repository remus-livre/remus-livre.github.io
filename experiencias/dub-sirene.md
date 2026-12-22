---
layout: default
title: Dub Sirene
description: Ideia inicial de um instrumento experimental para investigar eco, repetição, altura, ruído e controle coletivo do som.
---

# Dub Sirene

> Um som que pode subir, descer, ecoar, desaparecer e ser transformado por quem participa.

**Dub Sirene** é uma proposta inicial de construção de um instrumento sonoro experimental inspirado na escuta do dub, nos efeitos de sirene e na manipulação de sons em tempo real. A ideia ainda está em desenvolvimento: nesta primeira página, registramos a pergunta, os possíveis caminhos e os problemas que precisam ser investigados antes de fechar o circuito.

A sirene não será tratada apenas como um efeito pronto. Ela será uma situação de escuta: um som contínuo ou repetido que pode mudar de altura, intensidade, duração, textura e espaço.

## A pergunta de partida

> Como construir um instrumento que permita transformar um som simples em uma paisagem de tensão, repetição, eco e movimento?

A experiência também pode investigar:

- O que faz um som parecer uma sirene?
- Como um som sobe e desce sem virar apenas uma nota?
- Como a repetição cria expectativa?
- O que acontece quando o som passa por eco, filtro ou distorção?
- Quem controla a máquina durante a performance?
- O instrumento deve obedecer a uma pessoa ou responder ao coletivo?

## Uma ideia para começar

A primeira versão pode partir de um oscilador simples, um pequeno alto-falante e controles físicos que permitam variar o som. Ainda não é necessário decidir se o instrumento será construído com Arduino, circuito analógico ou uma combinação dos dois.

O importante é separar as relações que queremos investigar:

```text
fonte sonora → variação de altura → efeito espacial → escuta coletiva
```

Uma versão mais aberta poderia trabalhar com:

```text
oscilador ou voz
        ↓
controle de frequência
        ↓
volume e interrupção
        ↓
eco, repetição ou filtro
        ↓
alto-falante
```

## O que pode ser o Dub Sirene?

Neste momento, o protótipo pode seguir caminhos diferentes:

### Caminho 1 — Sirene contínua

Um som simples sobe e desce lentamente. O grupo investiga velocidade, amplitude, pausa e sensação de urgência.

### Caminho 2 — Sirene em camadas

Duas ou mais fontes sonoras produzem movimentos diferentes. Uma pode subir enquanto outra desce, criando tensão e interferência.

### Caminho 3 — Sirene com eco

O som é repetido com atraso, diminuindo ou mudando a cada repetição. O foco passa a ser espaço, memória e desaparecimento.

### Caminho 4 — Sirene como instrumento coletivo

Cada participante controla uma parte: altura, volume, pausa, repetição ou efeito. O instrumento só acontece quando as ações se relacionam.

Esses caminhos não são decisões finais. Eles são perguntas para a prototipagem.

## Antes do circuito: a sirene corporal

Antes de montar componentes, o grupo pode construir uma sirene com o corpo e a voz.

Uma pessoa inicia um som contínuo. Outra cria uma subida ou descida de altura. Uma terceira estabelece uma repetição. Outra introduz uma pausa. Uma quinta pessoa pode alterar a intensidade ou interromper o conjunto.

A sirene corporal pode passar por diferentes estados:

```text
começa quase silenciosa
        ↓
ganha intensidade
        ↓
se desloca para o agudo
        ↓
se repete
        ↓
recebe uma interrupção
        ↓
volta transformada
```

A atividade permite perguntar:

- Quando um som vira sirene?
- A sirene precisa ser contínua?
- Quem decide quando ela começa e termina?
- Uma sirene pode ser acolhedora, triste, festiva ou ameaçadora?
- O sentido está no som ou na situação em que ele é escutado?

## Relação com o dub

A palavra “dub” aqui não indica uma receita fechada de estilo. Ela aponta para uma forma de pensar a produção sonora a partir de repetição, grave, espaço, corte, retorno e transformação.

O grupo pode investigar o que acontece quando uma mesma fonte é:

- repetida;
- atrasada;
- filtrada;
- interrompida;
- deslocada entre alto-falantes;
- colocada em camadas;
- alterada por quem escuta.

O instrumento pode nascer de uma fonte muito simples. A complexidade pode aparecer no modo como o som é manipulado e compartilhado.

## Primeira hipótese de protótipo

Uma primeira bancada de investigação pode conter:

- uma fonte sonora simples;
- um controle de frequência ou altura;
- um controle de volume;
- uma chave de ligar e desligar;
- um alto-falante;
- uma forma de repetir ou atrasar o som;
- uma estrutura aberta, que permita ver e modificar as conexões.

O Arduino pode entrar depois, para tornar algumas regras mais fáceis de alterar. Ele não precisa ser o ponto de partida.

## Possíveis controles

Ainda sem escolher componentes definitivos, podemos imaginar controles para:

- altura do som;
- velocidade da subida e da descida;
- volume;
- duração;
- pausa;
- quantidade de repetição;
- tempo do eco;
- intensidade do filtro;
- troca entre fontes sonoras;
- resposta à presença ou ao movimento.

Cada controle deve ser entendido como uma relação sonora, e não apenas como uma peça eletrônica.

## Intervenção externa

Como nas outras experiências do REMUS, uma pessoa de fora pode interferir no instrumento. Ela pode mudar a velocidade, interromper a sirene, trocar uma conexão, solicitar uma repetição ou reorganizar quem controla cada parâmetro.

A intervenção deve revelar como o instrumento distribui o poder de ação:

- existe um único comando?
- alguém pode silenciar todo o sistema?
- todos conseguem alterar alguma coisa?
- o instrumento aceita uma ação inesperada?
- o que acontece quando duas pessoas tentam controlar a mesma parte?

## O que ainda precisamos descobrir

Esta página será ampliada durante a construção. Algumas decisões permanecem abertas:

- a fonte sonora será analógica, digital ou híbrida;
- o eco será produzido por circuito, software ou repetição mecânica;
- o controle será manual, corporal, por sensores ou combinado;
- o instrumento terá um alto-falante ou vários;
- a estrutura será uma caixa, uma mesa, uma instalação ou um objeto portátil;
- a sirene será um som individual ou uma máquina coletiva.

Registrar essas dúvidas é parte do protótipo. A ausência de uma solução fechada não é um problema a ser escondido.

## Registro inicial no Diário de Bordo

```text
Que imagem sonora associamos à palavra sirene?
Que sons conseguimos produzir apenas com o corpo?
O que precisa variar para o som parecer uma sirene?
O que acontece quando repetimos o som?
Qual controle deve ficar aberto para a intervenção de outra pessoa?
Que material ou circuito queremos investigar primeiro?
O que ainda não sabemos?
```

## Estado da proposta

**Etapa:** ideia inicial e levantamento de hipóteses.

**Próxima etapa:** escolher uma primeira experiência de bancada, produzir um som simples e registrar quais relações queremos controlar.

A página não apresenta ainda uma montagem definitiva, lista final de componentes ou código. Esses elementos serão construídos e documentados depois dos primeiros testes.
