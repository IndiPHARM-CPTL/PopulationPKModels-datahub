# **Metformin – Charles et al. (2006)**

**Drug class:** Biguanide

**Model type:** Maternal–fetal PopPK model - late pregnancy

**Patient population:** Gestational diabetes or T2DM

**Model implementation:** R (mrgsolve), NONMEM

## **Original Publication**

```
Charles B, Norris R, Xiao X, Hague W.
Population pharmacokinetics of metformin in late pregnancy.
Ther Drug Monit. 2006;28(1):67–72. DOI: [10.1097/01.ftd.0000184161.52573.0e](https://doi.org/10.1097/01.ftd.0000184161.52573.0e)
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

### **Patient Baseline Characteristics**

| Maternal Characteristics | Value |
|---|---|
| Number of patients | 27 |
| Number of pregnancies | 29 |
| Both maternal and cord samples | 8 |
| Maternal samples only | 4 |
| Cord samples only | 17 |
| Age (years) | 32 (26–43) |
| Body weight (kg) | 88 (50–150) |
| Daily metformin dose (mg/day) | 2000 (1000–3000) |
| Number of maternal plasma samples | 28 |
| Number of samples per patient | 2 (1–7) |
| Sampling time after last maternal dose (h) | 8.1 (0.25–41.2) |
| Maternal plasma concentration (mg/L) | 1.2 (0.1–2.9) |

### **Neonatal Characteristics**

| Baseline Characteristics | Value |
|---|---|
| Sex (male/female) | 6:15 |
| Birth weight (kg) | 3.39 (2.53–4.48) |
| Maternal metformin dose (mg/day) | 2000 (1000–3000) |
| Number of cord plasma samples | 21 |
| Cord blood sampling time after last maternal dose (h) | 13.4 (2.5–41.4) |
| Cord plasma concentration (mg/L) | 0.8 (0.1–2.6) |


## **Structural Model**

- Two-compartment model with first-order oral absorption and elimination.
- Maternal dosing compartment (GUT).
- Maternal central compartment (MAT).
- Fetal distribution compartment (FET).
- First-order equilibration between MAT and FET.
- Maternal oral bioavailability fixed at 0.5; Maternal–fetal partition coefficient (PMF).

## **Model Equations**

$$
\frac{dA_{GUT}}{dt} = -K_a A_{GUT}
$$

$$
\frac{dA_{MAT}}{dt} =
K_a A_{GUT}
-\frac{CL}{V_2}A_{MAT}
-\frac{Q}{V_2}A_{MAT}
+\frac{Q}{V_3}A_{FET}
$$

$$
\frac{dA_{FET}}{dt} =
\frac{Q}{V_2}A_{MAT}
-\frac{Q}{V_3}A_{FET}
$$

At each oral dose administration:

$$
A_{GUT}(t^+) = A_{GUT}(t^-) + Dose \times F_1
$$

Maternal plasma concentration:

$$
C_{MAT} =
\frac{1000 \times A_{MAT}}{V_2}
$$

Fetal (umbilical cord plasma) concentration:

$$
C_{FET} =
\frac{1000 \times A_{FET}}{V_3}
\times PMF
$$

The metformin dose is expressed in mg, and maternal and fetal plasma concentrations are expressed in ng/mL.

## **Population PK Parameters**

The final population PK parameters were reconstructed from Table 2 of Charles et al. (2006).

| Parameter | Description | Estimate | Unit |
|---|---|---:|---|
| KA | Maternal absorption rate constant | 0.30 | h⁻¹ |
| CL | Maternal systemic clearance | 28 | L/h/70 kg |
| V2 | Maternal volume of distribution | 190 | L/70 kg |
| PMF | Maternal–fetal partition coefficient | 1.07 | — |
| TEQ | Maternal–fetal equilibration half-life | 5 | min |
| F1 | Maternal oral bioavailability | 0.5 | — |
| REF_WT | Reference maternal body weight | 70 | kg |
| POW_CL | Body weight exponent on CL | 0.75 | — |
| POW_V | Body weight exponent on V2 | 1 | — |
| WT_FET | Assumed fetal and amniotic fluid weight equivalent | 4 | kg |

KA, TEQ, and F1 are fixed.

## **Covariates**

| Covariate | Associated PK Parameter |
|---|---|
| Maternal body weight (WT) | CL |
| Maternal body weight (WT) | V2 |
| Maternal body weight (WT) | V3 |

$$
CL_i =
28 \times
\left(\frac{WT_i}{70}\right)^{0.75}
\times e^{\eta_{CL}}
$$

$$
V_{2,i} =
190 \times
\left(\frac{WT_i}{70}\right)
\times e^{\eta_{V2}}
$$

$$
PMF_i = 1.07 \times e^{\eta_{PMF}}
$$

## **Maternal–Fetal Drug Transfer**

$$
K_{EQ} = \frac{\ln(2)}{T_{EQ}}
$$

$$
T_{EQ} = \frac{5}{60} \text{ h}
$$

$$
K_{EQ} =
\frac{\ln(2)}{5/60}
= 8.318 \text{ h}^{-1}
$$

$$
V_{3,i} = V_{2,i} \times \frac{4}{WT_i}
$$

$$
Q_i = V_{3,i} \times K_{EQ}
$$

## **Derived PK Parameters**

| Parameter | Description | Reported in publication | Unit |
|---|---|---:|---|
| t1/2 | Maternal elimination half-life | 5.1 | h |
| KEQ | Maternal–fetal equilibration rate constant | 0.139 | min⁻¹ |
| Q | Intercompartmental clearance | 90.7 | L/h |
| V3 | Fetal compartment volume | 10.9 | L |


$$
V_3 = 190 \times \frac{4}{70}
= 10.857 \text{ L}
$$

$$
Q = 10.857 \times 8.318
= 90.31 \text{ L/h}
$$

The individual maternal elimination half-life proxy was calculated as:

$$
t_{1/2,i} = \frac{\ln(2)V_{2,i}}{CL_i}
$$

This expression does not represent the exact terminal half-life of the complete two-compartment model.

## **IIV**

$$
\omega^2 =
\ln\left(1+\left(\frac{CV}{100}\right)^2\right)
$$

| Parameter | IIV (CV%) | Variance (ω²) |
|---|---:|---:|
| CL | 17.1 | 0.029 |
| V2 | 46.3 | 0.19 |
| PMF | 36.3 | 0.12 |

No IIV was estimated for KA, TEQ, or F1.

### **Correlation between CL and V2**

$$
\rho_{CL,V2} = 0.55 (reported)
$$

Variance-covariance matrix:

$$
\Omega =
\begin{bmatrix}
0.029 & 0.041 & 0 \\
0.041 & 0.19 & 0 \\
0 & 0 & 0.12
\end{bmatrix}
$$

## **Residual Unexplained Variability (RUV)**

A common additive residual error model was implemented for maternal and fetal plasma concentrations.

| Parameter | Estimate | Unit |
|---|---:|---|
| Additive error (SD) | 0.32 | mg/L |
| Additive error (SD) | 320 | ng/mL |
| Additive error variance (σ²) | 102400 | (ng/mL)² |

$$
C_{MAT,obs} =
C_{MAT,pred} + \epsilon_{ADD}
$$

$$
C_{FET,obs} =
C_{FET,pred} + \epsilon_{ADD}
$$

$$
\epsilon_{ADD} \sim N(0,102400)
$$

Same residual variance was applied to both maternal and fetal.

## **Model Reconstruction and Simulation**

The Charles maternal–fetal PK model was reconstructed based on the reported PK parameters in NONMEM and R with the mrgsolve package for single-dose and multiple-dose simulations of maternal and fetal metformin concentration-time profiles.

## **NONMEM Code**

```NONMEM
$PROBLEM METFORMIN MATERNAL-FETAL POPPK MODEL CHARLES 2006

