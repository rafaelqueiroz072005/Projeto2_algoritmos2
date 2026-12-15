# SafeDrive — Processamento de Sistema ADAS em C

Simulador em linha de comando de um **Sistema Avançado de Assistência ao Condutor (ADAS)**, desenvolvido em linguagem C para análise de risco de colisão frontal (AEB) e monitoramento de permanência em faixa a partir de amostras de telemetria veicular.

## Sobre o Projeto

O **SafeDrive** (`projeto1_alg.c`) coleta e processa até `100` amostras contendo velocidades do veículo, leituras de três sensores frontais (Radar, Lidar e Câmera) e distâncias laterais às faixas esquerda e direita. A partir do coeficiente de atrito da via e do perfil de sensibilidade selecionado, o sistema valida a distância frontal por mediana, calcula a distância segura de frenagem e classifica os níveis de alerta por amostra.

### Funcionalidades

* **Configuração inicial de condução:** definição do atrito da via e escolha do perfil de sensibilidade do ADAS (`Esportivo`, `Normal` ou `Seguro`).

* **Geração automática de dados:** carregamento de `50` amostras aleatórias para testes rápidos.

* **Inserção manual:** cadastro interativo de novas amostras de telemetria até o limite de `100` registros.

* **Fusão de sensores por mediana:** validação da distância frontal a partir de Radar, Lidar e Câmera, reduzindo o impacto de leituras discrepantes.

* **Análise de colisão e faixas:** cálculo de distância segura de parada, detecção de risco frontal (com acionamento simulado de AEB) e alerta de invasão de faixa esquerda e direita ajustado pela velocidade.

* **Relatório completo:** exibição detalhada por amostra com dados de entrada, valores processados, status individuais e status geral (`NORMAL`, `ATENCAO` ou `INTERVENCAO CRITICA EXIGIDA`).

## Lógica de Processamento

| Etapa | Função | Descrição | 
| ----- | ----- | ----- | 
| Carga inicial | `carregarDados` | Gera 50 amostras aleatórias (velocidade de 40 a 120 km/h, frontais de 10 a 100 m e laterais de 0,10 a 1,50 m). | 
| Validação frontal | `fazerMediana` | Calcula a mediana entre Radar, Lidar e Câmera para definir a distância validada. | 
| Distância segura | `calcularDistancia` | Converte a velocidade para m/s e calcula $(v \cdot t) + \frac{v^2}{2 \cdot \mu \cdot 9{,}81}$, onde $t$ é `1.0 s` (Esportivo), `1.5 s` (Normal) ou `2.0 s` (Seguro). | 
| Risco frontal | `analisarRisco` | Avalia a velocidade relativa e compara a distância validada com a distância segura (`SEGURO`, `ATENCAO` ou `RISCO DE COLISAO (AEB ACIONADO)`). | 
| Análise de faixas | `analisarFaixas` | Usa margem base de `0,50 m` (com acréscimo acima de 80 km/h) para classificar as faixas em `NORMAL`, `ATENCAO` ou `PERIGO DE INVASAO`. | 
| Relatório | `relatorio` | Imprime todas as métricas e define o status geral pelo maior nível de severidade da amostra. | 

## Pré-requisitos

* Compilador C (como **GCC** ou **Clang**).

* Utiliza apenas bibliotecas padrão da linguagem C (`stdio.h`, `stdlib.h`, `time.h`).

## Como Compilar e Executar

1. Clone ou baixe este repositório para a sua máquina.

2. No terminal, compile o código-fonte:

```
gcc projeto1_alg.c -o safedrive

```

3. Execute o programa:

```
./safedrive

```

*(No Windows, execute `safedrive.exe` após compilar.)*

## Como Usar

1. Informe o **coeficiente de atrito da via** (ex.: `0.7` para asfalto seco).

2. Escolha a **sensibilidade do ADAS** (`1` - Esportivo, `2` - Normal ou `3` - Seguro).

3. No menu principal do **SAFEDRIVE**, selecione a operação desejada:

   * `1` — Carregar 50 dados iniciais simulados.

   * `2` — Inserir uma nova amostra manualmente.

   * `3` — Processar todas as amostras e exibir o relatório no terminal.

   * `4` — Encerrar o programa.

## Estrutura de Arquivos

```
.
└── projeto1_alg.c   # Código-fonte principal do simulador SafeDrive

```