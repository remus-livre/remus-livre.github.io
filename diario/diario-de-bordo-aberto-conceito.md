# Diário de Bordo Aberto

## Arquitetura conceitual para registros multimodais em pesquisa, aprendizagem e criação

**Versão:** 0.1 — documento de discussão  
**Projeto de referência:** REMUS Livre / LESONORA  
**Status:** proposta conceitual, sem implementação

O Diário de Bordo Aberto é uma proposta de ambiente digital para registrar processos de aprendizagem, pesquisa e criação enquanto eles acontecem. Seu primeiro campo de experimentação será o LESONORA, mas sua estrutura deve servir também a outras metodologias, instituições, grupos e áreas de conhecimento.

O aplicativo deve permitir que uma pessoa registre uma hipótese, uma tentativa, um erro, uma depuração, uma criação ou uma descoberta usando a linguagem mais adequada ao momento: texto, voz, fotografia, áudio, vídeo, desenho ou arquivo anexado.

A proposta não é substituir o diário escrito nem transformar toda experiência em formulário. O objetivo é ampliar as formas de registro e tornar visível o processo que costuma desaparecer quando apenas o resultado final é documentado.

O modelo é aberto e voltado prioritariamente para pesquisas acadêmicas, sem se limitar a uma área, instituição ou metodologia. Ele pode e deve ser utilizado ou articulado com Educação, Música, Artes, Teatro, Tecnologia, Ciências Humanas, Saúde, estudos territoriais, formação docente, ciência cidadã e outras práticas de investigação e criação. A abertura está tanto no uso quanto na estrutura: cada projeto pode definir seus campos, marcadores, formas de participação, níveis de acesso e modos de exportação.

O Diário de Bordo Aberto não pretende criar uma metodologia única. Ele oferece uma base comum para que diferentes metodologias possam registrar processos de maneira situada, multimodal e participativa. O LESONORA é o primeiro campo de experimentação dessa arquitetura, e não seu limite.

## 1. Origem da proposta

A ideia nasceu das experiências do laboratório de ecologias sonoras e das práticas do LESONORA. Durante uma oficina, o estudante pode estar construindo um circuito, testando um motor, programando um Arduino, inventando um instrumento ou organizando uma performance. Nesse momento, a aprendizagem ocorre junto com o erro, a dúvida, a conversa, a tentativa e a mudança de direção.

O registro precisa acompanhar esse movimento. Se for feito apenas depois da atividade, parte importante da experiência já terá desaparecido. Por isso, o aplicativo deve permitir registros rápidos, feitos no celular, sem interromper completamente a ação.

O LESONORA oferece o primeiro contexto porque reúne corpo, escuta, matéria, mecanismos, circuitos, sensores, motores, código e criação sonora coletiva. A arquitetura, porém, não deve ficar limitada à Educação Musical.

## 2. Finalidade geral

O Diário de Bordo Aberto deve apoiar quatro finalidades relacionadas:

- acompanhar processos de aprendizagem;
- documentar pesquisas participativas e qualitativas;
- organizar processos de criação e prototipagem;
- selecionar registros para publicação, memória e compartilhamento.

O aplicativo deve preservar a diferença entre essas finalidades. Um registro produzido para reflexão pessoal não precisa ser automaticamente transformado em dado de pesquisa. Um dado de pesquisa não precisa ser publicado. Uma publicação deve depender de autorização e de uma decisão editorial específica.

## 3. Uso em diferentes metodologias

A plataforma deve trabalhar com uma estrutura comum e permitir configurações diferentes para cada projeto.

### Diário reflexivo

A pessoa registra pensamentos, percepções, sentimentos, decisões e aprendizagens ao longo do tempo.

### Observação participante

A equipe registra situações, falas, interações, ambientes e acontecimentos de uma atividade ou território.

### Pesquisa baseada em arte

O registro inclui imagens, sons, gestos, performances, objetos e criações que também funcionam como formas de pensamento.

### Pesquisa de prototipagem

A plataforma organiza hipóteses, materiais, testes, falhas, alterações, resultados parciais e decisões técnicas.

### Áudio-diário

