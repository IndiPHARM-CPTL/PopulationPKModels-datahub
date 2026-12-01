# **Metformin – Chitnis et al. (2016)**

**Drug class:** Biguanide

**Model type:** PopPK model

**Patient population:** Healthy volunteers (n = 336) from eight bioequivalence studies 

**Model implementation:** R (mrgsolve), NONMEM

## **Original Publication**

```
Chitnis SD, Han Y, Yamaguchi M, Mita S, Zhao R, Sunkara G, Kulmatycki K. Population pharmacokinetic modeling and noncompartmental analysis demonstrated bioequivalence between metformin component of metformin/vildagliptin fixed-dose combination products and metformin immediate-release tablet sourced from various countries.
Clin Pharmacol Drug Dev. 2016;5(1):40–51. DOI: [10.1002/cpdd.191](https://doi.org/10.1002/cpdd.191)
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

| Baseline Characteristics | Mean ± SD | Median (range) |
|---|---|---|
| Age (years) | 28.4 ± 8.4 | 25.0 (18–50) |
| Body weight (kg) | 66.3 ± 10.5 | 64.7 (45.0–111.1) |
| Height (cm) | 169.3 ± 8.0 | 169.0 (148.0–192.0) |
| CrCL (mL/min) | 103.5 ± 15.7 | 103.4 (61.8–151.6) |

| Demographic Characteristics | n (%) |
|---|---:|
| Sample size | 336 |
| Male | 159 (47.3) |
| Female | 177 (52.7) |
| White | 143 (42.6) |
| Asian | 172 (51.2) |
| Black | 19 (5.65) |
| Others | 2 (0.595) |

## **Structural Model**

- Two-compartment model: first-order absorption and elimination.
- Covariate: BW as a covariate on CL/F and V2/F; age as a covariate on V2/F.

## **Model Equations**

```math
\frac{dA_{GUT}}{dt} = -K_a A_{GUT}
```

```math
\frac{dA_{CENT}}{dt} =
K_a A_{GUT}
-\frac{CL}{V_2}A_{CENT}
-\frac{Q}{V_2}A_{CENT}
+\frac{Q}{V_3}A_{PERI}
```

```math
\frac{dA_{PERI}}{dt} =
\frac{Q}{V_2}A_{CENT}
-\frac{Q}{V_3}A_{PERI}
```

```math
C_p = \frac{1000 \times A_{CENT}}{V_2}
```

## **Population PK Parameters**

| Parameter | Description | Estimate | Unit | RSE (%) |
|---|---|---:|---|---:|
| KA | Absorption rate constant | 0.636 | h⁻¹ | 2 |
| CL/F | Apparent clearance | 59.5 | L/h | 1 |
| V2 | Central volume of distribution | 211 | L | 2 |
| Q | Intercompartmental clearance | 6.2 | L/h | 3 |
| V3 | Peripheral volume of distribution | 106 | L | 5 |
| POW_WT_CL | Effect of body weight on CL | 0.51 | — | 12 |
| POW_WT_V2 | Effect of body weight on V2 | 0.497 | — | 19 |
| POW_AGE_V2 | Effect of age on V2 | -0.2 | — | 22 |

## **Covariates**

| Covariate | Associated PK Parameter | Relationship used in reconstruction |
|---|---|---|
| Body weight (WT) | CL/F | Power |
| Body weight (WT) | V2/F | Power |
| Age (AGE) | V2/F | Power |


```math
(CL/F)_i =
59.5 \times
\left(\frac{WT_i}{64.7}\right)^{0.51}
\times e^{\eta_{CL}}
```

```math
(V_2/F)_i =
211 \times
\left(\frac{WT_i}{64.7}\right)^{0.497}
\times
\left(\frac{AGE_i}{25}\right)^{-0.2}
\times e^{\eta_{V2}}
```

```math
K_{a,i} = 0.636 \times e^{\eta_{KA}}
```

```math
(Q/F)_i = 6.2 \times e^{\eta_Q}
```

```math
(V_3/F)_i = 106 \times e^{\eta_{V3}}
```

## **IIV**

```math
\omega^2 =
\ln\left(1+\left(\frac{CV}{100}\right)^2\right)
```

| Parameter | Reported IIV (%) | Variance (ω²) | RSE (%) |
|---|---:|---:|---:|
| CL/F | 22.5 | 0.0493 | 3 |
| V2 | 28.7 | 0.079 | 4 |
| KA | 44.5 | 0.18 | 4 |
| Q | 48.0 | 0.21 | 4 |
| V3 | 75.0 | 0.45 | 5 |

```math
\Omega =
\begin{bmatrix}
0.049 & 0 & 0 & 0 & 0 \\
0 & 0.079 & 0 & 0 & 0 \\
0 & 0 & 0.18 & 0 & 0 \\
0 & 0 & 0 & 0.21 & 0 \\
0 & 0 & 0 & 0 & 0.45
\end{bmatrix}
```

## **Residual Unexplained Variability (RUV)**

```math
C_{obs,ij} =
C_{pred,ij}(1+\epsilon_{prop,ij})
+\epsilon_{add,ij}
```

| Parameter | Reported Estimate | RSE (%) |
|---|---:|---:|
| Additive error (ADD) | 0.036 | 2 |
| Proportional error (Prop) | 3.59 | 11 |

Additive residual error variance:

```math
\sigma^2_{ADD} =
(0.0359 \times 1000)^2
= 1288.81
```

Proportional residual error variance:

```math
\sigma^2_{PROP} =
\left(\frac{3.59}{100}\right)^2
= 0.00128881
```

| Parameter | Provisional SD | Provisional Variance (σ²) |
|---|---:|---:|
| Additive | 35.9 ng/mL | 1288.81 |
| Proportional | 0.0359 | 0.0013 |

## **NONMEM Code**

```NONMEM
$PROBLEM CHITNIS METFORMIN POPPK MODEL 2016

