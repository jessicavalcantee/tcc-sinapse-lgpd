# Avaliação de conformidade do sistema Sinapse

Trabalho de Conclusão de Curso sobre a conformidade do software Sinapse com a Lei Geral de Proteção de Dados Pessoais (LGPD), considerando seu uso em pesquisa em saúde e uma possível transição para o uso assistencial.

| Identificação | |
| --- | --- |
| Autora | Jéssica Cavalcante Costa |
| Orientador | Prof. Dr. Talles Marcelo Gonçalves de Andrade Barbosa |
| Curso | Bacharelado em Ciência da Computação |
| Instituição | Pontifícia Universidade Católica de Goiás (PUC Goiás) |
| Local e ano | Goiânia, 2026 |

## Sobre o Sinapse

O Sinapse apoia pesquisas em saúde que envolvem o acompanhamento remoto de participantes. No contexto estudado, o software combina uma interface web e o chatbot Serena, no Telegram. A interface permite à equipe cadastrar participantes, programar conteúdos e questionários e consultar dados do acompanhamento.

## Objetivo e metodologia

O estudo avaliou como o Sinapse trata dados pessoais e quais medidas seriam necessárias antes de uma eventual implantação assistencial. A avaliação reuniu revisão bibliográfica e documental, análise do código-fonte disponibilizado, inspeção da interface em ambiente local e oito testes isolados com dados fictícios e dependências simuladas. O escopo da avaliação se limita à versão, às interfaces e aos cenários examinados em ambiente local.

## Principais resultados

- O mapeamento identificou dados de identificação, contato, vínculo institucional, saúde, religião e registros de interação.
- O Sinapse conta com perfis de usuário, permissões configuráveis e consulta de eventos operacionais do chatbot.
- A avaliação identificou pontos a corrigir nos controles técnicos e pendências de comprovação sobre transparência, retenção, descarte e eficácia dos controles de acesso.
- Na versão examinada, a avaliação não identificou um canal no software para solicitações dos titulares.

As evidências reunidas foram insuficientes para demonstrar a adequação integral do Sinapse ao cenário assistencial. O estudo recomenda corrigir as fragilidades, formalizar procedimentos de governança e realizar testes integrados na versão destinada à implantação.

## Materiais do repositório

| Arquivo | Conteúdo |
| --- | --- |
| [Metodologia](documentacao/metodologia.md) | Fontes de evidência, etapas e limites da avaliação |
| [Recomendações](documentacao/recomendacoes.md) | Síntese das medidas propostas e exemplos de como verificar sua implementação |

## Como citar

COSTA, Jéssica Cavalcante. **Avaliação de conformidade do sistema Sinapse**. 2026. Trabalho de Conclusão de Curso (Bacharelado em Ciência da Computação) – Escola Politécnica e de Artes, Pontifícia Universidade Católica de Goiás, Goiânia, 2026.
