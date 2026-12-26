# Análise de Sentimentos de Fornecedores com Azure AI

## Objetivo
Testar como a IA do Azure classifica comentários sobre fornecedores. Todos os textos são fictícios.

## Ferramentas
- Azure Language (plano gratuito F0)
- Language Studio

## Processo
1. Criei um recurso de Linguagem no Azure
2. A região East US foi bloqueada pela política da assinatura de estudante. Consultei as regiões permitidas e usei Canada Central
3. Analisei 5 textos no Language Studio, com mineração de opinião
4. Comparei cada resultado com o que eu esperava

## Resultados
| Texto | Esperado | IA | Positivo / Neutro / Negativo |
|---|---|---|---|
| A entrega chegou antes do prazo e a equipe foi muito atenciosa. Recomendo o fornecedor. | Positivo | Positivo | 98% / 2% / 0% |
| O material veio com defeito e ninguém respondeu meus e-mails. Péssima experiência. | Negativo | Negativo | 0% / 0% / 100% |
| O produto é excelente, mas o atendimento deixou muito a desejar. | Misto | Positivo | 82% / 0% / 17% |
| O preço é competitivo e a qualidade é boa. Porém, a documentação chegou incompleta e o suporte demorou uma semana para responder. | Misto | Misto | 50% / 0% / 50% |
| Que ótimo, atrasou de novo! Já estou até acostumada. | Negativo | __ | __ / __ / __ |

## Prints
<img width="701" height="494" alt="06-resultado-elogio-e-critica" src="https://github.com/user-attachments/assets/48926a5e-ffa2-4c89-ad04-09cd573e6887" />
<img width="652" height="475" alt="05-resultado-negativo" src="https://github.com/user-attachments/assets/c7ef26ba-485a-4809-9e27-2887b077c454" />
<img width="757" height="496" alt="04-resultado-positivo" src="https://github.com/user-attachments/assets/d90cac6f-82ab-49a1-ab13-0be700871a9d" />
<img width="1359" height="584" alt="03-recurso-ativo" src="https://github.com/user-attachments/assets/0f606341-61b5-4593-a766-fcc7adbb8a4b" />
<img width="1054" height="423" alt="02-implantacao-concluida" src="https://github.com/user-attachments/assets/98c57c8e-6037-4958-ad98-2bfb61ae46eb" />
<img width="1360" height="564" alt="01-erro-de-regiao" src="https://github.com/user-attachments/assets/eea01fa6-31e6-411f-9581-0228d80166b3" />
<img width="694" height="492" alt="07-resultado-misto" src="https://github.com/user-attachments/assets/13c08bce-f503-47e8-9629-73b6bbc57ecb" />


## Insights
- **A nota geral pode esconder problemas.** Um elogio e uma crítica na mesma frase resultaram em "positivo". Só a mineração de opinião mostrou a crítica ao atendimento (negativo, 96%).
- **Fatos podem passar despercebidos.** A IA destacou "equipe atenciosa", mas não "entrega antes do prazo".
- **A ironia não foi reconhecida.** Por isso, a IA ajuda na triagem, mas não deve decidir sozinha.

## Possibilidades
- Priorizar reclamações críticas de fornecedores
- Identificar os assuntos mais elogiados e criticados
- Cruzar o sentimento com dados reais de entrega e enviar divergências para revisão humana