$INPUT ID TIME AMT DV EVID MDV CMT RATE AGE WT

$DATA metformin_charles_nonmem.csv IGNORE=@

$SUBROUTINES ADVAN4 TRANS4

$PK

FSZCL = (WT/70)**0.75
FSZV  = WT/70

KA  = THETA(1)

CL  = THETA(2)*FSZCL*EXP(ETA(1))

V2  = THETA(3)*FSZV*EXP(ETA(2))

PMF = THETA(4)*EXP(ETA(3))

TEQ = THETA(5)

KEQ = LOG(2)/TEQ

V3 = V2*4/WT

Q = V3*KEQ

F1 = THETA(6)

S2 = V2/1000

S3 = V3/(1000*PMF)

CLKG = CL/WT

V2KG = V2/WT

HLIFE = LOG(2)*V2/CL

$ERROR

CM = 1000*A(2)/V2

CF = 1000*A(3)/V3*PMF

IPRED = CM

IF (CMT.EQ.3) THEN
  IPRED = CF
ENDIF

Y = IPRED + EPS(1)

IRES = DV-IPRED

$THETA

(0.30 FIX)      ; KA (1/h)
(0,28)          ; Maternal CL (L/h/70 kg)
(0,190)         ; Maternal V2 (L/70 kg)
(0,1.07)        ; Maternal-fetal partition coefficient
(0.083 FIX)     ; Equilibration half-life (h)
(0.5 FIX)       ; Oral bioavailability

$OMEGA BLOCK(2)

0.029
0.041 0.19

$OMEGA

0.12            ; ETA_PMF

$SIGMA

102400          ; Additive residual variance (ng/mL)^2

$ESTIMATION METHOD=1 INTERACTION MAXEVAL=9999 PRINT=5 NOABORT

$COVARIANCE

$TABLE ID TIME AMT DV EVID MDV CMT AGE WT
IPRED IRES 
FILE=metformin_charles_tab12.csv
```

Compartment identifiers:

| CMT | Compartment |
|---:|---|
| 1 | Maternal oral dosing compartment |
| 2 | Maternal plasma concentration |
| 3 | Fetal (umbilical cord plasma) concentration |

## **R Code**

```
library(mrgsolve)
library(dplyr)
library(ggplot2)

