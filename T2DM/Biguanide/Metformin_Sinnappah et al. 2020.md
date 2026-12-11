# **Metformin – Sinnappah et al. (2020)**

**Drug class:** Biguanide - Metformin

**Model type:** PopPK model for patients with intermittent haemodialysis clearance

**Patient population:** Patients with T2DM and end-stage kidney disease (n = 5)

**Model implementation:** R (mrgsolve), NONMEM

## **Original Publication**

```
Sinnappah KA, Kuan IHS, Thynne TRJ, Doogue MP, Wright DFB. The pharmacokinetics of metformin in patients receiving intermittent haemodialysis. Br J Clin Pharmacol. 2020;86(7):1430–1443.
DOI: [10.1111/bcp.14244](https://doi.org/10.1111/bcp.14244)
```

## **Citation**

If you use this model or its simulation outputs in academic or research work, please cite both the original publication and the IndiPHARM model repository.

### **IndiPHARM Model Repository**

```
Xie, M. H., Lacroix, M., Rodda, R., Lyashchenko, A. K., & Cremers, S. (2026). *PopulationPKModels-datahub (IndiPHARM)* (Version 0.1.0) [Computer software]. [GitHub Repository](https://github.com/IndiPHARM-CPTL/PopulationPKModels-datahub)
```

## **Study Population**

| Baseline Characteristics | Median (range) |
|---|---|
| Age (years) | 68 (61–82) |
| Body weight (kg) | 80 (78–102) |
| Height (m) | 1.68 (1.57–1.80) |
| BMI (kg/m²) | 31.5 (27.0–33.8) |
| Duration of haemodialysis (months) | 18 (8–22) |

| Study Characteristics | Value |
|---|---|
| Patient population | T2DM with end-stage kidney disease |
| Sample size | 5 |
| Male | 3 (60%) |
| Female | 2 (40%) |
| Anuric patients | 5 (100%) |
| Total PK observations | 184 |
| PK observations included in final model | 180 |
| Study duration | 4 weeks |
| Haemodialysis frequency | Three times weekly |
| Haemodialysis duration | Approximately 4 h per session |
| Study metformin regimen | 500 mg immediately after haemodialysis |
| Bioanalytical method | UPLC-MS |
| LLOQ | 0.02 mg/L (20 ng/mL) |

### **Individual Patient Characteristics**

| Characteristic | Patient 1 | Patient 2 | Patient 3 | Patient 4 | Patient 5 |
|---|---|---|---|---|---|
| Sex | Female | Male | Male | Female | Male |
| Age (years) | 64 | 61 | 75 | 68 | 82 |
| Weight (kg) | 80 | 102 | 78 | 92 | 78 |
| BMI (kg/m²) | 32.5 | 31.5 | 27.0 | 33.8 | 27.6 |
| Anuria | Yes | Yes | Yes | Yes | Yes |
| Cause of renal failure | Reflux nephropathy | T2DM | Renal artery stenosis | T2DM | T2DM |

## **Structural Model**
- Two-compartment model with first-order absorption and elimination.

## **Model Structure**

```mermaid
flowchart TD
    GUT[Absorption compartment] -->|Ka| CENT[Central compartment]
    CENT -->|Q/V2| PERI[Peripheral compartment]
    PERI -->|Q/V3| CENT

    CENT -->|CLNR/V2| NR[Nonrenal elimination]
    CENT -->|CLR/V2| RENAL[Renal elimination]
    CENT -->|CLHD/V2| DIAL[Haemodialysis elimination]

    HD[Dialysis status] -.-> DIAL
    ID1[Patient-specific effect] -.-> NR
```

Renal elimination was fixed to zero in the final model.

## **Model Equations**

```math
\frac{dA_{GUT}}{dt}
=
-K_a A_{GUT}
```

```math
\frac{dA_{CENT}}{dt}
=
K_a A_{GUT}
-
\frac{CL_{TOTAL}}{V_2}A_{CENT}
-
\frac{Q}{V_2}A_{CENT}
+
\frac{Q}{V_3}A_{PERI}
```

```math
\frac{dA_{PERI}}{dt}
=
\frac{Q}{V_2}A_{CENT}
-
\frac{Q}{V_3}A_{PERI}
```

```math
C_p=
\frac{1000 \times A_{CENT}}{V_2}
```

## **Population PK Parameters**