O participante grava relatos curtos em momentos definidos ou espontâneos. Estudos sobre áudio-diários mostram que esse material pode complementar entrevistas e revelar experiências próximas do momento vivido, embora também exija cuidado com confidencialidade, suporte e constrangimento. [1]

### Pesquisa participativa

Os participantes produzem, interpretam e revisam parte dos próprios registros. A pesquisa deixa de tratar as pessoas somente como fontes de informação.

### Experiência de aprendizagem

A equipe acompanha uma oficina, uma sequência didática, um projeto ou uma trilha, registrando tanto os resultados quanto o caminho percorrido.

## 4. O modelo central: registro, contexto e destinação

O aplicativo deve separar três dimensões que costumam aparecer misturadas.

### Registro

É o material produzido pela pessoa ou pelo grupo: texto, voz, foto, áudio, vídeo, desenho, esquema, arquivo ou combinação desses elementos.

### Contexto

É a informação que situa o registro: projeto, pesquisa, turma, grupo, atividade, protótipo, etapa, data, horário e participantes relacionados.

### Destinação

É a definição de quem pode acessar o registro e para qual finalidade: uso privado, uso pedagógico, pesquisa restrita, compartilhamento institucional ou publicação aberta.

Essa separação permite que uma mesma plataforma seja configurada para pesquisas diferentes sem obrigar todos os projetos a utilizar as mesmas perguntas ou categorias.

## 5. Estrutura de uma entrada

Uma entrada deve começar pelo acontecimento. Os campos administrativos podem ser preenchidos automaticamente ou definidos depois.

Cada entrada pode conter:

- identificador único;
- data e hora;
- autor ou identificação anonimizada;
- texto livre;
- gravação de voz;
- fotografia;
- áudio;
- vídeo;
- desenho ou esquema;
- arquivos anexados;
- projeto e atividade;
- grupo ou participante;
- etapa do processo;
- marcadores metodológicos;
- nível de visibilidade;
- situação do consentimento;
- estado de sincronização.

Um exemplo de registro do LESONORA seria:

```yaml
id: registro-0001
data_hora: 2026-12-22T14:30:00
autor: participante-anonimizado
projeto: laboratorio-de-ecologias-sonoras
grupo: grupo-3
atividade: caneta-sonora
etapa: teste-do-circuito
tipo:
  - audio
  - texto
marcadores:
  - tentativa
  - erro
  - depuracao
visibilidade: pesquisa-restrita
consentimento:
  uso_pedagogico: true
  uso_pesquisa: true
  publicacao: false
conteudo: O buzzer só funciona quando o fio encosta diretamente no grafite.
arquivos:
  - audio-0001.m4a
```

Esse modelo é uma referência. A primeira versão do aplicativo não precisa exibir todos os campos para o participante.

## 6. Marcadores do processo

Os marcadores devem ajudar a compreender a trajetória sem transformar a experiência em uma prova. Uma pesquisa pode escolher seus próprios marcadores, mas o modelo inicial pode incluir:

- hipótese;
- tentativa;
- erro;
- depuração;
- descoberta;
- decisão;
- criação;
- colaboração;
- conflito;
- mudança;
- reflexão;
- resultado parcial;
- resultado final.

No LESONORA, esses marcadores podem revelar relações entre corpo, matéria, mecanismo, circuito, código e som. Em outra pesquisa, os mesmos campos poderiam acompanhar uma entrevista, uma experiência de campo ou uma criação artística.

## 7. Linha do tempo

A linha do tempo deve permitir visualizar o processo em sequência. Um grupo poderia acompanhar o desenvolvimento de um protótipo assim:

```text
hipótese → tentativa → erro → alteração → novo teste → descoberta
```

A linha do tempo também deve permitir filtrar registros por pessoa, grupo, atividade, marcador, período ou tipo de mídia. O pesquisador pode encontrar todos os registros de erro de uma oficina. O estudante pode rever o caminho percorrido até chegar ao resultado final.

## 8. Privacidade e consentimento

A participação no aplicativo não deve produzir exposição automática. Cada registro precisa ter uma classificação de visibilidade compreensível.

### Registro privado

Somente o autor ou o grupo pode visualizar.

