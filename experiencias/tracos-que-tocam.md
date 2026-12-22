---
layout: default
title: Traços que Tocam
description: Experiência de construção de canetas sonoras que transformam marcas, condutividade e luz em som.
---

<article class="experiencia-page recurso-page" markdown="1">

# Traços que Tocam

> Uma marca feita pelo corpo pode fechar um circuito, alterar uma leitura de luz e produzir som.

**Traços que Tocam** é uma experiência de construção coletiva de canetas sonoras. O percurso começa no corpo e no gesto de desenhar, passa pela criação de marcas pretas, brancas e cinzas e chega a dois protótipos:

1. uma caneta de circuito simples, que usa o grafite como parte do caminho elétrico;
2. uma caneta programável, que usa sensor óptico, Arduino e código para transformar a leitura da superfície em som.

A proposta não é construir uma caneta perfeita. É perceber que cada protótipo faz uma leitura parcial do desenho. Um circuito pode perceber continuidade elétrica. Um sensor óptico pode perceber diferença de luz. Nenhum deles compreende sozinho o sentido de uma palavra, de um graffiti ou de uma marca.

## A pergunta de partida

> O que acontece quando uma marca feita pelo corpo passa a ser lida por uma máquina e transformada em som?

A experiência também investiga:

- Como um gesto vira traço?
- O que diferencia uma superfície clara de uma superfície escura para um circuito?
- A máquina reconhece o desenho ou apenas uma propriedade física dele?
- Quem escolhe a relação entre preto, branco, silêncio e som?
- O que o Arduino acrescenta ao circuito simples?
- O que se perde quando uma escrita viva vira dado?

## Antes da caneta: Máquina do Traço

Antes de apresentar qualquer circuito, o grupo cria uma máquina corporal de traços.

Uma pessoa começa com um movimento de escrita no ar. Pode ser uma linha reta, uma curva, uma espiral, um ponto, uma rasura ou um zigue-zague. Outra pessoa repete o gesto. Uma terceira transforma a ação. Aos poucos, o grupo cria uma sequência coletiva de movimentos, pausas e sons.

O corpo pode produzir palmas, passos, respirações, estalos, voz, fricção das mãos ou silêncio. O objetivo é investigar o gesto antes de transformá-lo em desenho.

### Perguntas para a roda

- O que diferencia uma linha de um ponto?
- O que muda quando o gesto fica mais rápido ou mais lento?
- Quando um traço começa e termina?
- Uma pessoa consegue repetir o gesto de outra sem copiar exatamente seu corpo?
- O que é uma pausa no desenho?
- Um corpo pode ler um traço sem enxergá-lo?

## Preto, branco e silêncio

A máquina corporal recebe uma regra provisória:

```text
marca escura → uma ação sonora
marca clara → outra ação ou silêncio
```

Antes de transformar essa regra em circuito, o grupo discute que **preto**, **branco** e **silêncio** não são apenas categorias técnicas. O sensor pode medir luz ou resistência, mas as pessoas atribuem sentidos históricos, culturais e sociais às marcas.

Em diálogo com questões levantadas por Lélia Gonzalez sobre linguagem, racismo, cultura e poder, o grupo pode perguntar:

- Quem nomeia uma marca?
- Quem é ouvido e quem é silenciado?
- O silêncio foi escolhido ou imposto?
- Por que uma cor deveria corresponder naturalmente a um som grave, agudo, bonito ou desagradável?
- Quem pode modificar a regra da máquina?

A atividade não deve associar automaticamente preto à ausência, ao erro ou ao silêncio. As relações entre cor e som serão criadas, invertidas e discutidas pelo coletivo.

> O sensor mede uma diferença física. O significado da diferença é uma decisão humana, histórica e política.

## Dois protótipos

Os participantes se dividem em quatro grupos:

```text
Grupo A + Grupo B → Caneta de circuito simples
Grupo C + Grupo D → Caneta com Arduino
```

Os dois protótipos partem do mesmo problema, mas trabalham com leituras diferentes.

### Protótipo 1 — Caneta condutiva

Neste protótipo, o grafite funciona como parte do caminho elétrico. O lápis ou a caneta possui uma ponta condutora ligada ao circuito. A pessoa fecha o percurso colocando o dedo em outra área grafitada ou segurando um contato do circuito. Quando a ponta toca o traço, a resistência do caminho interfere na resposta sonora.

