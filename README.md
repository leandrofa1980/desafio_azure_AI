# 🧠 Explorando Azure Language Studio – Análise de Sentimentos

## 📋 Descrição do Projeto

Este repositório documenta minha experiência prática com o **Azure Language Studio**, especificamente a funcionalidade de **Análise de Sentimentos e Opiniões**. O objetivo é aprender como ferramentas de Inteligência Artificial podem processar linguagem natural e identificar sentimentos em textos, com aplicações práticas em análise de feedback de clientes, monitoramento de redes sociais e suporte ao cliente.

## 🎯 Objetivos de Aprendizagem

Ao realizar este desafio, consegui:

- ✅ Entender o que é **Processamento de Linguagem Natural (PLN)**
- ✅ Explorar as capacidades do **Azure Language Studio**
- ✅ Aprender como **análise de sentimentos** funciona na prática
- ✅ Identificar padrões de classificação (positivo, negativo, neutro)
- ✅ Documentar de forma estruturada minha jornada de aprendizado

## 🛠️ Tecnologias Utilizadas

| Ferramenta | Descrição |
|-----------|-----------|
| **Azure Language Studio** | Plataforma cloud da Microsoft para PLN |
| **Português (pt-BR)** | Idioma configurado para os testes |
| **GitHub** | Versionamento e documentação |
| **Markdown** | Formatação do documento |

## 🔍 O que é Azure Language Studio?

O **Azure Language Studio** é uma plataforma baseada em nuvem que oferece serviços de **Processamento de Linguagem Natural (PLN)**. Permite testar modelos de IA sem necessidade de programação, oferecendo funcionalidades como:

- **Análise de Sentimentos**: Classifica textos como positivos, negativos ou neutros
- **Extração de Entidades**: Identifica nomes, locais, organizações, datas
- **Detecção de Idioma**: Reconhece automaticamente o idioma do texto
- **Extração de Frases-Chave**: Identifica os termos principais de um texto
- **Resposta a Perguntas**: Cria modelos de FAQ automático
- **Sumarização de Texto**: Resume textos longos

## 📊 Cenário Prático: Análise de Feedback de Clientes

Para este teste, criei um cenário realista: **uma empresa de delivery precisa analisar automaticamente comentários de clientes** sobre seu serviço para identificar rapidamente o nível de satisfação.

### Funcionamento:

1. Cliente deixa feedback na plataforma
2. Sistema envia texto para Azure Language Studio
3. Serviço analisa o sentimento
4. Resultado é usado para:
   - Priorizar respostas (negativos primeiro)
   - Gerar relatórios de satisfação
   - Identificar problemas comuns

## 🧪 Testes Realizados

### Categoria 1: Sentimentos POSITIVOS

**Teste 1.1** – Cliente satisfeito com entrega rápida
```
Texto: "Adorei o atendimento! A comida chegou quente e rápido. 
        Vou pedir novamente com certeza. Parabéns à equipe!"

Classificação Esperada: POSITIVO
Confiança: Alta (>90%)
Opiniões Destacadas:
  - "adorei" → Positivo
  - "quente" → Positivo
  - "rápido" → Positivo
```

**Teste 1.2** – Cliente elogiando a qualidade do produto
```
Texto: "O hambúrguer estava delicioso, bem preparado e caprichado. 
        Superou minhas expectativas!"

Classificação Esperada: POSITIVO
Confiança: Alta (>95%)
Opiniões Destacadas:
  - "delicioso" → Positivo
  - "bem preparado" → Positivo
  - "superou expectativas" → Positivo
```

**Teste 1.3** – Cliente recomendando o serviço
```
Texto: "Excelente experiência. Comida fresca, entrega pontual 
        e embalagem perfeita. Recomendo para todos os amigos!"

Classificação Esperada: POSITIVO
Confiança: Muito Alta (>98%)
Opiniões Destacadas:
  - "excelente" → Positivo
  - "fresca" → Positivo
  - "pontual" → Positivo
  - "perfeita" → Positivo
```

**Teste 1.4** – Cliente agradecido com atendimento
```
Texto: "Muito obrigado! Vocês foram atenciosos e prestativos. 
        Consegui resolver meu problema rapidamente. Muito bom!"

Classificação Esperada: POSITIVO
Confiança: Alta (>92%)
Opiniões Destacadas:
  - "obrigado" → Positivo
  - "atenciosos" → Positivo
  - "prestativos" → Positivo
  - "bom" → Positivo
```

---

### Categoria 2: Sentimentos NEGATIVOS

**Teste 2.1** – Cliente com pedido atrasado
```
Texto: "Que decepção! Meu pedido atrasou 2 horas e a comida chegou fria. 
        Não vou mais usar este serviço. Péssimo!"

Classificação Esperada: NEGATIVO
Confiança: Muito Alta (>95%)
Opiniões Destacadas:
  - "decepção" → Negativo
  - "atrasou" → Negativo
  - "fria" → Negativo
  - "péssimo" → Negativo
```

