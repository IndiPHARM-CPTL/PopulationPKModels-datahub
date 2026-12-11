# **Metformin – Nikolaidis et al. (2026)**

**Drug class:** Biguanide | Metformin IR

**Model type:** PopPK model with exercise-associated covariates

**Patient population:** Healthy male volunteers (n = 9)

## **Original Publication**

```
Nikolaidis S, Kosmidis I, Papadopoulos S, Lioupi A, Gandanidou M, Gika H, Dokoumetzidis A, Theodoridis G, Mougios V. Effect of high-intensity interval exercise on metformin pharmacokinetics in healthy men, assessed through a population pharmacokinetic model. Br J Pharmacol. 2026;183(3):438–452. DOI: [10.1111/bph.70208](https://doi.org/10.1111/bph.70208)
```

## **Citation**

If you use this model or its simulation outputs in academic or research work, please cite both the original publication and the IndiPHARM model repository.

### **IndiPHARM Model Repository**

```
Xie, M. H., Lacroix, M., Rodda, R., Lyashchenko, A. K., & Cremers, S. (2026). *PopulationPKModels-datahub (IndiPHARM)* (Version 0.1.0) [Computer software]. [GitHub Repository](https://github.com/IndiPHARM-CPTL/PopulationPKModels-datahub)
```

## **Study Population**

| Baseline Characteristics | Median (range) |
|---|---:|
| Sample size | 9 |
| Male (%) | 100 |
| Age (years) | 31 (22–40) |
| Body weight (kg) | 86.9 (71.2–102.0) |
| Height (m) | 1.78 (1.68–1.88) |
| BMI (kg/m²) | 27.1 (21.0–35.3) |
| Body surface area (m²) | 2.03 (1.89–2.19) |
| VO2max (mL/kg/min) | 45.9 (32.9–58.0) |
| Maximum heart rate (bpm) | 190 (186–200) |

## **Study Design**

The study evaluated PK of metformin with a single oral dose of 1000 mg IR metformin under three experimental conditions. Each participant completed three 24-hour sessions.

| Session | Metformin Dose | Exercise Start | Exercise Duration |
|---|---:|---|---|
| Reference | 1000 mg | No exercise | — |
| Session A | 1000 mg | 0.75 h after administration | 66 min |
| Session B | 1000 mg | 4.65 h after administration | 66 min |

High-intensity interval exercise (HIIE) was evaluated as a categorical covariate associated with inter-occasion variability in metformin PK.

## **Structural Model**

- One-compartment model with first-order absorption and linear elimination.

## **Model Diagram**

```mermaid
flowchart LR
    A[Absorption compartment] -->|Ka| B["Central compartment (V/F)"]
    B -->|CL/V| C["Elimination (CL/F)"]

    EXA([Exercise session A]) -.-> B
    EXA -.-> C
    EXB([Exercise session B]) -.-> C

    classDef compartment fill:#F5D5B8,stroke:#B67A48,color:#000
    classDef covariate fill:#C5E5ED,stroke:#438B9E,color:#000
    classDef parameter fill:#F0F0F0,stroke:#777,color:#000

    class A,B compartment
    class EXA,EXB covariate
    class C parameter
```

