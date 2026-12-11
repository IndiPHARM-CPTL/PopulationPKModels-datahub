# **Metformin – Hong et al. (2008)**

**Drug class:** Biguanide

**Model type:** Population pharmacokinetic (PopPK) model reproduced from PK/PD model 

**Patient population:** Patients with type 2 diabetes mellitus (T2DM)

**Model implementation:** R (mrgsolve), NONMEM

## **Original Publication**

```
Hong Y, Rohatagi S, Habtemariam B, Walker JR, Schwartz SL, Mager DE.
Population exposure-response modeling of metformin in patients with
type 2 diabetes mellitus. J Clin Pharmacol. 2008;48(6):696–707.
DOI: [10.1177/0091270008316884](https://doi.org/10.1177/0091270008316884)
```

## **Citation**

If you use this model or its simulation outputs in academic or research work, please cite both the original publication and the IndiPHARM model repository.

### **IndiPHARM Model Repository**

```
Xie, M. H., Lacroix, M., Rodda, R., Lyashchenko, A. K., & Cremers, S. (2026).
*PopulationPKModels-datahub (IndiPHARM)* (Version 0.1.0) [Computer software].
```

[GitHub Repository](https://github.com/IndiPHARM-CPTL/PopulationPKModels-datahub)

## **Structural Model**

- One-compartment model; First-order absorption, first-order elimination

## **Model Equations**

$$
\frac{dA_{GUT}}{dt} = -K_a A_{GUT}
$$

$$
\frac{dA_{CENT}}{dt} =
K_a A_{GUT} - \frac{CL}{V}A_{CENT}
$$

$$
C_p = \frac{A_{CENT}}{V}
$$

## **Population PK Parameters**

| Parameter | Description | Estimate | Unit |
|---|---|---:|---|
| KA | Absorption rate constant | 2.15 | h⁻¹ |
| CL/F | Apparent clearance | 79.1 | L/h |
| V/F | Apparent volume of distribution | 643 | L |
| POW | Power coefficient of CLCR on CL/F | 0.822 | — |
| REF_CLCR | Reference creatinine clearance | 100 | mL/min |

## **Covariates**

| Covariate | Associated PK Parameter | Relationship |
|---|---|---|
| Creatinine clearance (CLCR) | CL/F | Power function |

Individual clearance calculation:

$$
CL_i = 79.1 \times \left(\frac{CLCR_i}{100}\right)^{0.822}
\times e^{\eta_{CL}}
$$

## **Interindividual Variability (IIV)**

| Parameter | Variance (ω²) |
|---|---:|
| KA | 0.29 |
| CL/F | 0.05 |
| V/F | 0.17 |

## **Model Reconstruction and Simulation**

The Hong PK model was reproduced based on the reported PK parameters in NONMEM and R with the mrgsolve package for single-dose and multiple-dose simulations of concentration-time profiles, and derivation of systemic metformin exposure.

## **NONMEM Code**
```NONMEM
$PROBLEM METFORMIN PK MODEL
Hong Y, Rohatagi S, Habtemariam B, Walker JR, Schwartz SL, Mager DE. J Clin Pharmacol. 2008;48(6):696-707.

$INPUT ID TIME AMT DV EVID MDV CMT RATE CLCR

$DATA metformin_nonmem.csv IGNORE=@

$SUBROUTINES ADVAN2 TRANS2

$PK
TVKA   = THETA(1)
TVCL   = THETA(2)
TVV    = THETA(3)
POW    = THETA(4)

REFCLCR = 100

KA = TVKA*EXP(ETA(1))
CL = TVCL*(CLCR/REFCLCR)**POW*EXP(ETA(2))
V  = TVV*EXP(ETA(3))

S2 = V

$ERROR
IPRED = F*1000

Y = IPRED*(1 + EPS(2)) + EPS(1)

IRES = DV - IPRED
W = SQRT(SIGMA(1,1) + IPRED*IPRED*SIGMA(2,2))
IF (W.EQ.0) W = 1
IWRES = IRES/W

$THETA
(0, 2.15)    ; KA (1/h)
(0, 79.1)    ; CL/F (L/h)
(0, 643)     ; V/F (L)
(0, 0.822)   ; POW effect of CLCR on CL

$OMEGA
0.29 ; ETA_KA
0.052 ; ETA_CL
0.167; ETA_V

$SIGMA
209          ; additive error variance
6.12         ; proportional error variance

$ESTIMATION METHOD=1 INTERACTION MAXEVAL=9999 PRINT=5 NOABORT
$COVARIANCE

$TABLE ID TIME AMT DV IPRED IRES IWRES CLCR KA CL V NOPRINT ONEHEADER FILE=metformin_tab.csv

```


## **R Code**

```r

library(mrgsolve)
library(dplyr)
library(ggplot2)

metformin_pk <- '
$PROB
- Metformin PK: one-compartment model with first-order absorption
- Reference: Hong Y, Rohatagi S, Habtemariam B, Walker JR, Schwartz SL, Mager DE. Population exposure-response modeling of metformin in patients with type 2 diabetes mellitus. J Clin Pharmacol. 2008;48(6):696-707. doi:10.1177/0091270008316884

$PARAM @annotated
KA        : 2.15      : 1/h       
CL        : 79.1      : L/h      
V         : 643       : L          
POW       : 0.822     : -- (Power coefficient of CLCR)
CLCR      : 100       : mL/min    
REF_CLCR  : 100       : mL/min     

$CMT @annotated
GUT   : Dosing/absorption compartment (mg)
CENT  : Central compartment (mg)

$OMEGA @labels ETA_KA ETA_CL ETA_V 
0.29 
0.05 
0.17

$SIGMA @labels EPS_ADD EPS_PROP
209
6.12

$MAIN
double KAi    = KA * exp(ETA_KA);
double CLi    = CL * pow(CLCR/REF_CLCR, POW) * exp(ETA_CL);
double Vi     = V  * exp(ETA_V);
double CP_ngmL  = 1000.0*CENT/Vi; 

$ODE
dxdt_GUT  = -KAi*GUT;
dxdt_CENT =  KAi*GUT - (CLi/Vi)*CENT;

$TABLE
capture IPRED = CP_ngmL;
capture DV    = CP_ngmL * (1 + EPS(2)) + EPS(1);        

$CAPTURE 
KAi CLi Vi CLCR REF_CLCR CP_ngmL 
'
mod <- mcode("metformin_pk", metformin_pk)
```

## **Note**

This model only describes the PK portion of the original publication. The best-fit model was described as above, with  CL/F and V/F for metformin reported 79.1 L/h and 643 L, accordingly. The incorporation of CLCR into the base model explained part of the IIV of CL/F.

The PK/PD part is attached below.

## **PK/PD model**
The PK/PD model was reconstructed using the population PK/PD parameter estimates reported in Table III of Hong et al. (2008).

### **Structural Model**
- PK: One-compartment PK model: first-order absorption and elimination.
- PD: Indirect response model describing the inhibition of glucose production by metformin.
- Biomarker: Fasting plasma glucose (FPG).

### **Model Equations**

$$
\frac{dA_{GUT}}{dt} = -K_a A_{GUT}
$$

$$
\frac{dA_{CENT}}{dt} =
K_a A_{GUT} - \frac{CL}{V}A_{CENT}
$$

$$
C_p = \frac{1000 \times A_{CENT}}{V}
$$

$$
\frac{dFPG}{dt} =
K_{in}\left(1-\frac{C_p}{IC_{50}+C_p}\right)
-K_{out}FPG
$$

Baseline:

$$
K_{in}=K_{out}\times FPG_0
$$

$$
FPG(0)=FPG_0
$$

Plasma metformin concentrations in ng/mL and FPG concentration in mg/dL.

### **Population PK/PD Parameters**

| Parameter | Description | Estimate | Unit | RSE (%) | IIV (CV%) |
|---|---|---:|---|---:|---:|
| KA | Absorption rate constant | 2.15 | h⁻¹ | 20.8 | 57.6 |
| CL/F | Apparent clearance | 79.0 | L/h | 6.8 | 23.0 |
| V/F | Apparent volume of distribution | 648 | L | 13.8 | 42.7 |
| POW | Power coefficient of CLCR on CL/F | 0.822 | — | 21.4 | — |
| REF_CLCR | Reference creatinine clearance | 80 | mL/min | — | — |
| FPG0 | Baseline fasting plasma glucose | 241 | mg/dL | 4.6 | 16.9 |
| KOUT | Rate constant of glucose utilization | 0.8 | h⁻¹ | Fixed | — |
| IC50 | Inhibitory concentration of metformin | 4230 | ng/mL | 31.0 | 69.4 |

### **Covariates**

| Covariate | Associated PK Parameter | Relationship |
|---|---|---|
| Creatinine clearance (CLCR) | CL/F | Power function |

Individual apparent clearance calculation:

$$
(CL/F)_i = 79.0 \times
\left(\frac{CLCR_i}{80}\right)^{0.822}
\times e^{\eta_{CL}}
$$

### **Interindividual Variability (IIV)**

The reported IIV values were converted from CV (%) to variance (ω²).

$$
\omega^2=\ln\left(1+\left(\frac{CV}{100}\right)^2\right)
$$

| Parameter | IIV (CV%) | IIV RSE (%) | Variance (ω²) |
|---|---:|---:|---:|
| KA | 57.6 | 50.3 | 0.29 |
| CL/F | 23.0 | 60.3 | 0.052 |
| V/F | 42.7 | 46.9 | 0.17 |
| IC50 | 69.4 | 89.0 | 0.39 |
| FPG0 | 16.9 | 18.8 | 0.028 |

### **Residual Unexplained Variability (RUV)**

An additive residual error model was for PK, and a proportional residual error model was for PD.

| Component | Error Model | Estimate | Unit | RSE (%) | Variance (σ²) |
|---|---|---:|---|---:|---:|
| PK | Additive | 209 | ng/mL | 16.3 | 43681 |
| PD | Proportional | 6.12 | % | 15.4 | 0.0037 |

$$
C_{obs}=C_{pred}+\epsilon_{PK}
$$

$$
FPG_{obs}=FPG_{pred}(1+\epsilon_{PD})
$$

### **Model Reconstruction and Simulation**

The simultaneous PK/PD model was reconstructed in NONMEM and R (mrgsolve).

### **NONMEM PK/PD Code**

```
$PROBLEM HONG METFORMIN PKPD MODEL 2008

$INPUT ID TIME AMT DV EVID MDV CMT RATE CLCR

$DATA metformin_pkpd_nonmem.csv IGNORE=@

$SUBROUTINES ADVAN6 TRANS1 TOL=6

$MODEL
COMP=(GUT,DEFDOSE)
COMP=(CENT,DEFOBSERVATION)
COMP=(FPG)

$PK

TVKA   = THETA(1)
TVCL   = THETA(2)
TVV    = THETA(3)
POW    = THETA(4)
TVFPG0 = THETA(5)
KOUT   = THETA(6)
TVIC50 = THETA(7)

REFCLCR = 80

KA   = TVKA*EXP(ETA(1))
CL   = TVCL*(CLCR/REFCLCR)**POW*EXP(ETA(2))
V    = TVV*EXP(ETA(3))
IC50 = TVIC50*EXP(ETA(4))
FPG0 = TVFPG0*EXP(ETA(5))

KIN = KOUT*FPG0

IF (A_0FLG.EQ.1) THEN
  A_0(3) = FPG0
ENDIF

S2 = V/1000

S3 = 1

$DES

CP = 1000*A(2)/V
INHIB = CP/(IC50+CP)

DADT(1) = -KA*A(1)

DADT(2) = KA*A(1)-(CL/V)*A(2)

DADT(3) = KIN*(1-INHIB)-KOUT*A(3)

$ERROR

IPRED = F

Y = IPRED + EPS(1)

IF (CMT.EQ.3) THEN
  Y = IPRED*(1+EPS(2))
ENDIF

IRES = DV-IPRED

$THETA
(0, 2.15)    ; KA (1/h)
(0, 79.0)    ; CL/F (L/h)
(0, 648)     ; V/F (L)
(0, 0.822)   ; CLCR power coefficient
(0, 241)     ; FPG0 (mg/dL)
0.8 FIX      ; KOUT (1/h)
(0, 4230)    ; IC50 (ng/mL)

$OMEGA
0.29 ; ETA_KA
0.052; ETA_CL
0.17 ; ETA_V
0.39 ; ETA_IC50
0.028; ETA_FPG0

$SIGMA
43681        ; Additive PK error variance
0.0037       ; Proportional PD error variance

$ESTIMATION METHOD=1 INTERACTION
MAXEVAL=9999 PRINT=5 NOABORT

$COVARIANCE

$TABLE ID TIME AMT DV EVID MDV CMT
IPRED IRES CLCR KA CL V IC50 FPG0 KIN KOUT


```

### **R PK/PD Code**

```r

library(mrgsolve)
library(dplyr)
library(ggplot2)

metformin_pkpd <- '
$PROB
- Metformin PK: one-compartment model with first-order absorption
- Reference: Hong Y, Rohatagi S, Habtemariam B, Walker JR, Schwartz SL, Mager DE. Population exposure-response modeling of metformin in patients with type 2 diabetes mellitus. J Clin Pharmacol. 2008;48(6):696-707. doi:10.1177/0091270008316884

$PARAM @annotated
KA        : 2.15      : 1/h       
CL        : 79.1      : L/h      
V         : 643       : L          
POW       : 0.822     : -- (Power coefficient of CLCR)
CLCR      : 100       : mL/min    
REF_CLCR  : 100       : mL/min     

FPG0     : 241   : Baseline fasting plasma glucose (mg/dL)
KOUT     : 0.8   : Rate constant of glucose utilization (1/h)
IC50     : 4230  : Inhibitory concentration of metformin (ng/mL)
 
$CMT @annotated
GUT  : Dosing/absorption compartment (mg)
CENT : Central compartment (mg)
FPG  : Fasting plasma glucose (mg/dL)
 
$OMEGA @labels ETA_KA ETA_CL ETA_V ETA_IC50 ETA_FPG0
0.29
0.05
0.17
0.39
0.028

$SIGMA @labels EPS_ADD_PK EPS_PROP_PD
43681
0.00374544

$MAIN
double KAi = KA * exp(ETA_KA); 
double CLi = CL * pow(CLCR/REF_CLCR, POW) * exp(ETA_CL); 
double Vi = V * exp(ETA_V);
double IC50i = IC50 * exp(ETA_IC50);
double FPG0i = FPG0 * exp(ETA_FPG0);
double KIN = KOUT * FPG0i;
FPG_0 = FPG0i;

$ODE
dxdt_GUT = -KAi * GUT;
dxdt_CENT = KAi * GUT - (CLi/Vi) * CENT;
double CP_ODE = 1000.0 * CENT/Vi;
dxdt_FPG = KIN * (1.0 - CP_ODE/(IC50i + CP_ODE)) - KOUT * FPG;

$TABLE
capture CP_ngmL = 1000.0 * CENT/Vi;
capture FPG_mgdL = FPG;
capture DV_PK = CP_ngmL + EPS_ADD_PK;
capture DV_PD = FPG * (1.0 + EPS_PROP_PD);
capture INHIBITION = CP_ngmL/(IC50i + CP_ngmL);
 
$CAPTURE
KAi CLi Vi IC50i FPG0i KIN
CLCR REF_CLCR POW KOUT
'
mod <- mcode("metformin_pkpd", metformin_pkpd)

```

Updated 11/30/2026, by Merilyn.