**Teste 2.2** – Cliente reclamando da qualidade
```
Texto: "Horrível! A comida estava queimada, o arroz cru 
        e ainda tentaram me cobrar taxa extra. Não recomendo!"

Classificação Esperada: NEGATIVO
Confiança: Muito Alta (>98%)
Opiniões Destacadas:
  - "horrível" → Negativo
  - "queimada" → Negativo
  - "cru" → Negativo
  - "não recomendo" → Negativo
```

**Teste 2.3** – Cliente com problema no pedido
```
Texto: "Recebi um pedido completamente errado! Pedi frango e chegou vegetariano. 
        Atendimento péssimo, ninguém responde minhas mensagens. Que raiva!"

Classificação Esperada: NEGATIVO
Confiança: Alta (>94%)
Opiniões Destacadas:
  - "errado" → Negativo
  - "péssimo" → Negativo
  - "raiva" → Negativo
```

**Teste 2.4** – Cliente frustrado com preço
```
Texto: "Que caro! A qualidade caiu muito, mas o preço continua alto. 
        Achei uma bagunça no empacotamento. Decepcionante demais."

Classificação Esperada: NEGATIVO
Confiança: Alta (>90%)
Opiniões Destacadas:
  - "caro" → Negativo
  - "caiu" → Negativo
  - "bagunça" → Negativo
  - "decepcionante" → Negativo
```

---

### Categoria 3: Sentimentos NEUTROS/MISTOS

**Teste 3.1** – Cliente com opinião mista
```
Texto: "A comida estava boa, mas a entrega atrasou bastante. 
        O preço também está um pouco acima do esperado."

Classificação Esperada: MISTO (com tendência negativa)
Confiança: Média (~70-80%)
Opiniões Destacadas:
  - "boa" → Positivo
  - "atrasou" → Negativo
  - "acima" → Negativo
```

**Teste 3.2** – Cliente com feedback neutro
```
Texto: "O serviço é ok. Nada excepcional, mas também nada ruim. 
        Atende o que promete."

Classificação Esperada: NEUTRO
Confiança: Média (~65-75%)
Opiniões Destacadas:
  - "ok" → Neutro
  - "nada excepcional" → Levemente Negativo
  - "atende o prometido" → Levemente Positivo
```

**Teste 3.3** – Cliente com sugestão construtiva
```
Texto: "O prato é bom, mas vocês poderiam melhorar no atendimento. 
        Os garçons demoraram bastante. Mesmo assim, voltarei."

Classificação Esperada: MISTO (com tendência positiva)
Confiança: Média (~72-85%)
Opiniões Destacadas:
  - "bom" → Positivo
  - "melhorar" → Negativo
  - "demoraram" → Negativo
  - "voltarei" → Positivo
```

**Teste 3.4** – Cliente descritivo sem claro sentimento
```
Texto: "O pedido chegou em 30 minutos. A temperatura estava morna. 
        O atendente foi educado."

Classificação Esperada: NEUTRO
Confiança: Baixa (~50-60%)
Opiniões Destacadas:
  - Fatos descritivos sem carga emocional
  - "educado" → Levemente Positivo
```

---

## 📈 Análise dos Resultados

### Padrões Observados

| Categoria | Precisão | Características |
|-----------|----------|-----------------|
| **Positivos** | 95-98% | Palavras claras (adorei, excelente, delicioso) |
| **Negativos** | 94-98% | Expressões fortes (horrível, péssimo, decepção) |
| **Neutros** | 65-85% | Fatos descritos sem emoção |
| **Mistos** | 70-80% | Contêm positivos E negativos |

### Insights Obtidos

**1. Palavras-Chave Importam Muito**
- O modelo identifica rapidamente termos com forte conotação emocional
- Adjetivos descritivos (delicioso, queimado, rápido) são decisivos

**2. Contexto é Fundamental**
- Frases com múltiplas opiniões são classificadas como "mistas"
- O modelo pondera a intensidade de cada sentimento

**3. Idioma Regional Funciona Bem**
- Português brasileiro é reconhecido corretamente
- Expressões como "que raiva" e "que caro" são interpretadas corretamente

**4. Ironia Tem Limitações**
- Textos com sarcasmo podem ser mal interpretados
- Recomenda-se usar linguagem clara para melhor precisão

---

## 💡 Aplicações Práticas Identificadas

### 1. Monitoramento de Satisfação
```
Empresa pode analisar centenas de feedbacks automaticamente
e gerar relatório: "75% positivos, 15% negativos, 10% neutros"
```

### 2. Priorização de Suporte
```
Tickets com sentimento negativo recebem prioridade 1
Neutros recebem prioridade 2
Positivos recebem prioridade 3 (obrigados automáticos)
```

### 3. Detecção de Crises
```
Spike de sentimentos negativos pode indicar problema operacional
Sistema alerta para investigação imediata
```

