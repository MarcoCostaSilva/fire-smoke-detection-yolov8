<h1 align="center">Fire and Smoke Detection with YOLOv8<br>Detecção de Fogo e Fumaça com YOLOv8</h1>

<p align="center">
  <a href="https://docs.ultralytics.com/"><img alt="Ultralytics YOLOv8" src="https://img.shields.io/badge/Ultralytics-YOLOv8-111F68?style=flat"></a>
  <a href="https://www.python.org/"><img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white"></a>
  <a href="https://www.kaggle.com/"><img alt="Kaggle" src="https://img.shields.io/badge/Kaggle-20BEFF?style=flat&logo=kaggle&logoColor=white"></a>
  <a href="https://huggingface.co/marco1988/ericsson-fire-detection"><img alt="Hugging Face" src="https://img.shields.io/badge/Hugging%20Face-modelo%20%2F%20model-FFD21E?style=flat&logo=huggingface&logoColor=black"></a>
  <a href="https://roboflow.com"><img alt="Roboflow" src="https://img.shields.io/badge/Roboflow-6706CE?style=flat"></a>
  <a href="https://jupyter.org/"><img alt="Jupyter" src="https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white"></a>
  <img alt="mAP@0.5" src="https://img.shields.io/badge/mAP%400.5-0.745-16a34a?style=flat">
  <img alt="F1-Score" src="https://img.shields.io/badge/F1--Score-0.700-1d4ed8?style=flat">
  <img alt="Git" src="https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white">
  <img alt="GitHub" src="https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white">
</p>

<p align="center"><a href="#português-pt-br">Português</a> | <a href="#english">English</a></p>

<p align="center">
  <img src="docs/images/resultados_pt.png" width="95%" alt="Resumo do projeto: 85.286 imagens, 4 versões treinadas, mAP@0,5 de 0,745 e F1-Score de 0,700 no modelo final, recall de smoke de 0,64 e inferência de cerca de 8 ms por quadro">
</p>

---

## Português (PT-BR)

Sistema de **detecção automatizada de fogo e fumaça** por visão computacional, desenvolvido como resposta ao **Desafio 2 do Ericsson Innovation Lab**, em parceria com Facens, Softex e MCTI, pelo **Grupo FireFighter**. A solução prevê um **robô móvel autônomo (AMR)** com um modelo **YOLOv8** que processa imagens em tempo real e emite alertas sem depender de vigilância humana constante. O trabalho percorreu um ciclo completo de engenharia de IA, com **4 versões do modelo**, cada uma testando uma hipótese. O modelo final está publicado no **Hugging Face Hub**.

### Sumário

