# Avaliação de conformidade do sistema Sinapse

Este Trabalho de Conclusão de Curso investiga como o Sinapse trata dados pessoais em pesquisas em saúde e quais medidas seriam necessárias para uma eventual adoção em clínicas e outras instituições privadas. O estudo relaciona as evidências encontradas no software a requisitos de privacidade, segurança e governança de dados discutidos na Lei Geral de Proteção de Dados Pessoais (LGPD).

| Informação | Detalhe |
| --- | --- |
| Autora | Jéssica Cavalcante Costa |
| Orientador | Prof. Dr. Talles Marcelo Gonçalves de Andrade Barbosa |
| Curso | Bacharelado em Ciência da Computação |
| Instituição | Escola Politécnica e de Artes, Pontifícia Universidade Católica de Goiás (PUC Goiás) |
| Local e ano | Goiânia, 2026 |

**Monografia completa:** [Leia no Repositório Acadêmico da PUC Goiás](https://repositorio.pucgoias.edu.br/jspui/handle/123456789/11819).

## Contexto e pergunta de pesquisa

O **Sinapse** apoia o acompanhamento remoto de participantes de pesquisas em saúde. No contexto estudado, combina uma interface web para a equipe de pesquisa e o chatbot **Serena**, no Telegram, para a interação com participantes. Entre os recursos observados estão o cadastro de participantes, a programação de mensagens e questionários e a consulta de relatórios de acompanhamento.

A pergunta que orienta o TCC é em que medida os controles e recursos observados atendem aos requisitos pertinentes ao uso assistencial futuro e o que ainda precisa ser corrigido, documentado ou validado antes de uma implantação. Na passagem da pesquisa para a assistência, podem mudar as finalidades do tratamento, os responsáveis pelas operações e as regras de acesso e de conservação dos dados.

## Fluxo estudado

O diagrama resume o fluxo funcional descrito no capítulo 3 da monografia.

~~~mermaid
flowchart TD
    A[Preparação do estudo e da equipe] --> B[Cadastro e vinculação do participante]
    B --> C[Programação de mensagens e questionários]
    C --> D[Interação com o chatbot no Telegram]
    D --> E[Acompanhamento e relatórios pela equipe]
~~~

| Etapa | O que foi observado |
| --- | --- |
| Preparação | Organização do estudo e configuração de perfis para os integrantes da equipe. |
| Inclusão | Cadastro e vinculação dos participantes ao estudo e aos recursos de acompanhamento. |
| Interação | Programação de conteúdos, envio de mensagens e coleta de respostas pelo chatbot. |
| Acompanhamento | Consulta do histórico, dos resultados e dos relatórios disponíveis na interface web. |

## Categorias de dados mapeadas

| Categoria | Exemplo de uso no fluxo |
| --- | --- |
| Identificação e contato | Cadastrar o participante e viabilizar sua comunicação com a equipe. |
| Vínculo institucional | Associar pesquisadores, instituições e estudos. |
| Saúde | Registrar informações de acompanhamento, como sinais vitais e medicamentos. |
| Religião | Identificar campos relacionados à religião no contexto da pesquisa examinada. |
| Interação | Registrar mensagens, respostas a questionários e eventos associados ao uso do chatbot. |

O mapeamento descreve os tipos de informação observados no sistema. Dados de saúde e religião receberam atenção específica em razão de sua sensibilidade e de sua associação ao histórico dos participantes.

## Como a avaliação foi realizada

O trabalho adotou um estudo de caso qualitativo. A revisão bibliográfica e documental fundamentou os critérios de avaliação. A análise do código disponibilizado e a inspeção da interface em ambiente local ajudaram a mapear o tratamento de dados e a identificar os controles existentes. O estudo também executou **oito testes isolados**, com dados fictícios e dependências simuladas, para observar o comportamento de funções selecionadas.

Os achados foram analisados por criticidade e risco. A interpretação considerou se a evidência demonstrava a presença de um recurso, verificava seu funcionamento em um cenário testado, indicava uma fragilidade ou deixava uma questão pendente de comprovação. A avaliação é qualitativa e se restringe à versão e aos cenários examinados em ambiente local. A descrição completa do método está em [Metodologia](documentacao/metodologia.md).

## Resultados da avaliação

| Dimensão | Resultado |
| --- | --- |
| Perfis e permissões | Foram observados perfis de usuário, permissões configuráveis e vínculos institucionais. A eficácia desses controles precisa ser verificada no fluxo completo de uso. |
| Segurança e rastreabilidade | O sistema oferece consulta a registros operacionais do chatbot. A avaliação identificou controles técnicos que precisam de revisão e aspectos da auditoria que dependem de confirmação. |
| Finalidade e necessidade | A finalidade de apoio à pesquisa foi identificada. A justificativa para determinados campos e as condições de tratamento no cenário assistencial precisam ser detalhadas. |
| Direitos dos titulares | Na versão examinada, o estudo não identificou um canal no software para receber e acompanhar solicitações. A existência de um procedimento institucional externo permaneceu sem confirmação. |
| Transparência e conservação | A documentação examinada deixou questões em aberto sobre comunicação aos titulares, retenção e descarte de dados. |

## Prioridades para uma possível implantação assistencial

1. **Revisar os controles técnicos.** Corrigir os comportamentos identificados e validar autenticação, permissões e rastreabilidade com testes integrados.
2. **Formalizar a transparência e o atendimento aos titulares.** Documentar as informações de privacidade e definir um canal com responsáveis, registro das solicitações e acompanhamento das respostas.
3. **Documentar a governança do tratamento.** Definir as responsabilidades das instituições, registrar finalidades e bases legais e estabelecer prazos de retenção e procedimentos de descarte.
4. **Verificar as medidas antes da implantação.** Executar testes integrados com dados fictícios e registrar evidências de funcionamento na versão destinada ao uso assistencial.

A página de [Recomendações](documentacao/recomendacoes.md) relaciona cada frente de adequação a formas de verificar sua implementação.

## Conclusão

O Sinapse oferece recursos que podem apoiar uma futura transição para o uso assistencial. As evidências disponíveis foram insuficientes para demonstrar sua adequação integral a esse cenário. A transição depende da correção dos pontos identificados, da validação do software em testes integrados e da formalização de medidas de proteção de dados pelas instituições envolvidas.

## Como citar

COSTA, Jéssica Cavalcante. **Avaliação de conformidade do sistema Sinapse**. 2026. Trabalho de Conclusão de Curso (Bacharelado em Ciência da Computação) – Escola Politécnica e de Artes, Pontifícia Universidade Católica de Goiás, Goiânia, 2026.