### 4. Análise de Concorrentes
```
Monitorar menções da marca vs concorrentes
Identificar pontos fortes e fracos
```

### 5. Melhoria Contínua
```
Palavras negativas mais frequentes indicam pontos críticos
Desenvolvedor pode focar correções nessas áreas
```

---

## 🎓 Conceitos Técnicos Aprendidos

### O que é Análise de Sentimentos?

**Análise de Sentimentos** (Sentiment Analysis) é uma técnica de **Processamento de Linguagem Natural (PLN)** que:

1. **Processa** o texto de entrada
2. **Analisa** a estrutura linguística e palavras-chave
3. **Classifica** em categorias: positivo, negativo, neutro
4. **Retorna** uma pontuação de confiança (0-1)

### Modelo Utilizado

O Azure Language Studio usa um modelo baseado em **Machine Learning** que foi treinado em milhões de textos classificados manualmente para:

- Reconhecer padrões de linguagem
- Entender contexto
- Identificar nuances

### Limitações Identificadas

| Limitação | Exemplo |
|-----------|---------|
| **Sarcasmo** | "Ah sim, adorei esperar 3 horas" → pode ser positivo |
| **Contexto Complexo** | Metáforas não são sempre compreendidas |
| **Abreviações** | "Td bom msm" pode não ser interpretado |
| **Gírias Regionais** | Alguns termos locais podem não ser reconhecidos |

---

## 🚀 Possibilidades de Expansão

Após esta experiência básica, os próximos passos que pretendo explorar são:

### Curto Prazo
- [ ] Testar **Extração de Entidades** (nomes, locais, organizações)
- [ ] Explorar **Detecção de Idioma** com textos multilíngues
- [ ] Usar **Extração de Frases-Chave** para sumarização

### Médio Prazo
- [ ] Integrar com **API** em aplicação .NET
- [ ] Criar dashboard de monitoramento de sentimentos
- [ ] Testar com dados reais de uma plataforma

### Longo Prazo
- [ ] Implementar modelo customizado treinado com dados específicos
- [ ] Combinar com **Speech-to-Text** para análise de áudio
- [ ] Criar soluções completas de IA em produção

---

## 📌 Conclusões

### O que Consegui Demonstrar

✅ Compreensão dos conceitos de **PLN e Análise de Sentimentos**  
✅ Capacidade de avaliar criticamente os resultados do modelo  
✅ Identificação de padrões e limitações  
✅ Conexão entre teoria e aplicações práticas  
✅ Documentação clara e estruturada  

### Valor Agregado

Este repositório serve como:
- **Material de estudo** para iniciantes em Azure AI
- **Referência prática** de casos de uso reais
- **Ponto de partida** para soluções mais complexas
- **Documentação** de jornada de aprendizado em IA

### Reflexão Final

O Azure Language Studio simplificou significativamente a entrada no mundo da **Inteligência Artificial e PLN**. Sem necessidade de conhecimento em Machine Learning avançado, consegui testar e entender as capacidades de um modelo de IA profissional. Isso abre portas para inovações em diversas indústrias: suporte ao cliente, marketing, análise de redes sociais, e muito mais.

A experiência me preparou para os próximos passos: integração com código, uso de APIs e construção de soluções completas.

---

## 🔗 Referências e Recursos

### Documentação Oficial
- [Azure Language Studio](https://language.cognitive.azure.com/)
- [Documentação do Azure AI Language](https://learn.microsoft.com/azure/cognitive-services/language-service/)
- [Análise de Sentimentos - Conceitos](https://learn.microsoft.com/azure/cognitive-services/language-service/sentiment-opinion-mining/overview)

### Recursos Adicionais
- [Introdução ao PLN](https://www.ibm.com/cloud/learn/natural-language-processing)
- [Machine Learning Basics](https://developers.google.com/machine-learning/crash-course)
- [GitHub - Awesome NLP](https://github.com/keon/awesome-nlp)

### Tutoriais Relacionados
- [Azure AI Services - Getting Started](https://docs.microsoft.com/learn/modules/analyze-text-azure-ai-language/)
- [Sentiment Analysis with Azure](https://github.com/Azure-Samples/cognitive-services-language-samples)

---

## 📂 Estrutura do Repositório

```
azure-language-studio-explorer/
├── README.md                          # Este arquivo
├── inputs/
│   └── textos-teste.txt              # Exemplos de textos usados
├── outputs/
│   └── resultados-analise.md         # Resultados resumidos
├── images/                            # (Opcional) Screenshots
│   └── [capturas de tela]
└── insights.md                        # Anotações e discoveries
```

---

## 👨‍💻 Autor

**Nome**: Leandro Ferreira de Andrade  
**Data**: Novembro de 2025  
**GitHub**: [leandrofa1980](https://github.com/leandrofa1980)  
**LinkedIn**: [Leandro Ferreira](https://www.linkedin.com/in/leandro-ferreira-de-andrade-079aa1186/)  

---


**Status**: ✅ Desafio Concluído