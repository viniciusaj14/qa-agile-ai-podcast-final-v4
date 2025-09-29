# Prompts — QA + Metodologias Ágeis + IA

## Ideação do Episódio (Podcast)
Você é um especialista em QA Ágil. Proponha 5 ideias de episódio focadas em como times de QA usam IA para:
- reduzir retrabalho,
- acelerar regressões,
- priorizar defeitos,
- gerar casos de teste inteligentes.

Para cada ideia: título, público-alvo, 3 tópicos e CTA prático.

## Roteiro (3–5 min)
Escreva um roteiro com tom didático para o tema: "QA Ágil com IA: mais valor em menos tempo".
Estruture em: abertura (20s), 3 blocos (planejamento, execução, aprendizado contínuo) e encerramento com CTA.
Inclua exemplos práticos com BDD/Cucumber, Rest Assured, e detecção de flakiness.

## Geração de Casos de Teste a partir de User Stories
Dada uma user story no formato:
"""
Como <persona>, eu quero <ação> para <benefício>.
Critérios de aceite: ...
Riscos conhecidos: ...
"""
Gere cenários Gherkin (Given/When/Then), incluindo casos felizes, bordas e negativos. Adicione tags @regressivo, @critico quando apropriado.

## Priorização de Defeitos com IA
A partir de uma lista de bugs (título, severidade, frequência, impacto em receita), classifique por **Risco x Urgência**. Produza um quadro (Alto/Med/Baixo) e recomende a ordem de correção para maximizar valor no sprint atual.

## Otimização de Regressão
Sugira uma suíte mínima de regressão baseada em risco, tempo de execução e cobertura funcional. Indique testes candidatos a paralelização e testes redundantes.

## Detecção de Flakiness
Dado o histórico de execuções (pass/fail por commit), aponte casos flaky e hipóteses de causa (timeout, dependência externa, dados instáveis), com plano de estabilização.

## Retrospectiva orientada por dados
Gere um sumário de retro com métricas (lead time de bugs, taxa de escape, MTTR, estabilidade da suíte) e 3 ações de melhoria para o próximo ciclo.

## Post de Divulgação
Escreva 3 variações curtas para divulgar o episódio no LinkedIn/Instagram com hashtags e CTA para o repositório.
