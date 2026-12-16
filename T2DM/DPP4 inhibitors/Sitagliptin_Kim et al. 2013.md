
# **Sitagliptin – Kim et al. (2013)**

**Drug class:** DPP-4 inhibitor

**Model type:** PopPK model reconstruction

**Patient population:** 12 healthy male volunteers

**Model implementation:** R (mrgsolve), NONMEM

## **Original Publication**

```
Kim BH, Kim SE, Kang D, Lim KS, Kim JR, Jang IJ, Shin SG, Yoon SH, Cho JY, Yu KS.
Pharmacokinetic–pharmacodynamic modelling of biomarker response to sitagliptin in healthy volunteers.
Basic Clin Pharmacol Toxicol. 2013;113(2):113–125.
DOI: [10.1111/bcpt.12068](https://doi.org/10.1111/bcpt.12068)
```

## **Citation**

If you use this model or its simulation outputs in academic or research work, please cite both the original publication and the IndiPHARM model repository.

### **IndiPHARM Model Repository**

```
Xie, M. H., Lacroix, M., Rodda, R., Lyashchenko, A. K., & Cremers, S. (2026).
*PopulationPKModels-datahub (IndiPHARM)* (Version 0.1.0) [Computer software].
[GitHub Repository](https://github.com/IndiPHARM-CPTL/PopulationPKModels-datahub)
```

## **Study Population**

| Baseline Characteristics | Value |
|---|---|
| Patient population | Healthy male volunteers |
| Sample size for PK analysis | 12 |
| Male | 12 (100%) |
| Age (years), mean ± SD | 25.3 ± 2.7 |
| Body weight (kg), mean ± SD | 68.9 ± 8.1 |
| Height (cm), mean ± SD | 173.4 ± 4.4 |
| Dose levels | 25, 50, and 100 mg |
| Administration route | Oral |

### **Study Characteristics**

| Study | Population | Sample Size | Model |
|---|---|---:|---|
| Study 1 | Healthy male volunteers taking sitagliptin | 12 | PK and PD |
| Study 2 | Healthy male volunteers on placebo | 20 | PD only |

## **Structural Model**

- Two-compartment model with first-order absorption and elimination.

```mermaid
flowchart LR
    A["Absorption compartment"] -->|Ka| B["Central compartment"]
    B -->|"Q/V2"| C["Peripheral compartment"]
    C -->|"Q/V3"| B
    B -->|"CL/V2"| D["Elimination"]
```

## **Model Equations**
```math
\frac{dA_{GUT}}{dt}
=
-K_aA_{GUT}
```

```math
\frac{dA_{CENT}}{dt}
=
K_aA_{GUT}
-
\frac{CL}{V_2}A_{CENT}
-
\frac{Q}{V_2}A_{CENT}
+
\frac{Q}{V_3}A_{PERIPH}
```

```math
\frac{dA_{PERIPH}}{dt}
=
\frac{Q}{V_2}A_{CENT}
-
\frac{Q}{V_3}A_{PERIPH}
```

```math
C_p
=
\frac{1000A_{CENT}}{V_2}
```

## **Population PK Parameters**

| Parameter | Description | Estimate | Unit | RSE (%) | Bootstrap Median (95% CI) |
|---|---|---:|---|---:|---|
| KA | Absorption rate constant | 1.56 | h⁻¹ | 23.01 | 1.64 (1.09–2.47) |
| CL/F | Apparent clearance | 39.5 | L/h | 5.62 | 39.1 (36.2–42.6) |
| Q/F | Apparent intercompartmental clearance | 11.1 | L/h | 9.01 | 11.1 (9.67–13.06) |
| V2/F | Apparent central volume of distribution | 269 | L | 5.76 | 266 (249–285) |
| V3/F | Apparent peripheral volume of distribution | 102 | L | 7.70 | 101 (91.2–113) |

## **Covariates**

None. 

```math
(CL/F)_i
=
39.5e^{\eta_{CL,i}}
```

```math
(Q/F)_i
=
11.1e^{\eta_{Q,i}}
```

```math
(V_2/F)_i
=
269e^{\eta_{V2,i}}
```

```math
K_{a,i}
=
1.56e^{\eta_{KA,i}}
```

```math
(V_3/F)_i=102
```

```math
P_i=P_{TV}e^{\eta_i}
```

```math
CV(\%)
=
100\sqrt{e^{\omega^2}-1}
```

```math
\omega^2
=
\ln\left(1+\left(\frac{CV}{100}\right)^2\right)
```

| Parameter | IIV (CV%) | Variance (ω²) | RSE (%) |
|---|---:|---:|---:|
| CL/F | 19.3 | 0.037 | 32.69 |
| Q/F | 24.0 | 0.056 | 73.84 |
| V2/F | 19.0 | 0.035 | 56.66 |
| KA | 77.7 | 0.47 | 19.17 |
| V3/F | — | — | — |