**Figure.** Schematic representation of the metformin population pharmacokinetic model adapted from Nikolaidis et al. (2026). 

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
\frac{CL}{V}A_{CENT}
```

```math
C_p=\frac{A_{CENT}}{V}
```

```math
C_p=\frac{1000\times A_{CENT}}{V}
```

```math
K_e=\frac{CL/F}{V/F}
```

## **Population PK Parameters**

| Parameter | Description | Estimate | Unit | RSE (%) |
|---|---|---:|---|---:|
| KA | Absorption rate constant | 0.35 | h⁻¹ | 16.79 |
| CL/F | Apparent clearance | 83.6 | L/h | 7.2 |
| V/F | Apparent volume of distribution | 168.8 | L | 16.9 |
| BETA_V_EXA | Exercise session A effect on V/F | -0.37 | — | 31.92 |
| BETA_CL_EXA | Exercise session A effect on CL/F | -0.29 | — | 21.14 |
| BETA_CL_EXB | Exercise session B effect on CL/F | -0.19 | — | 32.04 |

### **Bootstrap Results**

| Parameter | Final Estimate | Bootstrap Median | Bootstrap 95% CI |
|---|---:|---:|---|
| KA | 0.35 | 0.36 | 0.34–0.41 |
| CL/F | 83.6 | 83.5 | 83.0–83.8 |
| V/F | 168.8 | 175.7 | 162.0–195.4 |
| BETA_V_EXA | -0.37 | -0.36 | -0.40 to -0.33 |
| BETA_CL_EXA | -0.29 | -0.28 | -0.29 to -0.28 |
| BETA_CL_EXB | -0.19 | -0.18 | -0.19 to -0.17 |

### **Body Weight-Normalized PK Parameters**

| Parameter | Final Model Estimate | Normalized to 70 kg |
|---|---:|---:|
| V/F (L) | 168.8 | 136.0 |
| CL/F (L/h) | 83.6 | 71.1 |

```math
(V/F)_{70}
=
168.8
\times
\left(\frac{70}{86.9}\right)
```

```math
(CL/F)_{70}
=
83.6
\times
\left(\frac{70}{86.9}\right)^{0.75}
```

## **Covariates**

| Covariate | Associated PK Parameter | Relationship |
|---|---|---|
| Exercise session A | CL/F | Exponential |
| Exercise session A | V/F | Exponential |
| Exercise session B | CL/F | Exponential |


### **Exercise Session Coding**

| SESSION | EX_A | EX_B | Description |
|---|---:|---:|---|
| 1 | 0 | 0 | Control, no exercise |
| 2 | 1 | 0 | Exercise 0.75 h after administration |
| 3 | 0 | 1 | Exercise 4.65 h after administration |

```math
K_{a,ik}
=
0.35
\times
e^{\eta_{KA,i}+\kappa_{KA,ik}}
```

```math
(CL/F)_{ik}
=
83.6
\times
e^{-0.29EX_A-0.19EX_B+\eta_{CL,i}+\kappa_{CL,ik}}
```

```math
(V/F)_{ik}
=
168.8
\times
e^{-0.37EX_A+\eta_{V,i}+\kappa_{V,ik}}
```

```math
\%\Delta P
=
100\times(e^\beta-1)
```

| Covariate | PK Parameter | Beta | Relative Multiplier | Change (%) |
|---|---|---:|---:|---:|
| Session A | V/F | -0.37 | 0.691 | -30.9 |
| Session A | CL/F | -0.29 | 0.748 | -25.2 |
| Session B | CL/F | -0.19 | 0.827 | -17.3 |

### **PK Parameters by Exercise Session**

| Parameter | Reference | Session A | Session B |
|---|---:|---:|---:|
| KA (h⁻¹) | 0.35 | 0.35 | 0.35 |
| CL/F (L/h) | 83.60 | 62.55 | 69.13 |
| V/F (L) | 168.80 | 116.60 | 168.80 |

## **IIV**

```math
\omega^2=SD^2
```

```math
CV(\%)=
100\times\sqrt{e^{\omega^2}-1}
```

| Parameter | Reported SD (ω) | Variance (ω²) | Derived CV (%) | RSE (%) | Shrinkage (%) |
|---|---:|---:|---:|---:|---:|
| KA | 0.48 | 0.2304 | 50.9 | 30.36 | 48.6 |
| V/F | 0.35 | 0.1225 | 36.1 | 44.83 | 11.7 |
| CL/F | 0.19 | 0.0361 | 19.2 | 26.99 | 3.1 |


### **Correlation between PK Parameters**

| Correlated Parameters | Correlation Coefficient |
|---|---:|
| ETA_KA and ETA_V | 0.76 |

```math
\mathrm{Cov}(\eta_{KA},\eta_V)
=
\rho_{KA,V}
\times
\omega_{KA}
\times
\omega_V
```

```math
\mathrm{Cov}(\eta_{KA},\eta_V)
=
0.76
\times
0.48
\times
0.35
=
0.12768
```

```math
\Omega_{IIV}
=
\begin{bmatrix}
0.2304 & 0.12768 & 0 \\
0.12768 & 0.1225 & 0 \\
0 & 0 & 0.0361
\end{bmatrix}
```

## **IOV**

```math
\gamma^2=SD^2
```

| Parameter | Reported SD (γ) | Variance (γ²) | Derived CV (%) | RSE (%) |
|---|---:|---:|---:|---:|
| KA | 0.11 | 0.0121 | 11.0 | 42.14 |
| V/F | 0.22 | 0.0484 | 22.3 | 32.57 |
| CL/F | 0.11 | 0.0121 | 11.0 | 23.40 |


```math
\Omega_{IOV}
=
\begin{bmatrix}
0.0121 & 0 & 0 \\
0 & 0.0484 & 0 \\
0 & 0 & 0.0121
\end{bmatrix}
```

## **RUV**

```math
C_{obs,ij}
=
C_{pred,ij}\times e^{\epsilon_{ij}}
```

```math
\epsilon_{ij}
\sim
N(0,\sigma^2)
```

| Parameter | Estimate | RSE (%) |
|---|---:|---:|
| Exponential residual error SD | 0.281 | 3.748 |
| Exponential residual error variance | 0.078961 | — |

```math
\sigma^2
=
0.281^2
=
0.078961
```


## **NONMEM Code**

```
$PROBLEM NIKOLAIDIS METFORMIN POPPK MODEL 

$INPUT ID TIME AMT DV EVID MDV CMT RATE SESSION OCC

$DATA metformin_nikolaidis_nonmem.csv IGNORE=@

$SUBROUTINES ADVAN2 TRANS2

$PK

TVKA = THETA(1)
TVCL = THETA(2)
TVV  = THETA(3)
BCL_A = THETA(4)
BV_A  = THETA(5)
BCL_B = THETA(6)

EXA = 0
EXB = 0

IF (SESSION.EQ.2) EXA = 1
IF (SESSION.EQ.3) EXB = 1