### Pesquisa restrita

A equipe autorizada pode consultar o registro para uma finalidade de pesquisa definida.

### Uso pedagógico

O registro pode ser utilizado na avaliação, na reflexão ou na documentação da atividade.

### Publicação aberta

O registro pode ser selecionado para o REMUS Livre, uma apresentação, uma exposição, uma publicação ou outro meio público.

O participante deve poder autorizar separadamente o uso pedagógico, o uso em pesquisa, o uso de imagem, o uso de voz, a publicação e a publicação sem identificação. Também deve poder revisar ou retirar uma autorização de acordo com o protocolo aprovado para cada pesquisa.

Em atividades com crianças e adolescentes, o aplicativo deve respeitar as regras institucionais e éticas aplicáveis. A linguagem do consentimento precisa ser acessível aos participantes. A autorização dos responsáveis não elimina a necessidade de explicar a atividade ao próprio estudante.

## 9. Funcionamento offline

O registro precisa ser salvo no dispositivo mesmo sem internet. A pessoa não deve perder uma gravação, fotografia ou anotação porque a conexão caiu.

O aplicativo deve indicar de forma simples o estado de cada entrada:

- salvo no dispositivo;
- aguardando sincronização;
- sincronizado;
- erro de sincronização;
- enviado para revisão.

Quando a conexão retornar, os registros podem ser enviados ao servidor segundo as permissões definidas pelo projeto. O funcionamento offline é uma exigência para oficinas, escolas, trabalhos de campo e instituições com acesso irregular à internet.

Ferramentas como ODK Collect, KoboCollect e Epicollect5 já demonstram que a coleta móvel offline com texto e mídia é tecnicamente possível. O Diário de Bordo Aberto acrescenta uma camada de registro processual, pedagógica e participativa a essa possibilidade. [2] [3] [4]

## 10. Exportação aberta

O projeto não deve ficar dependente de uma única plataforma. Cada pesquisa precisa poder exportar seus registros e arquivos.

Os formatos prioritários são:

- Markdown para leitura e publicação editorial;
- CSV para tabelas e metadados;
- JSON para preservar a estrutura dos registros;
- ZIP para reunir metadados e arquivos multimídia;
- PDF ou relatório para leitura e apresentação.

Uma exportação poderia produzir a seguinte estrutura:

```text
diario/
  2026-12-22-grupo-3-motor-travou.md
  2026-12-22-grupo-3-motor-travou.jpg
  2026-12-22-grupo-3-motor-travou.m4a
  manifest.json
  consentimentos.csv
```

O REMUS Livre poderia receber apenas registros selecionados, revisados e autorizados. Os dados brutos da pesquisa permaneceriam em um ambiente protegido, conforme o desenho de cada projeto.

## 11. Fluxos principais

### Fluxo do participante

A pessoa entra no projeto, escolhe uma ação rápida, produz o registro e define sua visibilidade. Ela pode completar o contexto depois, quando tiver tempo.

### Fluxo do grupo

O grupo visualiza os registros compartilhados, relaciona entradas a uma atividade e constrói uma memória coletiva do processo.

### Fluxo do pesquisador

O pesquisador configura o projeto, define os campos necessários, acompanha os registros autorizados, organiza marcadores, exporta os dados e documenta as decisões de análise.

### Fluxo editorial

A equipe seleciona registros autorizados, remove informações sensíveis, contextualiza o material e prepara uma publicação para o REMUS ou para outro espaço público.

## 12. Princípios de projeto

O desenvolvimento futuro deve seguir alguns princípios simples.

**O participante é autor.** O estudante ou colaborador produz e interpreta parte dos registros.

**O erro é conhecimento.** Falhas e depurações não são apenas problemas a esconder. Elas documentam como o pensamento e a técnica se transformam.

**A mídia tem o mesmo valor do texto.** Voz, imagem, som, gesto e vídeo podem expressar aspectos que a escrita não alcança naquele momento.

**A participação não exige exposição.** A pessoa pode colaborar sem publicar seu rosto, sua voz, seu nome ou seu registro completo.