- [Visão geral](#visão-geral)
- [Resultados](#resultados)
- [Dataset](#dataset)
- [Pipeline de treinamento](#pipeline-de-treinamento)
- [Análises principais](#análises-principais)
- [Início rápido](#início-rápido)
- [Roadmap para produção](#roadmap-para-produção)
- [Principais aprendizados](#principais-aprendizados)
- [Limitações](#limitações)
- [Equipe e contexto institucional](#equipe-e-contexto-institucional)
- [Recursos](#recursos)
- [Autor](#autor)
- [Contato](#contato)

### Visão geral

**Contexto.** Ambientes industriais críticos, como chãos de fábrica e subestações elétricas, exigem monitoramento contínuo em locais de difícil acesso e com condições visuais adversas. A detecção tardia de um evento pode causar danos irreversíveis a pessoas, equipamentos e operações.

| Item | Descrição |
|---|---|
| Desafio | Desafio 2 do Ericsson Innovation Lab |
| Parceiros | Facens, Softex e Ministério da Ciência, Tecnologia e Inovação (MCTI) |
| Equipe | Grupo FireFighter (Grupo 04), 8 integrantes |
| Tarefa | Detecção de objetos em imagens: `fire` (fogo) e `smoke` (fumaça) |
| Modelo | YOLOv8 (n e s), com fine-tuning a partir de pesos pré-treinados |
| Dados | Fire & Smoke Merged, com 85.286 imagens (Roboflow) |
| Plataforma | Kaggle Notebooks, GPU Tesla T4 |
| Modelo recomendado | v4 (`cls=1,5`): mAP@0,5 de 0,745 e F1-Score de 0,700 |

**O que foi feito**

- Curadoria e análise crítica do dataset (85.286 imagens)
- Treinamento iterativo de **4 versões do modelo**, cada uma testando uma hipótese específica
- Interpretação das métricas e das matrizes de confusão
- Identificação de falhas sistemáticas e propostas concretas de melhoria
- Análise de viabilidade para uso em produção no ambiente real

<p align="center">
  <img src="docs/images/jornada_pt.png" width="95%" alt="Jornada dos treinos: dataset, v1 baseline, v2 otimizado, v3 balanceamento com resultado negativo e v4 final">
</p>

### Resultados

| Modelo | Arquitetura | Épocas | Precisão | Recall | F1-Score | mAP@0,5 | mAP@0,5:0,95 |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| v1 Baseline | YOLOv8n | 20 | 0,7255 | 0,6350 | 0,6772 | 0,7179 | 0,4254 |
| v2 Otimizado | YOLOv8s | 50 | 0,7362 | 0,6521 | 0,6917 | 0,7391 | 0,4386 |
| v3 Balanceado | YOLOv8s | 30 | 0,7227 | 0,6386 | 0,6781 | 0,7218 | 0,4235 |
| **v4 (`cls=1,5`)** | **YOLOv8s** | **50** | **0,7440** | **0,6610** | **0,7001** | **0,7450** | **0,4386** |

<p align="center">
  <img src="docs/images/evolucao_modelos_pt.png" width="85%" alt="Evolução de mAP@0,5, F1-Score e recall nas versões v1 a v4, com o v4 como melhor resultado">
</p>

> **O v4 é o modelo recomendado.** Ele tem os melhores valores de precisão, recall, F1-Score e mAP@0,5, e é o primeiro modelo da série com F1-Score acima de 0,70. No mAP@0,5:0,95, o v4 empata com o v2 (0,4386).

### Dataset

O dataset é o **Fire & Smoke Merged**, resultado da fusão de dois conjuntos públicos do Roboflow:

- **Fire and Smoke Industrial** (FireSmokeHuman), com 65 mil imagens
- **D-Fire**, com 20,3 mil imagens

A fusão amplia o volume e a diversidade de cenários: ambientes, condições de iluminação, escalas de objeto e ângulos de captura diferentes.

| Partição | Imagens |
|:---|---:|
| Treino | 59.529 |
| Validação | 16.847 |
| Teste | 8.910 |
| **Total** | **85.286** |

| Classe | Anotações | Proporção |
|:---|---:|---:|
| `fire` | 102.194 | 71,5% |
| `smoke` | 40.768 | 28,5% |
| Razão | cerca de 2,5 vezes mais fogo que fumaça | |

<p align="center">
  <img src="docs/images/dataset_pt.png" width="95%" alt="Imagens por partição e anotações por classe: 102.194 de fire e 40.768 de smoke">
</p>

Esse desbalanceamento é apontado como a causa raiz da diferença de desempenho entre as classes e motivou as estratégias dos treinos 3 e 4.

### Pipeline de treinamento

<details>
<summary><b>Treino 1: Baseline (YOLOv8n, 20 épocas)</b></summary>

Ponto de partida intencional: antes de otimizar, é preciso saber de onde se parte. O YOLOv8n (nano) foi a referência por ser a variante mais leve da família.

| Parâmetro | Valor |
|:---|:---|
| Arquitetura | YOLOv8n (nano) |
| Épocas | 20 |
| Tamanho da imagem | 640×640 |
| Batch size | 16 |
| Otimizador | SGD (padrão) |

```python
from ultralytics import YOLO

model_v1 = YOLO("yolov8n.pt")
model_v1.train(
    data="data.yaml",
    epochs=20,
    imgsz=640,
    batch=16,
    name="fire_smoke_v1_yolov8n",
)
```

| Métrica | Valor |
|:---|---:|
| Precisão | 0,7255 |
| Recall | 0,6350 |
| F1-Score | 0,6772 |
| mAP@0,5 | 0,7179 |
| mAP@0,5:0,95 | 0,4254 |

**Principais achados**

- Recall de smoke de 0,610: 38% dos eventos de fumaça foram confundidos com o fundo
- Todas as curvas de métricas ainda subiam na época 20, então o modelo não tinha convergido
- Sem overfitting: as perdas de treino e validação desceram juntas
- Confusão entre fire e smoke mínima (1%), o que indica classes bem diferenciadas

</details>

<details>
<summary><b>Treino 2: Otimizado (YOLOv8s, 50 épocas)</b></summary>

Com o baseline estabelecido, quatro frentes foram melhoradas ao mesmo tempo: mais capacidade de arquitetura (nano para small), mais épocas de convergência, troca do otimizador e um pipeline de augmentation mais rico.

| Parâmetro | Valor |
|:---|:---|
| Arquitetura | YOLOv8s (small) |
| Épocas | 50 |
| Otimizador | AdamW com cosine scheduler |
| Augmentation | mosaic, flip, HSV e variações de escala |
| Early stopping | patience=5 |

```python
model_v2 = YOLO("yolov8s.pt")
model_v2.train(
    data="data.yaml",
    epochs=50,
    imgsz=640,
    batch=16,
    optimizer="AdamW",
    lr0=0.001,
    lrf=0.01,
    cos_lr=True,
    warmup_epochs=2,
    patience=5,
    mosaic=1.0,
    flipud=0.3,
    fliplr=0.5,
    degrees=10.0,
    hsv_h=0.015,
    hsv_s=0.7,
    hsv_v=0.4,
    scale=0.5,
)
```

| Métrica | v1 | v2 | Variação |
|:---|---:|---:|---:|
| Precisão | 0,7255 | 0,7362 | +0,011 |
| Recall | 0,6350 | 0,6521 | +0,017 |
| F1-Score | 0,6772 | 0,6917 | +0,015 |
| mAP@0,5 | 0,7179 | 0,7391 | **+0,021** |
| mAP@0,5:0,95 | 0,4254 | 0,4386 | +0,013 |

**Principais achados**

- Melhora consistente em todas as métricas: as mudanças se reforçaram
- Falsos negativos de smoke caíram de 38% para 36%
- A lacuna estrutural persiste: smoke ainda perde 1 em cada 3 eventos reais

</details>

<details>
<summary><b>Treino 3: Balanceamento de classes (YOLOv8s, 30 épocas)</b></summary>

Hipótese testada: penalizar mais os erros da classe `smoke` no treinamento melhoraria a detecção dela. Resultado: a hipótese **não se confirmou** na escala testada.

| Parâmetro | Valor |
|:---|:---|
| Arquitetura | YOLOv8s |
| Épocas | 30 |
| Otimizador | AdamW com cosine |
| `cls_pw` | **0,5**, expoente dos pesos de classe por frequência inversa (penalidade extra nos erros de smoke) |

| Métrica | v2 | v3 | Variação |
|:---|---:|---:|---:|
| Precisão | 0,7362 | 0,7227 | **−0,014** |
| Recall | 0,6521 | 0,6386 | **−0,014** |
| mAP@0,5 | 0,7391 | 0,7218 | **−0,017** |

**Principais achados**

- O `cls_pw=0,5` desestabilizou o gradiente inicial: a `cls_loss` de validação começou em cerca de 3,4
- A detecção de smoke **não** melhorou, e a de fire também piorou
- Resultado negativo valioso: a estratégia usada para tratar o desbalanceamento importa tanto quanto a decisão de tratá-lo
- Conclusão: balancear pesos de classe com `cls_pw` nessa escala foi contraproducente

</details>

<details open>
<summary><b>Treino 4: Peso da perda de classificação (YOLOv8s, 50 épocas), modelo final</b></summary>

Em vez de alterar o peso por classe (`cls_pw`), o treino 4 aumenta o **peso global da perda de classificação** (`cls=1,5`; o padrão na documentação atual do Ultralytics é 0,5), forçando o modelo a dar mais atenção aos exemplos difíceis de **ambas** as classes. Nos arquivos do Hugging Face esta versão aparece como `treino4_yolov8s_focal`.

| Parâmetro | Valor |
|:---|:---|
| Arquitetura | YOLOv8s |
| Épocas | 50 |
| Otimizador | AdamW com cosine |
| `cls` | **1,5**, foco global em exemplos difíceis |
| Limiar ótimo | **0,206**, pela análise da curva F1 |

```python
model_v4 = YOLO("yolov8s.pt")
model_v4.train(
    data="data.yaml",
    epochs=50,
    imgsz=640,
    batch=16,
    optimizer="AdamW",
    cos_lr=True,
    cls=1.5,       # parâmetro-chave
)
```

**Comparativo completo**

| Métrica | v1 | v2 | v3 | **v4** |
|:---|---:|---:|---:|---:|
| Precisão | 0,7255 | 0,7362 | 0,7227 | **0,7440** |
| Recall | 0,6350 | 0,6521 | 0,6386 | **0,6610** |
| F1-Score | 0,6772 | 0,6917 | 0,6781 | **0,7001** |
| mAP@0,5 | 0,7179 | 0,7391 | 0,7218 | **0,7450** |
| mAP@0,5:0,95 | 0,4254 | 0,4386 | 0,4235 | **0,4386** |

**Resultados por classe** (proporção dos eventos)

| Classe | v1 | v2 | v3 | v4 |
|:---|---:|---:|---:|---:|
| Fire detectado | 0,74 | 0,77 | 0,75 | **0,77** |
| Smoke detectado | 0,61 | 0,63 | 0,62 | **0,64** |
| Fire confundido com o fundo (falso negativo) | 0,26 | 0,23 | 0,25 | **0,23** |
| Smoke confundido com o fundo (falso negativo) | 0,38 | 0,36 | 0,38 | **0,35** |

**Principais achados**

- Primeiro modelo da série a superar F1 = 0,70
- Melhor recall de smoke da série (0,640)
- Curvas de aprendizado suaves e estáveis, sem overfitting
- A convergência se estabiliza por volta da época 20, com ganhos marginais até a 50
- Tempo de inferência de cerca de **8 ms por quadro**, viável para tempo real em hardware embarcado

</details>

### Análises principais

#### Fogo vs fumaça: a lacuna estrutural

Nos 4 treinos, `fire` supera `smoke` de forma consistente:

| Métrica | Diferença média (fire menos smoke) |
|:---|:---|
| mAP@0,5 | cerca de 13 pontos percentuais |
| Recall | cerca de 12 pontos percentuais |
| Precisão | cerca de 0,001 (praticamente empatadas) |

<p align="center">
  <img src="docs/images/fire_vs_smoke_pt.png" width="85%" alt="Proporção de eventos de fire e de smoke detectados nas versões v1 a v4: fire entre 0,74 e 0,77 e smoke entre 0,61 e 0,64">
</p>

**Conclusão:** o problema é de **cobertura**, não de discriminação. O modelo distingue fire de smoke (confusão menor que 1% na matriz), mas não encontra os eventos de fumaça, principalmente em baixa densidade e com sinal visual ambíguo.

**Causa raiz apontada:** o desbalanceamento de 2,5 para 1 no dataset (102.194 anotações de fire contra 40.768 de smoke), um problema de **dados** e não de arquitetura ou de hiperparâmetros.

#### Tolerância ao erro

Em segurança industrial, os erros são assimétricos:

- **Falso negativo** (incêndio não detectado): risco à vida e danos catastróficos. Custo altíssimo.
- **Falso positivo** (alarme falso): parada de produção e desgaste operacional. Custo controlável.

Por isso o **recall deve ser maximizado**, mesmo que a precisão caia.

| Métrica | Mínimo recomendado para produção |
|:---|---:|
| Recall de fire | 0,85 |
| Recall de smoke | 0,80 |
| Precisão | 0,70 |
| F1-Score | 0,75 |

<p align="center">
  <img src="docs/images/criterios_producao_pt.png" width="85%" alt="Modelo v4 frente aos mínimos de produção: atinge só a precisão; recall de fire, recall de smoke e F1-Score ficam abaixo">
</p>

Com as métricas globais, só a precisão do v4 atinge o mínimo. O material original afirma que o v4 atende aos critérios apenas para fire em boas condições de iluminação, o que não aparece nas métricas acima (recall de fire de 0,77 contra 0,85) e deve ser confirmado no notebook.

#### Como lidar com falsos positivos

1. **Filtragem temporal** (a mais eficaz para o AMR): exigir a detecção em **N quadros consecutivos** antes de disparar o alerta. A cerca de 10 FPS, 3 quadros consecutivos somam só **0,3 s** de latência e eliminam a maioria dos falsos positivos por reflexos e vapores instantâneos.
2. **Limiares por classe**, com base na curva F1 do v4 (limiar ótimo de 0,206): `fire` com confiança de pelo menos 0,20 (mais sensível, risco maior) e `smoke` com pelo menos 0,18 (sinal precoce).
3. **Zonas de exclusão**: mapear regiões do ambiente onde vapores e reflexos são frequentes e aplicar limiares mais altos nelas.

#### Validação do modelo

1. **Separação rigorosa dos dados:** treino, validação e teste definidos antes do treinamento
2. **Conjunto de teste independente** (8.910 imagens), que o modelo não viu em nenhuma etapa anterior
3. **Comparação entre 4 versões:** evita o viés de otimizar um único modelo

**Limitação principal:** o dataset é público e de uso geral, sem imagens capturadas pelo AMR no ambiente real. A validação definitiva exige imagens do próprio robô em operação.

### Início rápido

**Usando o modelo final (v4)**

```python
from huggingface_hub import hf_hub_download
from ultralytics import YOLO

# Download the recommended model / Baixa o modelo recomendado
hf_hub_download(
    repo_id="marco1988/ericsson-fire-detection",
    filename="treino4_yolov8s_focal/best_final.pt",
    local_dir="./modelo"
)

# Load and run inference / Carrega e roda inferência
model = YOLO("./modelo/treino4_yolov8s_focal/best_final.pt")

results = model.predict(
    source="your_image.jpg",  # image, video, webcam, or folder
    conf=0.20,                # recommended threshold / threshold recomendado
    save=True
)
```

**Reproduzindo do zero (Kaggle)**

1. Configure os *secrets* no Kaggle: `HF_TOKEN` (token do Hugging Face) e `ROBOFLOW_KEY` (chave da API do Roboflow). Não grave chaves no código nem no repositório.
2. Abra o notebook `Ericsson-Project-Grupo-04-FireFighters.ipynb`.
3. Execute todas as células em ordem: os treinos v1 a v4 rodam em sequência.
4. Os artefatos são salvos automaticamente no Hugging Face.

| Item | Detalhe |
|:---|:---|
| Plataforma | Kaggle Notebooks |
| GPU | Tesla T4 (15 GB de VRAM) |
| Python | 3.12 |
| Framework | Ultralytics YOLOv8 |
| Dataset | Fire & Smoke Merged, Roboflow (85.286 imagens) |

**Estrutura do repositório**

```text
ericsson-fire-detection/
├── Ericsson-Project-Grupo-04-FireFighters.ipynb   # notebook principal
├── Relatório-Técnico-Grupo-04-FireFighter.pdf     # relatório técnico
├── docs/images/                                   # figuras deste README
└── README.md
```

Os pesos ficam no Hugging Face (`marco1988/ericsson-fire-detection`):

```text
treino1_yolov8n/            best.pt, results.csv e matrizes de confusão
treino2_yolov8s/            best_final.pt e results_final.csv
treino3_yolov8s_balanced/   best.pt e results-03.csv
treino4_yolov8s_focal/      best_final.pt e results-v4.csv   (usar este)
```

### Roadmap para produção

| Critério | Status | Observação |
|:---|:---:|:---|
| Velocidade de inferência | Aprovado | Cerca de 8 ms por quadro, viável para tempo real |
| Recall de fire | Parcial | 0,75 a 0,77, abaixo do mínimo recomendado (0,85) |
| Recall de smoke | Reprovado | 0,64, muito abaixo do mínimo (0,80) |
| Generalização | Parcial | Testado em dataset geral, não no ambiente real |
| Hardware embarcado | Aprovado | YOLOv8s é compatível com GPUs embarcadas (Jetson e similares) |
| Integração com o AMR | Pendente | Exige o desenvolvimento de uma interface de alertas |

**O v4 está pronto para a Fase 1, de monitoramento passivo:** operação no AMR com alertas revisados por um operador humano. Ele **não** está pronto para autonomia total sem supervisão.

<p align="center">
  <img src="docs/images/roadmap_pt.png" width="95%" alt="Roadmap em três fases: monitoramento passivo no AMR, retreino com dataset híbrido e filtro temporal, e validação formal com certificação">
</p>

### Principais aprendizados

> **YOLO é a ferramenta, não a solução.** O diferencial esteve nas decisões de design: qual otimizador, quantas épocas, como tratar o desbalanceamento, onde calibrar o limiar de confiança e, sobretudo, como interpretar os erros do modelo para orientar a próxima iteração.

- **Smoke é mais difícil que fire.** O desbalanceamento de 2,5 para 1 e a natureza visual da fumaça (difusa e translúcida) tornam a detecção estruturalmente mais complexa.
- **Recall é a métrica que importa.** Em segurança industrial, não detectar um incêndio real é sempre pior que gerar um alarme falso.
- **Dados do ambiente real são insubstituíveis.** Nenhuma estratégia de treino substitui imagens do próprio robô em operação.
- **Um experimento que falha é valioso.** O treino 3 mostrou que o `cls_pw=0,5` foi contraproducente e reorientou a estratégia para o modelo final.

### Limitações

- **Sem dados do ambiente real.** O dataset é público e de uso geral. O desempenho no ambiente do AMR não foi medido.
- **Recall abaixo dos mínimos de produção** para fire (0,75 a 0,77) e para smoke (0,64). O modelo serve a monitoramento passivo com revisão humana.
- **Comparação do treino 3 não isolada.** O v3 usou 30 épocas e os demais 50, então a queda de desempenho não pode ser atribuída só ao `cls_pw`.
- **Sem repetição de treinos.** Cada versão tem uma única execução, e diferenças de poucos milésimos (por exemplo, no mAP@0,5:0,95 entre v2 e v4) não indicam melhora com segurança.
- **Valores de recall de fire inconsistentes no material original:** 0,77 na matriz de confusão normalizada e 0,750 na tabela de viabilidade. Confirme no notebook.
- **Tempo de inferência** de cerca de 8 ms por quadro, sem o hardware de medição informado.
- **Limiares** (0,206 global, 0,20 para fire e 0,18 para smoke) vieram da curva F1 no dataset geral e precisam ser recalibrados em campo.
- **Licenças.** O Ultralytics YOLOv8 usa a licença AGPL-3.0, e os datasets do Roboflow têm termos próprios. Confira os termos antes de qualquer uso comercial.

### Equipe e contexto institucional

**Grupo FireFighter**

| # | Integrante |
|:---:|:---|
| 1 | André Yamane |
| 2 | Carlos Alexandre |
| 3 | Carlos Henrique Carneiro |
| 4 | Daniel Teixeira Cintori |
| 5 | Julio César de Souza |
| 6 | Marco Aurélio Costa da Silva |
| 7 | Marcos Takashi Muniz |
| 8 | Victor Hugo Vieira Tavares |

Desafio proposto pelo **Ericsson Innovation Lab**, em parceria com **Facens, Softex e Ministério da Ciência, Tecnologia e Inovação (MCTI)**. Facens: Faculdade de Engenharia de Sorocaba. Programa de Ciência de Dados e IA Aplicada, 2026.

### Recursos

| Recurso | Link |
|:---|:---|
| Pesos do modelo (Hugging Face) | [marco1988/ericsson-fire-detection](https://huggingface.co/marco1988/ericsson-fire-detection) |
| Dataset (Roboflow) | Fire & Smoke Merged: Fire and Smoke Industrial + D-Fire |
| Notebook | `Ericsson-Project-Grupo-04-FireFighters.ipynb` |
| Relatório técnico | `Relatório-Técnico-Grupo-04-FireFighter.pdf` |
| Framework | [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics) |
| Parâmetros de treino (`cls`, `cls_pw`) | [Documentação de configuração do Ultralytics](https://docs.ultralytics.com/usage/cfg) |

### Autor

Marco Aurélio Costa da Silva, integrante do Grupo FireFighter (Grupo 04).

### Contato

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/marco-costadasilva)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:marco.dev.data@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/MarcoCostaSilva)
[![Lattes](https://img.shields.io/badge/Lattes-CNPq-blue?style=flat)](https://lattes.cnpq.br/8887305754672433)
[![Portfólio](https://img.shields.io/badge/Portf%C3%B3lio-050D1A?style=flat&logo=githubpages&logoColor=00C8FF)](https://marcocostasilva.github.io)

<p align="right"><a href="#português-pt-br">↑ Voltar ao topo</a></p>

---

## English

An **automated fire and smoke detection system** based on computer vision, developed as a response to **Challenge 2 of the Ericsson Innovation Lab**, in partnership with Facens, Softex and MCTI, by the **FireFighter Group**. The proposed solution is an **autonomous mobile robot (AMR)** running a **YOLOv8** model that processes images in real time and issues alerts without constant human surveillance. The work went through a complete AI engineering cycle, with **4 model versions**, each testing one hypothesis. The final model is published on the **Hugging Face Hub**.

### Table of contents

- [Overview](#overview)
- [Results](#results)
- [Dataset](#dataset-1)
- [Training pipeline](#training-pipeline)
- [Key analysis](#key-analysis)
- [Quick start](#quick-start)
- [Production roadmap](#production-roadmap)
- [Key learnings](#key-learnings)
- [Limitations](#limitations)
- [Team and institutional context](#team-and-institutional-context)
- [Resources](#resources)
- [Author](#author)
- [Contact](#contact)

### Overview

**Context.** Critical industrial environments, such as factory floors and electrical substations, require continuous monitoring in hard-to-reach locations under adverse visual conditions. Late detection of an event can cause irreversible damage to people, equipment and operations.

| Item | Description |
|---|---|
| Challenge | Challenge 2 of the Ericsson Innovation Lab |
| Partners | Facens, Softex and the Brazilian Ministry of Science, Technology and Innovation (MCTI) |
| Team | FireFighter Group (Group 04), 8 members |
| Task | Object detection in images: `fire` and `smoke` |
| Model | YOLOv8 (n and s), fine-tuned from pretrained weights |
| Data | Fire & Smoke Merged, with 85,286 images (Roboflow) |
| Platform | Kaggle Notebooks, Tesla T4 GPU |
| Recommended model | v4 (`cls=1.5`): mAP@0.5 of 0.745 and F1-Score of 0.700 |

**What was done**

- Curation and critical analysis of the dataset (85,286 images)
- Iterative training of **4 model versions**, each testing a specific hypothesis
- Interpretation of metrics and confusion matrices
- Identification of systematic failures and concrete improvement proposals
- Feasibility analysis for production use in the real environment

<p align="center">
  <img src="docs/images/jornada_en.png" width="95%" alt="Training journey: dataset, v1 baseline, v2 optimized, v3 balancing with a negative result and v4 final">
</p>

<p align="center">
  <img src="docs/images/resultados_en.png" width="95%" alt="Project summary: 85,286 images, 4 trained versions, mAP@0.5 of 0.745 and F1-Score of 0.700 for the final model, smoke recall of 0.64 and inference of about 8 ms per frame">
</p>

### Results

| Model | Architecture | Epochs | Precision | Recall | F1-Score | mAP@0.5 | mAP@0.5:0.95 |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| v1 Baseline | YOLOv8n | 20 | 0.7255 | 0.6350 | 0.6772 | 0.7179 | 0.4254 |
| v2 Optimized | YOLOv8s | 50 | 0.7362 | 0.6521 | 0.6917 | 0.7391 | 0.4386 |
| v3 Balanced | YOLOv8s | 30 | 0.7227 | 0.6386 | 0.6781 | 0.7218 | 0.4235 |
| **v4 (`cls=1.5`)** | **YOLOv8s** | **50** | **0.7440** | **0.6610** | **0.7001** | **0.7450** | **0.4386** |

<p align="center">
  <img src="docs/images/evolucao_modelos_en.png" width="85%" alt="Evolution of mAP@0.5, F1-Score and recall across versions v1 to v4, with v4 as the best result">
</p>

> **v4 is the recommended model.** It has the best precision, recall, F1-Score and mAP@0.5, and it is the first model in the series with an F1-Score above 0.70. On mAP@0.5:0.95, v4 ties with v2 (0.4386).

### Dataset

The dataset is **Fire & Smoke Merged**, the result of combining two public Roboflow datasets:

- **Fire and Smoke Industrial** (FireSmokeHuman), with 65k images
- **D-Fire**, with 20.3k images

The merge increases volume and scenario diversity: different environments, lighting conditions, object scales and capture angles.

| Split | Images |
|:---|---:|
| Train | 59,529 |
| Validation | 16,847 |
| Test | 8,910 |
| **Total** | **85,286** |

| Class | Annotations | Share |
|:---|---:|---:|
| `fire` | 102,194 | 71.5% |
| `smoke` | 40,768 | 28.5% |
| Ratio | about 2.5 times more fire than smoke | |

<p align="center">
  <img src="docs/images/dataset_en.png" width="95%" alt="Images per split and annotations per class: 102,194 fire and 40,768 smoke">
</p>

This imbalance is identified as the root cause of the performance gap between classes and motivated the strategies in trainings 3 and 4.

### Training pipeline

<details>
<summary><b>Training 1: Baseline (YOLOv8n, 20 epochs)</b></summary>

Intentional starting point: before optimizing, you need to know where you start from. YOLOv8n (nano) was the reference for being the lightest variant in the family.

| Parameter | Value |
|:---|:---|
| Architecture | YOLOv8n (nano) |
| Epochs | 20 |
| Image size | 640×640 |
| Batch size | 16 |
| Optimizer | SGD (default) |

```python
from ultralytics import YOLO

model_v1 = YOLO("yolov8n.pt")
model_v1.train(
    data="data.yaml",
    epochs=20,
    imgsz=640,
    batch=16,
    name="fire_smoke_v1_yolov8n",
)
```

| Metric | Value |
|:---|---:|
| Precision | 0.7255 |
| Recall | 0.6350 |
| F1-Score | 0.6772 |
| mAP@0.5 | 0.7179 |
| mAP@0.5:0.95 | 0.4254 |

**Key findings**

- Smoke recall of 0.610: 38% of smoke events were confused with the background
- All metric curves were still rising at epoch 20, so the model had not converged
- No overfitting: training and validation losses went down together
- Minimal fire and smoke confusion (1%), which indicates well-differentiated classes

</details>

<details>
<summary><b>Training 2: Optimized (YOLOv8s, 50 epochs)</b></summary>

With the baseline established, four fronts were improved at once: more architecture capacity (nano to small), more convergence epochs, a different optimizer and a richer augmentation pipeline.

| Parameter | Value |
|:---|:---|
| Architecture | YOLOv8s (small) |
| Epochs | 50 |
| Optimizer | AdamW with cosine scheduler |
| Augmentation | mosaic, flip, HSV and scale variations |
| Early stopping | patience=5 |

```python
model_v2 = YOLO("yolov8s.pt")
model_v2.train(
    data="data.yaml",
    epochs=50,
    imgsz=640,
    batch=16,
    optimizer="AdamW",
    lr0=0.001,
    lrf=0.01,
    cos_lr=True,
    warmup_epochs=2,
    patience=5,
    mosaic=1.0,
    flipud=0.3,
    fliplr=0.5,
    degrees=10.0,
    hsv_h=0.015,
    hsv_s=0.7,
    hsv_v=0.4,
    scale=0.5,
)
```

| Metric | v1 | v2 | Change |
|:---|---:|---:|---:|
| Precision | 0.7255 | 0.7362 | +0.011 |
| Recall | 0.6350 | 0.6521 | +0.017 |
| F1-Score | 0.6772 | 0.6917 | +0.015 |
| mAP@0.5 | 0.7179 | 0.7391 | **+0.021** |
| mAP@0.5:0.95 | 0.4254 | 0.4386 | +0.013 |

**Key findings**

- Consistent improvement across all metrics: the changes reinforced each other
- Smoke false negatives dropped from 38% to 36%
- The structural gap persists: smoke still misses 1 in 3 real events

</details>

<details>
<summary><b>Training 3: Class balancing (YOLOv8s, 30 epochs)</b></summary>

Hypothesis tested: penalizing `smoke` errors more heavily during training would improve its detection. Result: the hypothesis was **not confirmed** at the scale tested.

| Parameter | Value |
|:---|:---|
| Architecture | YOLOv8s |
| Epochs | 30 |
| Optimizer | AdamW with cosine |
| `cls_pw` | **0.5**, exponent of the inverse-frequency class weights (extra penalty on smoke errors) |

| Metric | v2 | v3 | Change |
|:---|---:|---:|---:|
| Precision | 0.7362 | 0.7227 | **−0.014** |
| Recall | 0.6521 | 0.6386 | **−0.014** |
| mAP@0.5 | 0.7391 | 0.7218 | **−0.017** |

**Key findings**

- `cls_pw=0.5` destabilized the initial gradient: validation `cls_loss` started at about 3.4
- Smoke detection did **not** improve, and fire detection also got worse
- Valuable negative result: the strategy used to tackle imbalance matters as much as the decision to tackle it
- Conclusion: class-weight balancing via `cls_pw` at this scale was counterproductive

</details>

<details open>
<summary><b>Training 4: Classification loss weight (YOLOv8s, 50 epochs), final model</b></summary>

Instead of changing the per-class weight (`cls_pw`), training 4 increases the **global weight of the classification loss** (`cls=1.5`; the default in the current Ultralytics documentation is 0.5), pushing the model to pay more attention to hard examples from **both** classes. In the Hugging Face files this version appears as `treino4_yolov8s_focal`.

| Parameter | Value |
|:---|:---|
| Architecture | YOLOv8s |
| Epochs | 50 |
| Optimizer | AdamW with cosine |
| `cls` | **1.5**, global focus on hard examples |
| Optimal threshold | **0.206**, from the F1 curve analysis |

```python
model_v4 = YOLO("yolov8s.pt")
model_v4.train(
    data="data.yaml",
    epochs=50,
    imgsz=640,
    batch=16,
    optimizer="AdamW",
    cos_lr=True,
    cls=1.5,       # key parameter
)
```

**Full comparison**

| Metric | v1 | v2 | v3 | **v4** |
|:---|---:|---:|---:|---:|
| Precision | 0.7255 | 0.7362 | 0.7227 | **0.7440** |
| Recall | 0.6350 | 0.6521 | 0.6386 | **0.6610** |
| F1-Score | 0.6772 | 0.6917 | 0.6781 | **0.7001** |
| mAP@0.5 | 0.7179 | 0.7391 | 0.7218 | **0.7450** |
| mAP@0.5:0.95 | 0.4254 | 0.4386 | 0.4235 | **0.4386** |

**Per-class results** (share of events)

| Class | v1 | v2 | v3 | v4 |
|:---|---:|---:|---:|---:|
| Fire detected | 0.74 | 0.77 | 0.75 | **0.77** |
| Smoke detected | 0.61 | 0.63 | 0.62 | **0.64** |
| Fire confused with background (false negative) | 0.26 | 0.23 | 0.25 | **0.23** |
| Smoke confused with background (false negative) | 0.38 | 0.36 | 0.38 | **0.35** |

**Key findings**

- First model in the series to break the F1 = 0.70 barrier
- Best smoke recall in the series (0.640)
- Smooth, stable learning curves, with no overfitting
- Convergence stabilizes around epoch 20, with marginal gains up to epoch 50
- Inference time of about **8 ms per frame**, viable for real-time embedded use

</details>

### Key analysis

#### Fire vs smoke: the structural gap

Across all 4 trainings, `fire` consistently outperforms `smoke`:

| Metric | Average gap (fire minus smoke) |
|:---|:---|
| mAP@0.5 | about 13 percentage points |
| Recall | about 12 percentage points |
| Precision | about 0.001 (virtually tied) |

<p align="center">
  <img src="docs/images/fire_vs_smoke_en.png" width="85%" alt="Share of fire and smoke events detected across versions v1 to v4: fire between 0.74 and 0.77 and smoke between 0.61 and 0.64">
</p>

**Conclusion:** the problem is one of **coverage**, not discrimination. The model distinguishes fire from smoke (under 1% confusion in the matrix), but it fails to find smoke events, mainly at low density and with ambiguous visual signals.

**Root cause identified:** the 2.5:1 imbalance in the dataset (102,194 fire annotations versus 40,768 smoke), a **data** problem and not an architecture or hyperparameter one.

#### Error tolerance

In industrial safety, errors are asymmetric:

- **False negative** (undetected fire): risk to human life and catastrophic damage. Extremely high cost.
- **False positive** (false alarm): production stoppage and operational wear. Manageable cost.

So **recall must be maximized**, even if precision drops.

| Metric | Recommended production minimum |
|:---|---:|
| Fire recall | 0.85 |
| Smoke recall | 0.80 |
| Precision | 0.70 |
| F1-Score | 0.75 |

<p align="center">
  <img src="docs/images/criterios_producao_en.png" width="85%" alt="Model v4 against production minimums: it meets only precision; fire recall, smoke recall and F1-Score fall below">
</p>

With the overall metrics, only v4's precision reaches the minimum. The original material states that v4 meets the criteria only for fire in good lighting conditions, which does not show in the metrics above (fire recall of 0.77 versus 0.85) and should be confirmed in the notebook.

#### Handling false positives

1. **Temporal filtering** (the most effective for the AMR): require detection in **N consecutive frames** before triggering the alert. At about 10 FPS, 3 consecutive frames add only **0.3 s** of latency and remove most false positives from reflections and instantaneous vapors.
2. **Per-class thresholds**, based on the v4 F1 curve (optimal threshold of 0.206): `fire` with confidence of at least 0.20 (more sensitive, higher risk) and `smoke` with at least 0.18 (early signal).
3. **Exclusion zones**: map regions of the environment where vapors and reflections are frequent and apply higher thresholds there.

#### Model validation

1. **Strict data separation:** train, validation and test splits defined before training
2. **Independent test set** (8,910 images), which the model never saw in any previous stage
3. **Comparison across 4 versions:** avoids the bias of optimizing a single model

**Main limitation:** the dataset is public and general-purpose, without images captured by the AMR in the real environment. Definitive validation requires images from the robot itself in operation.

### Quick start

**Using the final model (v4)**

```python
from huggingface_hub import hf_hub_download
from ultralytics import YOLO

# Download the recommended model / Baixa o modelo recomendado
hf_hub_download(
    repo_id="marco1988/ericsson-fire-detection",
    filename="treino4_yolov8s_focal/best_final.pt",
    local_dir="./modelo"
)

# Load and run inference / Carrega e roda inferência
model = YOLO("./modelo/treino4_yolov8s_focal/best_final.pt")

results = model.predict(
    source="your_image.jpg",  # image, video, webcam, or folder
    conf=0.20,                # recommended threshold / threshold recomendado
    save=True
)
```

**Reproducing from scratch (Kaggle)**

1. Configure the *secrets* in Kaggle: `HF_TOKEN` (your Hugging Face token) and `ROBOFLOW_KEY` (your Roboflow API key). Never write keys in the code or in the repository.
2. Open the notebook `Ericsson-Project-Grupo-04-FireFighters.ipynb`.
3. Run all cells in order: trainings v1 to v4 run sequentially.
4. All artifacts are saved automatically to Hugging Face.

| Item | Detail |
|:---|:---|
| Platform | Kaggle Notebooks |
| GPU | Tesla T4 (15 GB VRAM) |
| Python | 3.12 |
| Framework | Ultralytics YOLOv8 |
| Dataset | Fire & Smoke Merged, Roboflow (85,286 images) |

**Repository structure**

```text
ericsson-fire-detection/
├── Ericsson-Project-Grupo-04-FireFighters.ipynb   # main notebook
├── Relatório-Técnico-Grupo-04-FireFighter.pdf     # technical report
├── docs/images/                                   # figures for this README
└── README.md
```

Weights live on Hugging Face (`marco1988/ericsson-fire-detection`):

```text
treino1_yolov8n/            best.pt, results.csv and confusion matrices
treino2_yolov8s/            best_final.pt and results_final.csv
treino3_yolov8s_balanced/   best.pt and results-03.csv
treino4_yolov8s_focal/      best_final.pt and results-v4.csv   (use this one)
```

### Production roadmap

| Criterion | Status | Note |
|:---|:---:|:---|
| Inference speed | Approved | About 8 ms per frame, viable for real time |
| Fire recall | Partial | 0.75 to 0.77, below the recommended minimum (0.85) |
| Smoke recall | Failed | 0.64, well below the minimum (0.80) |
| Generalization | Partial | Tested on a general dataset, not on the real environment |
| Embedded hardware | Approved | YOLOv8s is compatible with embedded GPUs (Jetson and similar) |
| AMR integration | Pending | Requires developing an alert interface |

**v4 is ready for Phase 1, passive monitoring:** operation on the AMR with alerts reviewed by a human operator. It is **not** ready for full autonomy without supervision.

<p align="center">
  <img src="docs/images/roadmap_en.png" width="95%" alt="Three-phase roadmap: passive monitoring on the AMR, retraining with a hybrid dataset and temporal filtering, and formal validation with certification">
</p>

### Key learnings

> **YOLO is the tool, not the solution.** The differentiator lay in design decisions: which optimizer, how many epochs, how to handle class imbalance, where to calibrate the confidence threshold and, above all, how to interpret model errors to guide the next iteration.

- **Smoke is harder than fire.** The 2.5:1 imbalance and the visual nature of smoke (diffuse and translucent) make its detection structurally more complex.
- **Recall is the metric that matters.** In industrial safety, failing to detect a real fire is always worse than raising a false alarm.
- **Real-environment data is irreplaceable.** No training strategy substitutes for images from the robot itself in operation.
- **A failing experiment is valuable.** Training 3 showed that `cls_pw=0.5` was counterproductive and redirected the strategy toward the final model.

### Limitations

- **No real-environment data.** The dataset is public and general-purpose. Performance in the AMR's environment was not measured.
- **Recall below production minimums** for fire (0.75 to 0.77) and for smoke (0.64). The model suits passive monitoring with human review.
- **Training 3 comparison is not isolated.** v3 used 30 epochs and the others 50, so the drop in performance cannot be attributed to `cls_pw` alone.
- **No repeated runs.** Each version has a single run, and differences of a few thousandths (for example, mAP@0.5:0.95 between v2 and v4) do not safely indicate improvement.
- **Inconsistent fire recall values in the original material:** 0.77 in the normalized confusion matrix and 0.750 in the feasibility table. Confirm in the notebook.
- **Inference time** of about 8 ms per frame, with the measurement hardware not stated.
- **Thresholds** (0.206 global, 0.20 for fire and 0.18 for smoke) came from the F1 curve on the general dataset and must be recalibrated on site.
- **Licenses.** Ultralytics YOLOv8 is under the AGPL-3.0 license, and Roboflow datasets have their own terms. Check the terms before any commercial use.

### Team and institutional context

**FireFighter Group**

| # | Member |
|:---:|:---|
| 1 | André Yamane |
| 2 | Carlos Alexandre |
| 3 | Carlos Henrique Carneiro |
| 4 | Daniel Teixeira Cintori |
| 5 | Julio César de Souza |
| 6 | Marco Aurélio Costa da Silva |
| 7 | Marcos Takashi Muniz |
| 8 | Victor Hugo Vieira Tavares |

Challenge proposed by the **Ericsson Innovation Lab**, in partnership with **Facens, Softex and the Brazilian Ministry of Science, Technology and Innovation (MCTI)**. Facens: Faculdade de Engenharia de Sorocaba. Data Science and Applied AI program, 2026.

### Resources

| Resource | Link |
|:---|:---|
| Model weights (Hugging Face) | [marco1988/ericsson-fire-detection](https://huggingface.co/marco1988/ericsson-fire-detection) |
| Dataset (Roboflow) | Fire & Smoke Merged: Fire and Smoke Industrial + D-Fire |
| Notebook | `Ericsson-Project-Grupo-04-FireFighters.ipynb` |
| Technical report | `Relatório-Técnico-Grupo-04-FireFighter.pdf` |
| Framework | [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics) |
| Training parameters (`cls`, `cls_pw`) | [Ultralytics configuration docs](https://docs.ultralytics.com/usage/cfg) |

### Author

Marco Aurélio Costa da Silva, member of the FireFighter Group (Group 04).

### Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/marco-costadasilva)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:marco.dev.data@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/MarcoCostaSilva)
[![Lattes](https://img.shields.io/badge/Lattes-CNPq-blue?style=flat)](https://lattes.cnpq.br/8887305754672433)
[![Portfolio](https://img.shields.io/badge/Portfolio-050D1A?style=flat&logo=githubpages&logoColor=00C8FF)](https://marcocostasilva.github.io)

<p align="right"><a href="#english">↑ Back to top</a></p>