IOVKA = ETA(4)
IOVV  = ETA(5)
IOVCL = ETA(6)

IF (OCC.EQ.2) THEN
 IOVKA = ETA(7)
 IOVV  = ETA(8)
 IOVCL = ETA(9)
ENDIF

IF (OCC.EQ.3) THEN
 IOVKA = ETA(10)
 IOVV  = ETA(11)
 IOVCL = ETA(12)
ENDIF

KA = TVKA*EXP(ETA(1)+IOVKA)
V = TVV*EXP(BV_A*EXA+ETA(2)+IOVV)
CL = TVCL*EXP(BCL_A*EXA+BCL_B*EXB
              +ETA(3)+IOVCL)

KE = CL/V

S2 = V/1000

$ERROR

IPRED = F

Y = IPRED*EXP(EPS(1))

IRES = DV-IPRED

$THETA

(0,0.35)     ; KA (1/h)
(0,83.6)     ; CL/F (L/h)
(0,168.8)    ; V/F (L)

-0.29        ; Exercise A effect on CL/F
-0.37        ; Exercise A effect on V/F
-0.19        ; Exercise B effect on CL/F


$OMEGA BLOCK(2)

0.2304
0.12768 0.1225

$OMEGA
0.0361       ; ETA_CL

$OMEGA

0.0121       ; IOV_KA1
0.0484       ; IOV_V1
0.0121       ; IOV_CL1


$OMEGA
0.0121       ; IOV_KA2
0.0484       ; IOV_V2
0.0121       ; IOV_CL2

$OMEGA
0.0121       ; IOV_KA3
0.0484       ; IOV_V3
0.0121       ; IOV_CL3

$SIGMA

0.078961     ; Exponential residual error variance

$SIMULATION (123456) ONLYSIM

$TABLE ID TIME AMT DV EVID MDV CMT
SESSION OCC EXA EXB
IPRED IRES KA CL V KE
IOVKA IOVV IOVCL
NOPRINT ONEHEADER NOAPPEND
FILE=metformin_nikolaidis_tab.csv
```

## **R Code**

```
library(mrgsolve)
library(dplyr)
library(ggplot2)

metformin_pk <- '

$PROB
- Nikolaidis model 2026
- Metformin exercise-associated PopPK model
- One-compartment model with first-order absorption

$PARAM @annotated

KA : 0.35  : Absorption rate constant (1/h)
CL : 83.6  : Apparent clearance (L/h)
V  : 168.8 : Apparent volume of distribution (L)

BETA_CL_EXA : -0.29 : Exercise A effect on CL/F
BETA_V_EXA  : -0.37 : Exercise A effect on V/F
BETA_CL_EXB : -0.19 : Exercise B effect on CL/F

SESSION : 1 : Exercise session (1=Reference; 2=A; 3=B)
OCC     : 1 : Study occasion (1, 2, or 3)

$CMT @annotated

GUT  : Dosing/absorption compartment (mg)
CENT : Central compartment (mg)

$OMEGA @block @labels ETA_KA ETA_V

0.23
0.13 0.12

$OMEGA @labels ETA_CL
0.0361

$OMEGA @labels IOV_KA1 IOV_V1 IOV_CL1
0.012
0.048
0.012

$OMEGA @labels IOV_KA2 IOV_V2 IOV_CL2
0.012
0.048
0.012

$OMEGA @labels IOV_KA3 IOV_V3 IOV_CL3
0.012
0.048
0.012

$SIGMA @labels EPS_EXP

0.078961

$MAIN

double EXA = 0.0;
double EXB = 0.0;

if(SESSION == 2) {
  EXA = 1.0;
}
if(SESSION == 3) {
  EXB = 1.0;
}

double IOVKA = IOV_KA1;
double IOVV  = IOV_V1;
double IOVCL = IOV_CL1;

if(OCC == 2) {
  IOVKA = IOV_KA2;
  IOVV  = IOV_V2;
  IOVCL = IOV_CL2;
}

if(OCC == 3) {
  IOVKA = IOV_KA3;
  IOVV  = IOV_V3;
  IOVCL = IOV_CL3;

}

double KAi = KA * exp(ETA_KA + IOVKA);

double CLi = CL * exp(BETA_CL_EXA * EXA
               + BETA_CL_EXB * EXB
               + ETA_CL
               + IOVCL);

double Vi = V * exp(BETA_V_EXA * EXA
              + ETA_V
              + IOVV);
double KEi = CLi/Vi;

$ODE
dxdt_GUT = -KAi*GUT;
dxdt_CENT = KAi*GUT - (CLi/Vi)*CENT;

$TABLE
capture CP_mgL = CENT/Vi;
capture CP_ngmL = 1000.0*CENT/Vi;
capture IPRED = CP_ngmL;
capture DV = IPRED*exp(EPS_EXP);

$CAPTURE
KAi CLi Vi KEi
SESSION OCC EXA EXB
IOVKA IOVV IOVCL

'

mod <- mcode("metformin_nikolaidis_pk", metformin_pk)
```

## **Note**



Updated 12/07/2026, by Merilyn.