```text
corpo + contato elétrico + grafite + ponta da caneta
                         ↓
                   circuito oscilador
                         ↓
                   buzzer ou alto-falante
```

A caneta pode ficar em silêncio sobre o papel limpo e emitir um tom sobre o grafite. A distância entre os pontos de contato, a densidade do traço e a pressão podem alterar a estabilidade ou a frequência do som.

O objetivo inicial não é fazer uma melodia. É tornar audível a relação entre continuidade, resistência e som.

### Protótipo 2 — Caneta óptica programável

Neste protótipo, um sensor de luz ou de refletância fica próximo à ponta. O sensor envia uma leitura ao Arduino. O código transforma essa leitura em uma resposta sonora.

```text
gesto sobre o papel
        ↓
sensor de luz ou refletância
        ↓
Arduino
        ↓
regra programada
        ↓
buzzer ou alto-falante
```

O papel branco tende a refletir mais luz e uma área escura tende a refletir menos. Mas a leitura também muda com a iluminação do ambiente, a distância do sensor, o tipo de papel, a tinta e a sombra da mão.

A caneta pode trabalhar com diferentes respostas:

```text
área clara → nota ou silêncio
área escura → outra nota
cinza → resposta intermediária
mudança claro/escuro → ataque sonoro
traço rápido → som curto
traço lento → som prolongado
```

A programação deve deixar claro que o Arduino não reconhece o significado do graffiti. Ele recebe valores e aplica regras criadas pelo grupo.

## Os quatro grupos

### Grupo A — Corpo da caneta condutiva

Constrói o suporte da primeira caneta, organiza a ponta de grafite, o fio de contato e a forma de segurar o objeto. O suporte pode ser um lápis encapado, um marcador grosso, um tubo de papelão ou outro material que possa ser aberto e modificado.

### Grupo B — Circuito simples e som

Investiga o caminho condutor, o oscilador, o buzzer ou alto-falante, a alimentação e a relação entre resistência e frequência. O circuito deve ser montado inicialmente fora da caneta, em uma base aberta, para que suas relações possam ser vistas.

### Grupo C — Corpo da caneta Arduino

Constrói a segunda caneta e posiciona o sensor óptico. Deve manter uma distância estável entre sensor e papel, mas permitir ajustes e intervenções.

### Grupo D — Arduino e código

Cria a leitura do sensor, a calibração, as regras de resposta e as variações sonoras. O código deve ser comentado e alterável por outros participantes.

A divisão é funcional, não hierárquica. Os grupos devem trocar de função: quem constrói desenha e testa; quem programa segura a caneta; quem trabalha com o circuito escuta e modifica as regras.

## Materiais

### Para a caneta condutiva

- lápis de grafite ou caneta com ponta condutora;
- papel branco;
- grafite, lápis 6B ou carvão para criar os traços;
- fios com garras ou contatos metálicos;
- circuito oscilador simples ou CI temporizador;
- resistores e capacitores;
- buzzer ou pequeno alto-falante;
- bateria ou suporte de pilhas;
- papelão, fita, barbante e abraçadeiras para o suporte.

### Para a caneta com Arduino

- Arduino Uno, Nano ou placa compatível;
- sensor de refletância, LDR ou fototransistor;
- LED emissor, quando necessário ao sensor escolhido;
- protoboard;
- resistores;
- buzzer ou alto-falante;
- módulo amplificador, se o alto-falante exigir;
- cabos USB e jumpers;
- bateria ou alimentação adequada;
- caneta grossa, tubo ou suporte de papelão;
- papel branco, grafite, tinta ou marcador preto.

Os primeiros testes podem ser feitos em uma bancada. Só depois os componentes precisam ser incorporados ao corpo da caneta.

## Percurso sugerido

### Encontro 1 — O corpo que traça

Criação da Máquina do Traço, com movimentos, sons, pausas e intervenções de uma pessoa externa.

### Encontro 2 — Marcas e regras

Experimentação com linhas, pontos, preenchimentos, branco, preto e cinza. O grupo cria e inverte relações entre marca, som e silêncio.

### Encontro 3 — Divisão dos grupos

