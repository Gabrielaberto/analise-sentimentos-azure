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
| Que ótimo, atrasou de novo! Já estou até acostumada. | Negativo | Positivo | 100% / 0% / 0% |

A IA acertou 3 dos 5 textos. Os erros aconteceram na frase com elogio e crítica juntos e na ironia.

## Insights
- **A nota geral pode esconder problemas.** Um elogio e uma crítica na mesma frase resultaram em "positivo". Só a mineração de opinião mostrou a crítica ao atendimento (negativo, 96%).
- **Fatos podem passar despercebidos.** A IA destacou "equipe atenciosa", mas não "entrega antes do prazo".
- **A IA pode errar com muita certeza.** A ironia "Que ótimo, atrasou de novo!" foi classificada como 100% positiva, e o atraso não foi destacado como opinião. Ou seja, confiança alta não garante acerto. Por isso, a IA ajuda na triagem, mas não deve decidir sozinha.

## Possibilidades
- Priorizar reclamações críticas de fornecedores
- Identificar os assuntos mais elogiados e criticados
- Cruzar o sentimento com dados reais de entrega e enviar divergências para revisão humana

## Prints

### 1. Erro de região (East US bloqueada)
<img width="800" alt="Erro de região" src="https://github.com/user-attachments/assets/eea01fa6-31e6-411f-9581-0228d80166b3" />

### 2. Implantação concluída
<img width="800" alt="Implantação concluída" src="https://github.com/user-attachments/assets/98c57c8e-6037-4958-ad98-2bfb61ae46eb" />

### 3. Recurso ativo no plano gratuito
<img width="800" alt="Recurso ativo" src="https://github.com/user-attachments/assets/0f606341-61b5-4593-a766-fcc7adbb8a4b" />

### 4. Texto positivo
<img width="650" alt="Resultado positivo" src="https://github.com/user-attachments/assets/d90cac6f-82ab-49a1-ab13-0be700871a9d" />

### 5. Texto negativo
<img width="650" alt="Resultado negativo" src="https://github.com/user-attachments/assets/c7ef26ba-485a-4809-9e27-2887b077c454" />

### 6. Elogio e crítica na mesma frase
<img width="650" alt="Elogio e crítica" src="https://github.com/user-attachments/assets/48926a5e-ffa2-4c89-ad04-09cd573e6887" />

### 7. Texto misto
<img width="650" alt="Resultado misto" src="https://github.com/user-attachments/assets/13c08bce-f503-47e8-9629-73b6bbc57ecb" />

### 8. Ironia 
<img width="508" height="400" alt="image" src="https://github.com/user-attachments/assets/aa029fff-92dd-4815-89fd-a4261c5a8f9a" />