| Parameter | Description | [Duong et al. (2017)](./Metformin_Duong%20et%20al.%202013.md) | Sinnappah et al. (2020) | Unit | RSE (%) |
|---|---|---:|---:|---|---:|
| CLNR/F | Apparent nonrenal clearance | 1.6 | 0.49 | L/h | 37.4 |
| CLR/F | Renal clearance parameter | 17 | 0 | L/h | Fixed |
| CLHD | Haemodialysis clearance | — | 11.4 | L/h | 16.4 |
| Q/F | Intercompartmental clearance | 13 | 5.2 | L/h | 27.0 |
| V2/F | Central volume of distribution | 123 | 17.5 | L | 16.5 |
| V3/F | Peripheral volume of distribution | 335 | 48.6 | L | 27.9 |
| KA | Absorption rate constant | 0.51 | 0.07 | h⁻¹ | 15.4 |
| THETA_ID1 | Subject-specific clearance multiplier | — | 3.2 | — | 59.7 |
| F1 | Oral bioavailability parameter | 0.55 | 0.55 | — | Fixed |

## **Clearance Model**

```math
CL_{TOTAL}(t)
=
CL_{NR}
+
CL_R
+
CL_{HD}(t)
```

```math
CL_{NONHD}
=
CL_{NR}+CL_R
```

```math
CL_R=0
```

```math
CL_{NONHD}
=
CL_{NR}
```

```math
CL_{NONHD}
=
0.49 \ \mathrm{L/h}
```

### **Haemodialysis Clearance**

| Dialysis status | HD |
|---|---:|
| Outside haemodialysis | 0 |
| During haemodialysis | 1 |

```math
CL_{HD}(t)
=
11.4 \times HD(t)
```

```math
CL_{TOTAL}(t)
=
CL_{NR}+11.4 \times HD(t)
```

| Condition | Model Clearance (L/h) |
|---|---:|
| Outside haemodialysis | 0.49 |
| During haemodialysis | 11.89 |

## **Covariates**

| Covariate | PK Parameter | Relationship |
|---|---|
| Haemodialysis status | CLHD | 
| Anuria | CLR | 
| Patient 1 indicator | CLNR | 

No general demographic covariate model was developed for nondialytic pharmacokinetics.

### **Individual Nonrenal Clearance**

```math
CL_{NR,i}
=
0.49
\times
3.2^{ID1_i}
\times
e^{\eta_{CL}}
```

Where:

- ID1 = 0: Typical subject.
- ID1 = 1: Original study subject 1.

For the original study subject 1, before incorporating IIV:

```math
CL_{NR,ID1}
=
0.49 \times 3.2
=
1.568 \ \mathrm{L/h}
```

```math
V_{2,i}
=
17.5 \times e^{\eta_{V2}}
```

```math
F_{1,i}
=
0.55 \times e^{\eta_{F1}}
```


## **IIV**

```math
P_i=
P_{TV} \times e^{\eta_i}
```

| Parameter | Reported CV (%) | Variance (ω²) | 
|---|---:|---:|---|
| CLNR | 69 | 0.476 | 
| V2 | 36 | 0.130 | 
| F1 | 29 | 0.084 | 

```math
CV(\%)=
100\sqrt{\omega^2}
```

```math
100\sqrt{0.476}
=
68.99\%
```

### **Variance-Covariance Matrix**

No off-diagonal covariance terms were retained in the final model.

Random effect order: ETA_CL, ETA_V2, ETA_F1.

```math
\Omega=
\begin{bmatrix}
0.476 & 0 & 0 \\
0 & 0.130 & 0 \\
0 & 0 & 0.084
\end{bmatrix}
```

No IIV was retained for KA, Q, V3, or CLHD.

## **IOV**
None.

## **RUV**

```math
C_{obs}
=
C_{pred}(1+\epsilon_{PROP})
+
\epsilon_{ADD}
```

| Parameter | Reported Estimate | Variance (σ²) | RSE (%) |
|---|---:|---:|---:|
| Proportional residual error SD | 0.25 | 0.0625 | 7.3 |
| Additive residual error SD (mg/L) | 0.01 | 0.0001 | Fixed |
| Additive residual error SD (ng/mL) | 10 | 100 | Fixed |

### **Proportional Residual Error**

```math
\sigma^2_{PROP}
=
0.25^2
=
0.0625
```

### **Additive Residual Error**

Conversion from mg/L to ng/mL:

```math
SD_{ADD}
=
0.01 \times 1000
=
10 \ \mathrm{ng/mL}
```

```math
\sigma^2_{ADD}
=
10^2
=
100
```



## **NONMEM Code**