| Random Effects | Covariance | RSE (%) | Bootstrap Median (95% CI) |
|---|---:|---:|---|
| ETA_CL and ETA_V2 | 0.032 | 33.86 | 0.033 (0.018–0.050) |

```math
\rho_{CL,V2}
=
\frac{0.032}
{\sqrt{0.03657\times0.03546}}
\approx0.889
```

```math
\Omega=
\begin{bmatrix}
0.037 & 0 & 0.032 & 0\\
0 & 0.056 & 0 & 0\\
0.032 & 0 & 0.035 & 0\\
0 & 0 & 0 & 0.47
\end{bmatrix}
```

## **RUV**

```math
C_{obs,ij}
=
C_{pred,ij}(1+\epsilon_{PROP,ij})
```

| Parameter | Estimate | RSE (%) | Bootstrap Median (95% CI) |
|---|---:|---:|---|
| Proportional residual error (CV%) | 28.6 | 4.51 | 28.3 (26.2–30.4) |

```math
SD_{PROP}
=
\frac{28.6}{100}
=
0.286
```

```math
\sigma^2_{PROP}
=
0.286^2
=
0.081796
```

```math
\epsilon_{PROP}\sim N(0,0.081796)
```

| Residual Error | SD | Variance (σ²) |
|---|---:|---:|
| Proportional | 0.29 | 0.082 |

## **NONMEM Code**

```
$PROBLEM SITAGLIPTIN POPPK MODE

$INPUT ID TIME AMT DV EVID MDV CMT RATE

$DATA sitagliptin_kim_nonmem.csv IGNORE=@

$SUBROUTINES ADVAN4 TRANS4

$PK
TVCL = THETA(1)
TVQ  = THETA(2)
TVV2 = THETA(3)
TVV3 = THETA(4)
TVKA = THETA(5)

CL = TVCL*EXP(ETA(1))
Q = TVQ*EXP(ETA(2))
V2 = TVV2*EXP(ETA(3))
V3 = TVV3
KA = TVKA*EXP(ETA(4))
S2 = V2/1000

$ERROR

IPRED = F
Y = IPRED*(1+EPS(1))
IRES = DV-IPRED

$THETA

(0,39.5)       ; CL/F (L/h)
(0,11.1)       ; Q/F (L/h)
(0,269)        ; V2/F (L)
(0,102)        ; V3/F (L)
(0,1.56)       ; KA (1/h)

$OMEGA BLOCK(4)

0.037
0       0.056
0.032   0       0.035
0       0       0       0.47

$SIGMA

0.081796       ; Proportional residual variance

$SIMULATION (123456) ONLYSIM

$TABLE ID TIME AMT DV EVID MDV CMT
IPRED IRES KA CL Q V2 V3
NOPRINT ONEHEADER NOAPPEND
FILE=sitagliptin_kim_tab.csv
```

## **R Code**

```r
library(mrgsolve)
library(dplyr)
library(ggplot2)

sitagliptin_pk <- '
$PROB
- Sitagliptin PopPK model

$PARAM @annotated

CL : 39.5 : Apparent clearance (L/h)
Q  : 11.1 : Apparent intercompartmental clearance (L/h)
V2 : 269  : Apparent central volume of distribution (L)
V3 : 102  : Apparent peripheral volume of distribution (L)
KA : 1.56 : Absorption rate constant (1/h)

$CMT @annotated

GUT    : Dosing/absorption compartment (mg)
CENT   : Central compartment (mg)
PERIPH : Peripheral compartment (mg)

$OMEGA @block @labels ETA_CL ETA_Q ETA_V2 ETA_KA

0.037
0       0.056
0.032   0       0.035
0       0       0       0.47

$SIGMA @labels EPS_PROP

0.0818

$MAIN
double CLi = CL*exp(ETA_CL);
double Qi = Q*exp(ETA_Q);
double V2i = V2*exp(ETA_V2);
double V3i = V3;
double KAi = KA*exp(ETA_KA);

$ODE

dxdt_GUT = -KAi*GUT;
dxdt_CENT = KAi*GUT
            - (CLi/V2i)*CENT
            - (Qi/V2i)*CENT
            + (Qi/V3i)*PERIPH;
dxdt_PERIPH = (Qi/V2i)*CENT
              - (Qi/V3i)*PERIPH;

$TABLE
capture CP_ngmL = 1000.0*CENT/V2i;
capture IPRED = CP_ngmL;
capture DV = IPRED*(1.0 + EPS_PROP);

$CAPTURE
CLi Qi V2i V3i KAi

'
mod <- mcode("sitagliptin_kim_pk", sitagliptin_pk)
```

## **Note**

Updated 12/16/2026, by Merilyn.