**A ferramenta deve funcionar em situações reais.** O desenho precisa considerar pressa, aparelhos diferentes, internet instável, trabalho em grupo e mãos ocupadas durante a atividade.

**A publicação é uma etapa posterior.** Registro pedagógico, dado de pesquisa e conteúdo público são camadas diferentes.

**A exportação é um direito do projeto.** A pesquisa deve conseguir retirar seus dados e continuar existindo fora do aplicativo.

## 13. Primeiro campo de experimentação: LESONORA

O LESONORA será o primeiro contexto de teste porque articula corpo, escuta, matéria, mecanismos, circuitos, sensores, motores, código e criação sonora coletiva.

O aplicativo pode acompanhar, por exemplo:

- a transformação de uma máquina corporal em máquina material;
- a construção de uma caneta sonora;
- a montagem de um theremin de luz;
- a elaboração de uma máquina de ritmos;
- a criação de uma família de sintetizadores;
- a produção de uma performance coletiva;
- o desenvolvimento de experiências com dub, rádio, rap, reggae e música eletrônica.

O registro pode mostrar tanto o produto quanto o caminho. Uma fotografia pode documentar uma montagem. Um áudio pode registrar um timbre. Uma gravação de voz pode explicar uma hipótese. Um marcador de erro pode mostrar como o grupo resolveu um problema.

## 14. Teste-piloto sem aplicativo próprio

Antes de desenvolver uma plataforma, o projeto deve testar a metodologia com ferramentas existentes. O piloto pode comparar um fluxo estruturado, feito com KoboToolbox, ODK ou Epicollect5, com um fluxo mais livre de diário multimídia.

O teste deve observar:

- tempo necessário para criar um registro;
- preferência por texto, voz, foto, áudio ou vídeo;
- quantidade e qualidade dos registros produzidos;
- registros feitos durante a atividade e registros feitos depois;
- clareza das categorias;
- compreensão das permissões;
- dificuldades de sincronização;
- valor dos registros para os próprios estudantes;
- valor dos registros para a pesquisa;
- materiais que os participantes desejam manter privados.

O piloto deve ser pequeno. Seu objetivo inicial é compreender a prática e corrigir o desenho conceitual antes da implementação.

## 15. Desenvolvimento futuro

Depois do piloto, o projeto pode produzir uma primeira versão como aplicativo web progressivo, com armazenamento local e sincronização posterior. A escolha técnica deve ser feita após definir o fluxo de uso e os requisitos de proteção dos dados.

A plataforma deve manter uma arquitetura modular. O núcleo pode ser comum a diferentes projetos, enquanto cada pesquisa configura seus campos, marcadores, textos de consentimento, níveis de acesso e formatos de exportação.

O aplicativo não deve ser apresentado como propriedade exclusiva do LESONORA. O LESONORA será seu primeiro laboratório. A proposta maior é oferecer uma infraestrutura aberta para registrar processos de aprendizagem, pesquisa e criação.

## 16. Formulação curta do projeto

> O Diário de Bordo Aberto é um modelo aberto, multimodal, offline e participativo, voltado para pesquisas acadêmicas e articulável com diferentes áreas, metodologias e contextos de criação. Ele permite que participantes documentem, em texto, voz, imagem, áudio ou vídeo, suas hipóteses, tentativas, erros, depurações e descobertas, com controle sobre o uso pedagógico, científico e público de cada registro.

## Referências

[1]: https://eprints.hud.ac.uk/id/eprint/23042/ "Evaluating the audio-diary method in qualitative research"

[2]: https://docs.getodk.org/form-question-types/ "ODK form question types"

[3]: https://support.kobotoolbox.org/media.html "Adding media to an XLSForm in KoboToolbox"

[4]: https://five.epicollect.net/more-collect "Epicollect5 offline data collection"

[5]: https://pmc.ncbi.nlm.nih.gov/articles/PMC7617831/ "Qualitative digital diary methods: participant-led values for ethical and insightful mental health research"

[6]: https://journals.sagepub.com/doi/abs/10.1177/1468794115593335 "Using a smartphone app in qualitative research: the good, the bad and the ugly"

[7]: https://qualnotes.com/ "QualNotes"