```
$PROBLEM SINNAPPAH METFORMIN HAEMODIALYSIS POPPK MODEL 2020

$INPUT ID TIME AMT DV EVID MDV CMT RATE HD ID1

$DATA metformin_sinnappah_nonmem.csv IGNORE=@

$SUBROUTINES ADVAN4 TRANS4

$PK

TVCLNR = THETA(1)
TVCLR  = THETA(2)
TVCLHD = THETA(3)
TVQ    = THETA(4)
TVV2   = THETA(5)
TVV3   = THETA(6)
TVKA   = THETA(7)
THID1  = THETA(8)
TVF1   = THETA(9)
CLNR = TVCLNR*EXP(ETA(1))

IF (ID1.EQ.1) THEN
    CLNR = CLNR*THID1
ENDIF

CLR = TVCLR

CLHD = 0

IF (HD.EQ.1) THEN
    CLHD = TVCLHD
ENDIF

CL = CLNR+CLR+CLHD

V2 = TVV2*EXP(ETA(2))
V3 = TVV3
Q  = TVQ

KA = TVKA
F1 = TVF1*EXP(ETA(3))

S2 = V2/1000

$ERROR

IPRED = F

Y = IPRED*(1+EPS(2))+EPS(1)

IRES = DV-IPRED

$THETA

(0,0.49)      ; Nonrenal clearance (L/h)
0 FIX         ; Renal clearance
(0,11.4)      ; Haemodialysis clearance (L/h)
(0,5.2)       ; Q (L/h)
(0,17.5)      ; V2 (L)
(0,48.6)      ; V3 (L)
(0,0.07)      ; KA (1/h)
(0,3.2)       ; Subject 1 clearance multiplier
0.55 FIX      ; Typical bioavailability

$OMEGA

0.476 FIX     ; ETA_CL
0.130 FIX     ; ETA_V2
0.084 FIX     ; ETA_F1

$SIGMA

100 FIX       ; Additive variance (ng/mL)^2
0.0625        ; Proportional variance

$SIMULATION (123456) ONLYSIM

$TABLE ID TIME AMT DV EVID MDV CMT
IPRED HD ID1 CLNR CLR CLHD CL V2 V3 Q KA F1
NOPRINT ONEHEADER NOAPPEND
FILE=metformin_sinnappah_tab.csv
```

## **R Code**

```
library(mrgsolve)
library(dplyr)
library(ggplot2)

metformin_pk <- '
$PROB
- Sinnappah et al. 2020 metformin
$PARAM @annotated
CLNR     : 0.49  : Nonrenal clearance (L/h)
CLR      : 0     : Renal clearance (L/h)
CLHD     : 11.4  : Haemodialysis clearance (L/h)
Q        : 5.2   : Intercompartmental clearance (L/h)
V2       : 17.5  : Central volume of distribution (L)
V3       : 48.6  : Peripheral volume of distribution (L)
KA       : 0.07  : Absorption rate constant (1/h)
THETA_F1 : 0.55  : Typical oral bioavailability
THETA_ID1: 3.2   : Subject-specific clearance multiplier
HD       : 0     : Haemodialysis status (0 or 1)
ID1      : 0     : Original subject 1 indicator (0 or 1)

$CMT @annotated
GUT  : Absorption compartment (mg)
CENT : Central compartment (mg)
PERI : Peripheral compartment (mg)

$OMEGA @labels ETA_CL ETA_V2 ETA_F1
0.476
0.130
0.084

$SIGMA @labels EPS_ADD EPS_PROP
100
0.0625

$MAIN
double KAi = KA;
double CLNRi = CLNR * exp(ETA_CL);

if(ID1 == 1) {
  CLNRi = CLNRi * THETA_ID1;
}
double CLRi = CLR;
double CLHDi = 0.0;
if(HD == 1) {
  CLHDi = CLHD;
}
double CLi = CLNRi + CLRi + CLHDi;
double V2i = V2 * exp(ETA_V2);
double V3i = V3;
double Qi  = Q;
double F1i = THETA_F1 * exp(ETA_F1);
F_GUT = F1i;

$ODE
dxdt_GUT = -KAi * GUT;
dxdt_CENT = KAi * GUT
            - (CLi/V2i) * CENT
            - (Qi/V2i) * CENT
            + (Qi/V3i) * PERI;
dxdt_PERI = (Qi/V2i) * CENT
            - (Qi/V3i) * PERI;

$TABLE
capture CP_ngmL = 1000.0 * CENT/V2i;
capture IPRED = CP_ngmL;
capture DV = IPRED * (1.0 + EPS_PROP) + EPS_ADD;

$CAPTURE
KAi CLNRi CLRi CLHDi CLi V2i V3i Qi F1i HD ID1

'
mod <- mcode("metformin_sinnappah_pk", metformin_pk)
```

## **Note**

Updated 12/11/2026, by Merilyn.