Definição dos dois protótipos, dos materiais e dos primeiros desenhos de montagem.

### Encontro 4 — Primeira caneta: condutividade

Montagem aberta do circuito simples. O grupo testa quando o grafite fecha o circuito e como a distância entre os contatos altera o som.

### Encontro 5 — Segunda caneta: leitura óptica

Montagem do sensor, calibração sobre papel claro e escuro e leitura inicial no Arduino.

### Encontro 6 — Som e código

Criação das respostas sonoras. O grupo compara uma regra binária com uma resposta contínua baseada nos valores lidos pelo sensor.

### Encontro 7 — Desenho como partitura

Criação de graffiti, mapas ou partituras visuais para serem lidos pelas duas canetas.

### Encontro 8 — Intervenção externa

Pessoas de fora trocam papéis, alteram desenhos, cobrem sensores, modificam contatos e propõem novas regras, sempre com segurança e consentimento.

## Intervenções possíveis

Na caneta condutiva, uma pessoa pode trocar a folha, mudar o ponto de contato, engrossar o traço, inverter o buzzer, alterar a resistência ou modificar o caminho pelo grafite.

Na caneta com Arduino, pode cobrir o sensor, trocar a iluminação, alterar a calibração, inverter preto e branco, mudar as notas, modificar os intervalos ou criar uma nova condição no código.

A intervenção não serve para “consertar” o trabalho. Ela serve para testar o que o sistema aceita, o que rejeita e quem consegue modificar sua regra.

## O que observar

O grupo deve comparar:

- o que a caneta condutiva percebe;
- o que a caneta óptica percebe;
- o que acontece em papel branco, preto, cinza e colorido;
- como a iluminação modifica a leitura;
- como a pressão e a distância alteram o resultado;
- onde o corpo participa do circuito;
- onde o código decide a resposta;
- que erros revelam os limites da máquina.

Uma pergunta importante é:

> A máquina está lendo o desenho ou apenas uma propriedade física do desenho?

## Registro no Diário de Bordo

Cada grupo pode registrar:

```text
O que a caneta deveria fazer?
O que ela realmente fez?
Qual propriedade do papel foi percebida?
O que mudou com outra luz ou outro papel?
Onde o corpo entrou no circuito?
Qual regra foi criada?
O que não funcionou?
Quem conseguiu interferir?
O que o circuito simples permite?
O que o Arduino acrescenta?
Que pergunta ficou aberta?
```

Também vale guardar três desenhos: o que funcionou como esperado, o que confundiu a caneta e o que produziu um resultado inesperado.

## Cuidados

Use apenas circuitos de baixa tensão e componentes adequados para atividades educativas. Não conecte o corpo a fontes desconhecidas ou à rede elétrica. A versão condutiva deve usar alimentação segura e corrente muito baixa, com supervisão de alguém que compreenda o circuito. Desligue a alimentação antes de alterar fios ou componentes.

Na atividade corporal, ninguém deve tocar no corpo de outra pessoa sem consentimento. Toda intervenção pode ser recusada ou interrompida. Fotografias, desenhos, falas e graffiti de participantes só devem ser publicados com autorização adequada.

## Referências de processo

Os dois vídeos abaixo foram usados como referências para pensar versões distintas do protótipo. Eles não são apresentados como materiais do REMUS nem como documentação de uma oficina realizada pelo projeto:

- [Radiomag Kit — Music Pencil](https://www.youtube.com/shorts/gipwFfqlfg0) — referência para a caneta condutiva, em que o grafite participa do circuito.
- [ID220 HW #2 Music Pencil](https://www.youtube.com/watch?v=nYyYCGQqhXM) — referência para a leitura sonora de desenhos com circuito de prototipagem.

A versão do REMUS deve ser reconstruída, documentada e adaptada com materiais disponíveis em cada contexto.

## Fechamento

A caneta não traduz automaticamente o que o desenho significa. Ela transforma uma propriedade física em uma resposta criada pelo coletivo.

```text
gesto
  ↓
marca
  ↓
leitura elétrica ou óptica
  ↓
regra
  ↓
som
  ↓
escuta e nova intervenção
```

O protótipo final não é apenas uma caneta. É uma forma de investigar como corpo, linguagem, matéria, circuito e código participam da construção de uma interpretação.

</article>