$INPUT ID TIME AMT DV EVID MDV CMT RATE WT AGE

$DATA metformin_chitnis_nonmem.csv IGNORE=@

$SUBROUTINES ADVAN4 TRANS4

$PK

TVKA = THETA(1)
TVCL = THETA(2)
TVV2 = THETA(3)
TVQ  = THETA(4)
TVV3 = THETA(5)

POWWTCL = THETA(6)
POWWTV2 = THETA(7)
POWAGE  = THETA(8)

; Provisional reference covariate values
REFWT  = 64.7
REFAGE = 25

KA = TVKA*EXP(ETA(3))

CL = TVCL*(WT/REFWT)**POWWTCL*EXP(ETA(1))

V2 = TVV2*(WT/REFWT)**POWWTV2
V2 = V2*(AGE/REFAGE)**POWAGE*EXP(ETA(2))

Q = TVQ*EXP(ETA(4))

V3 = TVV3*EXP(ETA(5))

; Plasma concentration in ng/mL
S2 = V2/1000

$ERROR

IPRED = F

; Provisional combined residual error model
Y = IPRED*(1+EPS(2))+EPS(1)

IRES = DV-IPRED

$THETA
(0,0.636)    ; KA (1/h)
(0,59.5)     ; CL/F (L/h)
(0,211)      ; V2 (L)
(0,6.2)      ; Q (L/h)
(0,106)      ; V3 (L)
0.51         ; WT exponent on CL/F
0.497        ; WT exponent on V2
-0.2         ; AGE exponent on V2

$OMEGA
0.049385     ; ETA_CL
0.079152     ; ETA_V2
0.180674     ; ETA_KA
0.207339     ; ETA_Q
0.446287     ; ETA_V3

$SIGMA
1288.81      ; Provisional additive variance
0.00128881   ; Provisional proportional variance

$SIMULATION (123456) ONLYSIM

$TABLE ID TIME AMT DV EVID MDV CMT
IPRED WT AGE KA CL V2 Q V3
NOPRINT ONEHEADER NOAPPEND
FILE=metformin_chitnis_tab.csv
```

The NONMEM control stream is configured for simulation using
the published parameter estimates. IPRED should be used for
systemic exposure simulations until the residual error
parameterization has been verified.

## **R Code**

```r
library(mrgsolve)
library(dplyr)
library(ggplot2)

metformin_pk <- '
$PROB
- Chitnis 2016 metformin
- Two-compartment population PK model
- DOI: 10.1002/cpdd.191

$PARAM @annotated
KA       : 0.636 : Absorption rate constant (1/h)
CL       : 59.5  : Apparent clearance (L/h)
V2       : 211   : Central volume of distribution (L)
Q        : 6.2   : Intercompartmental clearance (L/h)
V3       : 106   : Peripheral volume of distribution (L)

WT       : 64.7  : Body weight (kg)
AGE      : 25    : Age (years)

REF_WT   : 64.7  : Provisional reference body weight (kg)
REF_AGE  : 25    : Provisional reference age (years)

POW_WT_CL : 0.51  : WT exponent on CL/F
POW_WT_V2 : 0.497 : WT exponent on V2
POW_AGE   : -0.2  : AGE exponent on V2

$CMT @annotated
GUT  : Dosing/absorption compartment (mg)
CENT : Central compartment (mg)
PERI : Peripheral compartment (mg)

$OMEGA @labels ETA_CL ETA_V2 ETA_KA ETA_Q ETA_V3
0.049385
0.079152
0.180674
0.207339
0.446287

$SIGMA @labels EPS_ADD EPS_PROP
1288.81
0.00128881

$MAIN

double KAi = KA * exp(ETA_KA);

double CLi = CL *
             pow(WT/REF_WT, POW_WT_CL) *
             exp(ETA_CL);

double V2i = V2 *
             pow(WT/REF_WT, POW_WT_V2) *
             pow(AGE/REF_AGE, POW_AGE) *
             exp(ETA_V2);

double Qi = Q * exp(ETA_Q);

double V3i = V3 * exp(ETA_V3);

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

// Provisional combined residual error model
capture DV = IPRED * (1.0 + EPS_PROP) + EPS_ADD;

$CAPTURE
KAi CLi V2i Qi V3i WT AGE
REF_WT REF_AGE POW_WT_CL POW_WT_V2 POW_AGE
'

mod <- mcode("metformin_chitnis_pk", metformin_pk)
```

## **Note**

The original population PK model was developed using pooled
data from eight bioequivalence studies involving 336 healthy
volunteers.

The study found no clinically relevant influence of
country-sourced metformin formulations or race/ethnicity
on metformin pharmacokinetics.

The model was primarily developed to evaluate bioequivalence
rather than individualized systemic metformin exposure in
patients with T2DM.

The current reconstruction uses the final population parameter
estimates reported in Table 4. The reference covariate values,
functional forms of covariate relationships, IIV conversion
convention, residual error parameterization, and original dose
convention require further verification.




Updated 12/01/2026, by Merilyn.
