<div align="center">

<img src="https://img.shields.io/badge/YOLOv8-00BFFF?style=for-the-badge&logo=opencv&logoColor=white"/>
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white"/>
<img src="https://img.shields.io/badge/HuggingFace-FFD21F?style=for-the-badge&logo=huggingface&logoColor=black"/>
<img src="https://img.shields.io/badge/Roboflow-6706CE?style=for-the-badge&logo=roboflow&logoColor=white"/>

<br/><br/>

# 🔥 Fire & Smoke Detection with AI
### Detecção de Fumaça e Incêndio com Inteligência Artificial

**Ericsson Innovation Lab — Desafio 2 / Challenge 2**

*Grupo FireFighter · Facens / Softex / MCTI*

---

[![Model on HuggingFace](https://img.shields.io/badge/🤗_Model-marco1988/ericsson--fire--detection-yellow)](https://huggingface.co/marco1988/ericsson-fire-detection)
[![Dataset: Roboflow](https://img.shields.io/badge/Dataset-Fire_%26_Smoke_Merged-6706CE)](https://roboflow.com)
[![mAP@0.5](https://img.shields.io/badge/mAP@0.5-0.745-brightgreen)]()
[![F1--Score](https://img.shields.io/badge/F1--Score-0.700-blue)]()
[![Inference](https://img.shields.io/badge/Inference-~8ms/frame-orange)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-lightgrey)]()

</div>

---

## 🌐 Language / Idioma

> 🇧🇷 **Português** → seções marcadas com `[PT]`
> 🇺🇸 **English** → sections marked with `[EN]`

---

<details open>
<summary><h2>🇧🇷 [PT] Visão Geral do Projeto</h2></summary>

Este repositório documenta o desenvolvimento de um sistema de **detecção automatizada de fumaça e incêndio** com Inteligência Artificial, construído como resposta ao **Desafio 2** proposto pelo laboratório de inovação da Ericsson.

### Contexto

Ambientes industriais críticos — como chãos de fábrica e subestações elétricas — exigem monitoramento contínuo em locais de difícil acesso e condições visuais adversas. A detecção tardia de um evento pode resultar em danos irreversíveis a pessoas, equipamentos e operações.

A solução proposta integra um **robô autônomo (AMR)** com um modelo de visão computacional baseado na arquitetura **YOLOv8**, capaz de processar imagens em tempo real e emitir alertas automáticos sem depender de vigilância humana constante.

### O que foi feito

O trabalho foi estruturado como um **ciclo completo de engenharia de IA**:

- Curadoria e análise crítica do dataset (85.286 imagens)
- Treinamento iterativo de **4 versões do modelo**, cada uma testando uma hipótese específica
- Interpretação rigorosa das métricas e matrizes de confusão
- Identificação de falhas sistemáticas e propostas concretas de melhoria
- Análise de viabilidade para uso em produção no ambiente real da Ericsson

</details>

---

<details open>
<summary><h2>🇺🇸 [EN] Project Overview</h2></summary>

This repository documents the development of an **automated smoke and fire detection system** powered by Artificial Intelligence, built as a response to **Challenge 2** proposed by Ericsson's Innovation Lab.

### Context

Critical industrial environments — such as factory floors and electrical substations — require continuous monitoring in hard-to-reach locations under adverse visual conditions. Late detection of an event can result in irreversible damage to people, equipment, and operations.

The proposed solution integrates an **autonomous mobile robot (AMR)** with a computer vision model based on the **YOLOv8** architecture, capable of processing images in real time and issuing automatic alerts without relying on constant human surveillance.

### What was done

The project was structured as a **complete AI engineering cycle**:

- Curation and critical analysis of the dataset (85,286 images)
- Iterative training of **4 model versions**, each testing a specific hypothesis
- Rigorous interpretation of metrics and confusion matrices
- Identification of systematic failures and concrete improvement proposals
- Feasibility analysis for production deployment in Ericsson's real environment

</details>

---

## 📊 Results at a Glance / Resultados em Resumo

<div align="center">

| Model / Modelo | Architecture / Arquitetura | Epochs / Épocas | mAP@0.5 | Recall | F1-Score |
|:---:|:---:|:---:|:---:|:---:|:---:|
| v1 Baseline | YOLOv8n | 20 | 0.7179 | 0.6350 | 0.6772 |
| v2 Optimized | YOLOv8s | 50 | 0.7391 | 0.6521 | 0.6917 |
| v3 Balanced | YOLOv8s | 30 | 0.7218 | 0.6386 | 0.6781 |
| **v4 Focal ✅** | **YOLOv8s** | **50** | **0.7450** | **0.6610** | **0.7001** |

</div>

> ✅ **v4 is the recommended model for deployment** — it achieves the best results across all primary metrics, including the first F1-Score above 0.70 in the series.
>
> ✅ **v4 é o modelo recomendado para uso** — obtém os melhores resultados em todas as métricas principais, incluindo o primeiro F1-Score acima de 0.70 na série.

---

## 🗂️ Repository Structure / Estrutura do Repositório

```
📦 ericsson-fire-detection/
│
├── 📓 Ericsson-Project-Grupo-04-FireFighters.ipynb   ← Main notebook / Notebook principal
├── 📄 Relatório-Técnico-Grupo-04-FireFighter.pdf     ← Technical report / Relatório técnico
├── 📄 README.md                                       ← This file / Este arquivo
│
└── 🤗 HuggingFace: marco1988/ericsson-fire-detection
    ├── treino1_yolov8n/          ← best.pt · results.csv · confusion matrices
    ├── treino2_yolov8s/          ← best_final.pt · results_final.csv
    ├── treino3_yolov8s_balanced/ ← best.pt · results-03.csv
    └── treino4_yolov8s_focal/    ← best_final.pt · results-v4.csv  ← ✅ USE THIS
```

---

## 📦 Dataset

<details>
<summary><b>🇧🇷 [PT] Detalhes do Dataset</b></summary>

O dataset utilizado é o **Fire & Smoke Merged**, resultado da fusão de dois conjuntos públicos disponíveis no Roboflow:

- **Fire and Smoke Industrial** (FireSmokeHuman) — 65k imagens
- **D-Fire** — 20.3k imagens

A fusão amplia tanto o volume quanto a diversidade de cenários: diferentes ambientes, condições de iluminação, escalas de objeto e ângulos de captura.

| Split | Imagens |
|:---:|:---:|
| Treino | 59.529 |
| Validação | 16.847 |
| Teste | 8.910 |
| **Total** | **85.286** |

**Classes:** `fire` (fogo) · `smoke` (fumaça)

**Desbalanceamento identificado:**

| Classe | Anotações |
|:---:|:---:|
| Fire | 102.194 |
| Smoke | 40.768 |
| Razão | ~2.5x mais fogo que fumaça |

Este desbalanceamento é a causa raiz do gap de desempenho entre as classes e motivou diretamente as estratégias dos Treinos 3 e 4.

</details>

<details>
<summary><b>🇺🇸 [EN] Dataset Details</b></summary>

The dataset used is **Fire & Smoke Merged**, the result of combining two public datasets available on Roboflow:

- **Fire and Smoke Industrial** (FireSmokeHuman) — 65k images
- **D-Fire** — 20.3k images

The merge increases both volume and scenario diversity: different environments, lighting conditions, object scales, and capture angles.

| Split | Images |
|:---:|:---:|
| Train | 59,529 |
| Validation | 16,847 |
| Test | 8,910 |
| **Total** | **85,286** |

**Classes:** `fire` · `smoke`

**Identified class imbalance:**

| Class | Annotations |
|:---:|:---:|
| Fire | 102,194 |
| Smoke | 40,768 |
| Ratio | ~2.5× more fire than smoke |

This imbalance is the root cause of the performance gap between classes and directly motivated the strategies in Trainings 3 and 4.

</details>

---

## 🏋️ Training Pipeline / Pipeline de Treinamento

<details open>
<summary><b>Training 1 — Baseline (YOLOv8n · 20 epochs) / Treino 1 — Baseline</b></summary>

**[PT]** Ponto de partida intencional. Antes de otimizar qualquer coisa, é necessário saber de onde se está partindo. O YOLOv8n (nano) foi escolhido como referência por ser a variante mais leve da família.

**[EN]** Intentional starting point. Before optimizing anything, you need to know where you're starting from. YOLOv8n (nano) was chosen as the reference for being the lightest variant in the family.

| Parameter | Value |
|:---|:---:|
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

**Results / Resultados:**

| Metric | Value |
|:---|:---:|
| Precision | 0.7255 |
| Recall | 0.6350 |
| F1-Score | 0.6772 |
| mAP@0.5 | 0.7179 |
| mAP@0.5:0.95 | 0.4254 |

**Key findings / Principais achados:**
- 🔴 Smoke recall at 0.610 — 38% of smoke events missed as background
- 🔴 All metric curves still ascending at epoch 20 — model had not converged
- 🟢 No overfitting: train and val loss curves descended together
- 🟢 Fire/smoke confusion minimal (1%) — classes are well-differentiated

</details>

<details>
<summary><b>Training 2 — Optimized (YOLOv8s · 50 epochs) / Treino 2 — Otimizado</b></summary>

**[PT]** Com o baseline estabelecido, foram aplicadas melhorias em quatro frentes simultâneas: maior capacidade de arquitetura (nano → small), mais épocas de convergência, troca do otimizador e enriquecimento do pipeline de augmentation.

**[EN]** With the baseline established, improvements were applied on four simultaneous fronts: increased architecture capacity (nano → small), more convergence epochs, optimizer swap, and enriched augmentation pipeline.

| Parameter | Value |
|:---|:---:|
| Architecture | YOLOv8s (small) |
| Epochs | 50 |
| Optimizer | AdamW + cosine scheduler |
| Augmentation | mosaic, flip, HSV, scale variations |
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

**Results vs v1 / Resultados vs v1:**

| Metric | v1 | v2 | Δ |
|:---|:---:|:---:|:---:|
| Precision | 0.7255 | 0.7362 | +0.011 |
| Recall | 0.6350 | 0.6521 | +0.017 |
| F1-Score | 0.6772 | 0.6917 | +0.015 |
| mAP@0.5 | 0.7179 | 0.7391 | **+0.021** |
| mAP@0.5:0.95 | 0.4254 | 0.4386 | +0.013 |

**Key findings / Principais achados:**
- 🟢 Consistent improvement across all metrics — changes reinforced each other
- 🟢 Smoke false negatives reduced from 38% to 36%
- 🔴 Structural gap persists — smoke still loses 1 in 3 real events

</details>

<details>
<summary><b>Training 3 — Class Balancing (YOLOv8s · 30 epochs) / Treino 3 — Balanceamento</b></summary>

**[PT]** Hipótese testada: penalizar mais os erros na classe `smoke` durante o treinamento melhoraria sua detecção. Resultado: a hipótese não se confirmou na escala testada.

**[EN]** Hypothesis tested: penalizing `smoke` class errors more heavily during training would improve its detection. Result: the hypothesis was not confirmed at the scale tested.

| Parameter | Value |
|:---|:---:|
| Architecture | YOLOv8s |
| Epochs | 30 |
| Optimizer | AdamW + cosine |
| `cls_pw` | **0.5** — extra penalty on smoke errors |

**Results / Resultados:**

| Metric | v2 | v3 | Δ |
|:---|:---:|:---:|:---:|
| Precision | 0.7362 | 0.7227 | **−0.014** ❌ |
| Recall | 0.6521 | 0.6386 | **−0.014** ❌ |
| mAP@0.5 | 0.7391 | 0.7218 | **−0.017** ❌ |

**Key findings / Principais achados:**
- 🔴 `cls_pw=0.5` destabilized initial gradient — val cls_loss started at ~3.4
- 🔴 Smoke detection did **not** improve; fire detection also worsened
- 🟡 Valuable negative result: the strategy to tackle imbalance matters as much as the decision to tackle it
- 🟡 Conclusion: class-weight balancing via `cls_pw` at this scale is counterproductive

</details>

<details>
<summary><b>Training 4 — Focal Loss (YOLOv8s · 50 epochs) ✅ FINAL MODEL / Treino 4 — Modelo Final</b></summary>

**[PT]** Em vez de alterar o peso por classe (`cls_pw`), o Treino 4 aumenta o peso global da função de perda de classificação (`cls=1.5`), forçando o modelo a focar nos exemplos difíceis de **ambas** as classes de forma equilibrada. Efeito equivalente ao da Focal Loss.

**[EN]** Instead of altering per-class weight (`cls_pw`), Training 4 increases the global weight of the classification loss function (`cls=1.5`), forcing the model to focus on hard examples from **both** classes in a balanced way — equivalent to the Focal Loss effect.

| Parameter | Value |
|:---|:---:|
| Architecture | YOLOv8s |
| Epochs | 50 |
| Optimizer | AdamW + cosine |
| `cls` | **1.5** — global focus on hard examples |
| Optimal threshold | **0.206** (from F1-Curve analysis) |

```python
model_v4 = YOLO("yolov8s.pt")
model_v4.train(
    data="data.yaml",
    epochs=50,
    imgsz=640,
    batch=16,
    optimizer="AdamW",
    cos_lr=True,
    cls=1.5,       # ← key parameter
)
```

**Results — Full Comparison / Resultados — Comparativo Completo:**

| Metric | v1 | v2 | v3 | **v4** |
|:---|:---:|:---:|:---:|:---:|
| Precision | 0.7255 | 0.7362 | 0.7227 | **0.7440** ✅ |
| Recall | 0.6350 | 0.6521 | 0.6386 | **0.6610** ✅ |
| F1-Score | 0.6772 | 0.6917 | 0.6781 | **0.7001** ✅ |
| mAP@0.5 | 0.7179 | 0.7391 | 0.7218 | **0.7450** ✅ |
| mAP@0.5:0.95 | 0.4254 | 0.4386 | 0.4235 | **0.4386** ✅ |

**Per-class results / Resultados por classe:**

| Class | v1 | v2 | v3 | v4 |
|:---|:---:|:---:|:---:|:---:|
| Fire detected | 0.74 | 0.77 | 0.75 | **0.77** |
| Smoke detected | 0.61 | 0.63 | 0.62 | **0.64** |
| Fire → background (FN) | 0.26 | 0.23 | 0.25 | **0.23** |
| Smoke → background (FN) | 0.38 | 0.36 | 0.38 | **0.35** |

**Key findings / Principais achados:**
- 🟢 **First model in the series to break the F1=0.70 barrier**
- 🟢 Best smoke recall in the series (0.640)
- 🟢 Smooth, stable learning curves — no overfitting
- 🟢 Convergence stabilizes around epoch 20; marginal continuous gains to epoch 50
- 🟢 Inference time: **~8ms/frame** → viable for real-time embedded deployment

</details>

---

## 🔬 Key Analysis / Análises Principais

### 🔥 Fire vs Smoke — The Structural Gap

<details>
<summary><b>🇧🇷 [PT]</b></summary>

Em todos os 4 treinos, `fire` supera `smoke` de forma consistente:

| Metric | Gap médio (fire − smoke) |
|:---|:---:|
| mAP@0.5 | ~13 pontos percentuais |
| Recall | ~12 pontos percentuais |
| Precisão | ~0.001 (praticamente empatados) |

**Conclusão:** o problema é exclusivamente de **cobertura**, não de discriminação. O modelo sabe distinguir fire de smoke (confusão <1% na matriz), mas não encontra os eventos de fumaça — especialmente em baixa densidade, com sinal visual ambíguo.

**Causa raiz:** o desbalanceamento 2.5:1 no dataset (102.194 anotações de fire vs 40.768 de smoke) é um problema de **dados**, não de arquitetura ou hiperparâmetros.

</details>

<details>
<summary><b>🇺🇸 [EN]</b></summary>

Across all 4 trainings, `fire` consistently outperforms `smoke`:

| Metric | Average gap (fire − smoke) |
|:---|:---:|
| mAP@0.5 | ~13 percentage points |
| Recall | ~12 percentage points |
| Precision | ~0.001 (virtually tied) |

**Conclusion:** the problem is exclusively one of **coverage**, not discrimination. The model knows how to distinguish fire from smoke (< 1% confusion in the matrix), but it fails to find smoke events — especially at low density, with ambiguous visual signals.

**Root cause:** the 2.5:1 imbalance in the dataset (102,194 fire annotations vs 40,768 smoke) is a **data** problem, not an architecture or hyperparameter problem.

</details>

---

### ⚙️ Design Decisions / Decisões de Design

<details>
<summary><b>Error tolerance / Tolerância ao erro</b></summary>

**[PT]** Em segurança industrial, os erros são assimétricos:

- **Falso negativo** (incêndio não detectado) → risco de vida, danos catastróficos. **Custo altíssimo.**
- **Falso positivo** (alarme falso) → parada de produção, desgaste operacional. **Custo controlável.**

**→ Recall deve ser maximizado, mesmo que isso implique redução de Precisão.**

**[EN]** In industrial safety, errors are asymmetric:

- **False negative** (undetected fire) → risk to human life, catastrophic damage. **Extremely high cost.**
- **False positive** (false alarm) → production stoppage, operational wear. **Manageable cost.**

**→ Recall must be maximized, even if that implies reduced Precision.**

**Recommended production thresholds / Critérios mínimos para produção:**

| Metric | Min. threshold |
|:---|:---:|
| Recall — fire | 0.85 |
| Recall — smoke | 0.80 |
| Precision | 0.70 |
| F1-Score | 0.75 |

> ⚠️ v4 currently meets these criteria only for fire in good lighting conditions.

</details>

<details>
<summary><b>Handling false positives / Lidando com falsos positivos</b></summary>

**Three complementary strategies / Três estratégias complementares:**

**1. Temporal filtering (most effective for AMR) / Filtragem temporal:**
- Require detection in **N consecutive frames** before triggering the alert
- At ~10 FPS, requiring 3 consecutive frames adds only **0.3s of latency**
- Eliminates most false positives from reflections and instantaneous vapors

**2. Per-class thresholds / Thresholds diferenciados por classe:**
- Based on v4 F1-Curve analysis (optimal threshold = 0.206)
- `fire`: conf ≥ 0.20 (more sensitive — higher risk)
- `smoke`: conf ≥ 0.18 (even more sensitive — early signal)

**3. Exclusion zones / Zonas de exclusão:**
- Map regions of the environment where vapors and reflections are frequent
- Apply higher thresholds in known high-noise areas

</details>

<details>
<summary><b>Model validation / Validação do modelo</b></summary>

**[PT]** Três camadas de validação foram aplicadas:

1. **Separação rigorosa de dados** — treino/validação/teste definidos antes do treinamento
2. **Conjunto de teste independente** (8.910 imagens) — o modelo nunca viu essas imagens em nenhuma etapa anterior
3. **Comparação entre 4 arquiteturas** — validação cruzada de estratégias, evita viés de otimizar apenas um modelo

**Limitação principal:** o dataset é público e de uso geral — não contém imagens capturadas pelo AMR no ambiente real da Ericsson. A validação definitiva exige imagens do próprio robô em operação no ambiente de deploy.

**[EN]** Three validation layers were applied:

1. **Strict data separation** — train/val/test splits defined before training
2. **Independent test set** (8,910 images) — the model never saw these images in any previous stage
3. **Comparison across 4 architectures** — cross-validation of strategies, avoiding the bias of optimizing a single model

**Main limitation:** the dataset is public and general-purpose — it does not contain images captured by the AMR in Ericsson's real environment. Definitive validation requires images from the robot itself operating in the deployment environment.

</details>

---

## 🚀 Quick Start / Início Rápido

### Using the final model / Usando o modelo final (v4)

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

### Reproducing from scratch / Reproduzindo do zero (Kaggle)

1. Configure secrets in Kaggle / Configure os secrets no Kaggle:
   - `HF_TOKEN` — your HuggingFace token
   - `ROBOFLOW_KEY` — your Roboflow API key

2. Open the notebook / Abra o notebook:
   `Ericsson-Project-Grupo-04-FireFighters.ipynb`

3. Run all cells in order / Execute todas as células em ordem — training v1 → v4 will run sequentially

4. All artifacts are automatically saved to HuggingFace / Todos os artefatos são salvos automaticamente no HuggingFace

### Environment / Ambiente

| Item | Detail |
|:---|:---|
| Platform | Kaggle Notebooks |
| GPU | Tesla T4 (15GB VRAM) |
| Python | 3.12 |
| Framework | Ultralytics YOLOv8 |
| Dataset | Fire & Smoke Merged — Roboflow (85,286 images) |

---

## 🗺️ Production Roadmap / Roadmap para Produção

<details>
<summary><b>🇧🇷 [PT] Status de Viabilidade</b></summary>

| Critério | Status | Observação |
|:---|:---:|:---|
| Velocidade de inferência | ✅ Aprovado | ~8ms/frame — viável para tempo real |
| Recall de fire | ⚠️ Parcial | 0.750 — abaixo do mínimo recomendado (0.85) |
| Recall de smoke | ❌ Reprovado | 0.640 — significativamente abaixo do mínimo |
| Generalização | ⚠️ Parcial | Testado em dataset geral, não no ambiente real |
| Hardware embarcado | ✅ Aprovado | YOLOv8s compatível com GPUs embarcadas (Jetson, etc.) |
| Integração com AMR | 🔄 Pendente | Requer desenvolvimento de interface de alertas |

**O modelo v4 está pronto para Fase 1 de monitoramento passivo** — operação no AMR com alertas revisados por operador humano. Não está pronto para autonomia total sem supervisão.

</details>

<details>
<summary><b>🇺🇸 [EN] Feasibility Status</b></summary>

| Criterion | Status | Note |
|:---|:---:|:---|
| Inference speed | ✅ Approved | ~8ms/frame — real-time viable |
| Fire recall | ⚠️ Partial | 0.750 — below recommended minimum (0.85) |
| Smoke recall | ❌ Failed | 0.640 — significantly below minimum |
| Generalization | ⚠️ Partial | Tested on general dataset, not on real environment |
| Embedded hardware | ✅ Approved | YOLOv8s compatible with embedded GPUs (Jetson, etc.) |
| AMR integration | 🔄 Pending | Alert interface development required |

**The v4 model is ready for Phase 1 passive monitoring** — operation on the AMR with alerts reviewed by a human operator. It is not ready for full autonomy without supervision.

</details>

### Phases / Fases

```
Phase 1 — Immediate / Fase 1 — Imediato
  └── Deploy v4 in passive mode on real AMR
  └── Collect real environment images for specific dataset
  └── Define final threshold based on on-site tests

Phase 2 — Short term / Fase 2 — Curto prazo
  └── Retrain with hybrid dataset (general + AMR images)
  └── Implement temporal N-frame filtering
  └── Integrate with existing installation alert system

Phase 3 — Medium term / Fase 3 — Médio prazo
  └── Formal validation with Ericsson security team
  └── Certification for critical environments
  └── Continuous monitoring + periodic retraining with new data
```

---

## 💡 Key Learnings / Principais Aprendizados

<details>
<summary><b>🇧🇷 [PT]</b></summary>

> **YOLO é a ferramenta, não a solução.** O diferencial esteve nas decisões de design: qual otimizador, quantas épocas, como tratar o desbalanceamento entre classes, onde calibrar o threshold de confiança e, sobretudo, como interpretar os erros do modelo para orientar a próxima iteração.

- **Smoke é mais difícil que fire.** O desbalanceamento 2.5:1 no dataset e a natureza visual da fumaça (difusa, translúcida) tornam sua detecção estruturalmente mais complexa.

- **Recall é a métrica que importa.** Em segurança industrial, não detectar um incêndio real é sempre pior do que gerar um alarme falso.

- **Dados reais do ambiente de deploy são insubstituíveis.** Nenhuma estratégia de treinamento substitui a coleta de imagens do próprio robô em operação no ambiente real.

- **Um experimento que falha é valioso.** O Treino 3 demonstrou que `cls_pw=0.5` é contraproducente — um resultado negativo claro que reorientou a estratégia para o modelo final.

</details>

<details>
<summary><b>🇺🇸 [EN]</b></summary>

> **YOLO is the tool, not the solution.** The differentiator lay in design decisions: which optimizer, how many epochs, how to handle class imbalance, where to calibrate the confidence threshold, and most importantly, how to interpret model errors to guide the next iteration.

- **Smoke is harder than fire.** The 2.5:1 dataset imbalance and the visual nature of smoke (diffuse, translucent) make its detection structurally more complex.

- **Recall is the metric that matters.** In industrial safety, failing to detect a real fire is always worse than generating a false alarm.

- **Real deployment environment data is irreplaceable.** No training strategy substitutes for collecting images from the robot itself operating in the real environment.

- **A failing experiment is valuable.** Training 3 demonstrated that `cls_pw=0.5` is counterproductive — a clear negative result that redirected strategy toward the final model.

</details>

---

## 👥 Team / Equipe — FireFighter

| # | Name |
|:---:|:---|
| 1 | André Yamane |
| 2 | Carlos Alexandre |
| 3 | Carlos Henrique Carneiro |
| 4 | Daniel Teixeira Cintori |
| 5 | Julio César de Souza |
| 6 | Marco Aurélio Costa da Silva |
| 7 | Marcos Takashi Muniz |
| 8 | Victor Hugo Vieira Tavares |

---

## 🏛️ Institutional Context / Contexto Institucional

<div align="center">

Challenge proposed by / Desafio proposto pelo **Ericsson Innovation Lab**

In partnership with / Em parceria com **Facens · Softex · Ministério de Ciência, Tecnologia e Inovação do Brasil (MCTI)**

**Facens — Faculdade de Engenharia de Sorocaba**

*Ciência de Dados & IA Aplicada — 2026*

</div>

---

## 📎 Resources / Recursos

| Resource | Link |
|:---|:---|
| 🤗 Model weights (HuggingFace) | [marco1988/ericsson-fire-detection](https://huggingface.co/marco1988/ericsson-fire-detection) |
| 📦 Dataset (Roboflow) | Fire & Smoke Merged — Fire and Smoke Industrial + D-Fire |
| 📓 Notebook | `Ericsson-Project-Grupo-04-FireFighters.ipynb` |
| 📄 Technical Report | `Relatório-Técnico-Grupo-04-FireFighter.pdf` |
| 🏗️ Framework | [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics) |

---

<div align="center">

*Built with 🔥 by Grupo FireFighter · Ericsson Innovation Lab Challenge 2 · 2026*

</div>