metformin_pk <- '
$PROB
- Charles 2006 metformin
$PARAM @annotated
KA      : 0.30     : Maternal absorption rate constant (1/h)
CL      : 28       : Maternal systemic clearance (L/h/70 kg)
V2      : 190      : Maternal volume of distribution (L/70 kg)
PMF     : 1.07     : Maternal-fetal partition coefficient
TEQ     : 0.083    : Equilibration half-life (h)
BIO     : 0.5      : Maternal oral bioavailability

WT      : 70       : Maternal body weight (kg)
REF_WT  : 70       : Reference maternal body weight (kg)
WT_FET  : 4        : Fetal weight equivalent (kg)

POW_CL  : 0.75     : Body weight on CL
POW_V   : 1        : Body weight on V2

$CMT @annotated
GUT : Maternal dosing/absorption compartment (mg)
MAT : Maternal central compartment (mg)
FET : Fetal distribution compartment (mg)

$OMEGA @block @labels ETA_CL ETA_V2
0.029
0.041 0.19

$OMEGA @labels ETA_PMF
0.12

$SIGMA @labels EPS_ADD
102400

$MAIN

double FSZCL = pow(WT/REF_WT, POW_CL);
double FSZV = pow(WT/REF_WT, POW_V);
double KAi = KA;
double CLi = CL * FSZCL * exp(ETA_CL);
double V2i = V2 * FSZV * exp(ETA_V2);
double PMFi = PMF * exp(ETA_PMF);
double KEQ = log(2.0)/TEQ;
double V3i = V2i * WT_FET/WT;
double Qi = V3i * KEQ;
F_GUT = BIO;
double CLKG = CLi/WT;
double V2KG = V2i/WT;
double HLIFE = log(2.0)*V2i/CLi;

$ODE

dxdt_GUT = -KAi * GUT;
dxdt_MAT = KAi * GUT
           - (CLi/V2i) * MAT
           - (Qi/V2i) * MAT
           + (Qi/V3i) * FET;
dxdt_FET = (Qi/V2i) * MAT
           - (Qi/V3i) * FET;

$TABLE

capture CM_ngmL = 1000.0 * MAT/V2i;
capture CF_ngmL = 1000.0 * FET/V3i * PMFi;
capture IPRED_MAT = CM_ngmL;
capture IPRED_FET = CF_ngmL;
capture DV_MAT = IPRED_MAT + EPS_ADD;
capture DV_FET = IPRED_FET + EPS_ADD;

$CAPTURE
CM_ngmL CF_ngmL
'

mod <- mcode("metformin_charles_pk", metformin_pk)
```

## **Note**
- Not applicable for patients in earlier stages of pregnancy and postpartum.
- According to the Briggs Drugs in Pregnancy and Lactation, the use of metformin in human pregnancy has been well reported. Recent meta-analyses found that metformin resulted in a significant reduction in pregnancy weight gain and neonatal hypoglycemia, along with a significant reduction in the risk of preeclampsia, induction of labor, cesarean delivery, macrosomia, NICU admission, and large for gestational age when compared with insulin. Several thousand pregnancies have been recorded, but mainly with second- and third-trimester use. Therefore, the limited human pregnancy experience with first-trimester exposure prevents a complete assessment of the embryofetal risk. The drug crosses the placenta, so fetal exposure will occur. Animal data did not show any embryofetal toxicity in two species at greater than 10 times the MRHD. ACOG and the American Diabetes Association (ADA) recommend that, despite metformin’s well-reported use in pregnancy, insulin should be used for types 1 and 2 diabetes occurring during pregnancy and, if diet therapy alone is not successful, for gestational diabetes. Oral agents such as metformin and glyburide should not be used as first-line agents, as both cross the placenta. Other oral medications and injectable glucose-lowering medications lack safety data. Four reports describing the effects of metformin use in 75 breastfed infants were located. No adverse effects were reported in the nursing infants. Metformin is excreted into breast milk, producing mean peak concentrations that range from about 0.25 to 1.1 mcg/mL. The calculated RIDs were all less than about 1.5%. If the clinical decision is to use this drug while breastfeeding, the infant should be monitored for the most common reported adult side effects of nausea, headache, indigestion, and abdominal discomfort (all leading to irritability), diarrhea, vomiting, flatulence, and lethargy.
- Ref: Briggs GG, Ambrose PJ, Nageotte MP, et al. Excretion of metformin into breast milk and the effect on nursing infants. Obstet Gynecol. 2005;105: 1437-1441.; American Diabetes Association Professional Practice Committee. Management of diabetes in pregnancy: standards of care in diabetes—2024. Diabetes Care. 2024;47(suppl 1):S282-S294.; 
- In this study, due to limited sampling, the PK sampling was sparse; it is limiting the ability to derive absorption and distribution PK.


Updated 12/01/2026, by Merilyn.
