
# **Linagliptin – Retlich et al. (2015)**

**Drug class:** Dipeptidyl peptidase-4 (DPP-4) inhibitor

**Model type:** PopPK

**Patient population:** Patients with type 2 diabetes mellitus (T2DM; n = 462)

**Model implementation:** R (mrgsolve), NONMEM

## **Original Publication**

```
Retlich S, Duval V, Graefe-Mody U, Friedrich C, Patel S, Jaehde U, Staab A. Population pharmacokinetics and pharmacodynamics of linagliptin in patients with type 2 diabetes mellitus. Clin Pharmacokinet. 2015;54(7):737–750. DOI: [10.1007/s40262-014-0232-4](https://doi.org/10.1007/s40262-014-0232-4)
```

## **Citation**

If you use this model or its simulation outputs in academic or research work, please cite both the original publication and the IndiPHARM model repository.

### **IndiPHARM Model Repository**

```
Xie, M. H., Lacroix, M., Rodda, R., Lyashchenko, A. K., & Cremers, S. (2026). *PopulationPKModels-datahub (IndiPHARM)* (Version 0.1.0) [Computer software]. [GitHub Repository](https://github.com/IndiPHARM-CPTL/PopulationPKModels-datahub)
```

## **Study Population**

| Baseline Characteristics | Value |
|---|---:|
| Patient population | Patients with T2DM |
| Number of studies | 4 |
| Sample size | 462 |
| Number of PK observations | 6,907 |
| Male | 302 (65.4%) |
| Female | 160 (34.6%) |
| Age (years), median (range) | 60 (30–78) |
| Body weight (kg), median (range) | 89 (57–132) |
| BMI (kg/m²), median (range) | 30.6 (20.4–42.2) |
| Fasting plasma glucose (mmol/L), median (range) | 9.9 (5.1–20.0) |
| Patients receiving concomitant metformin | 196 |
| Patients not receiving concomitant metformin | 266 |

### **Study Characteristics**

| Study | Subjects (n) | Dose (mg) | Formulation | Treatment Duration |
|---|---:|---|---|---|
| Study 1 | 35 | 1, 2.5, 5, 10 | Powder in bottle | 12 days |
| Study 2 | 61 | 2.5, 5, 10 | Tablet 1 | 4 weeks |
| Study 3 | 170 | 0.5, 2.5, 5 | Tablet 2 | 12 weeks |
| Study 4 | 196 | 1, 5, 10 | Tablet 2 | 12 weeks |

Study 4 included concomitant metformin administration.

## **Structural Model**

- Two-compartment model with first-order absorption.
- Saturable binding in the central and peripheral compartments.
- Elimination from the unbound central drug pool.
- Intercompartmental distribution driven by unbound drug concentrations.
- Study-specific absorption rate constants.
- Study-specific relative bioavailability.
- Interindividual and interoccasion variability.

```mermaid
flowchart TD
    A["Absorption compartment"] -->|Ka| B["Central unbound drug"]
    B <-->|Qp| C["Peripheral unbound drug"]
    B <-->|Kd| D["Central bound drug"]
    C <-->|Kd| E["Peripheral bound drug"]
    B -->|CL| F["Elimination"]
    G["Body weight and study"] -.-> A
    H["Dose and study"] -.-> A
    I["DPP-4 activity, dose, age and sex"] -.-> D
    J["GGT"] -.-> F
```

## **Model Equations**

### **Absorption Compartment**

```math
\frac{dA_{GUT}}{dt}=-K_aA_{GUT}
```

At each oral dose administration:

```math
A_{GUT}(t^+)=A_{GUT}(t^-)+F_i\times Dose_{nmol}
```

### **Central Compartment**

```math
\frac{dA_{CENT}}{dt}
=
K_aA_{GUT}
-CL_iC_{u,c}
-Q_p(C_{u,c}-C_{u,p})
```

### **Peripheral Compartment**

```math
\frac{dA_{PERI}}{dt}
=
Q_p(C_{u,c}-C_{u,p})
```

Where:

- C(u,c): unbound central linagliptin concentration.
- C(u,p): unbound peripheral linagliptin concentration.
- CL: clearance associated with unbound drug.
- Qp: intercompartmental clearance.
- A(CENT): total central drug amount.
- A(PERI): total peripheral drug amount.

## **Saturable Binding Model**

Linagliptin binding is described using a saturable equilibrium binding relationship.

### **Central Compartment**

```math
C_{b,c}
=
\frac{B_{max,c}C_{u,c}}
{K_d+C_{u,c}}
```

Total central concentration:

```math
C_{tot,c}=C_{u,c}+C_{b,c}
```

Total central amount:

```math
A_{CENT}
=
V_cC_{u,c}
+
\frac{V_cB_{max,c}C_{u,c}}
{K_d+C_{u,c}}
```

### **Peripheral Compartment**

```math
C_{b,p}
=
\frac{(A_{max,p}/V_p)C_{u,p}}
{K_d+C_{u,p}}
```

Total peripheral amount:

```math
A_{PERI}
=
V_pC_{u,p}
+
\frac{A_{max,p}C_{u,p}}
{K_d+C_{u,p}}
```

### **Calculation of Unbound Concentration**

For a compartment with volume V, total drug amount A, and total binding capacity B:

```math
A=VC_u+\frac{BC_u}{K_d+C_u}
```

Rearranging gives:

```math
VC_u^2+(VK_d+B-A)C_u-AK_d=0
```

The non-negative solution is:

```math
C_u=
\frac{
-(VK_d+B-A)
+
\sqrt{(VK_d+B-A)^2+4VAK_d}
}
{2V}
```

For the central compartment:

```math
B=V_cB_{max,c}
```

For the peripheral compartment:

```math
B=A_{max,p}
```

### **Predicted Plasma Concentration**

```math
C_{pred}=\frac{A_{CENT}}{V_c}
```

The observed linagliptin plasma concentration corresponds to total central concentration.

## **Unit Conversion**

The molecular weight of linagliptin is approximately 472.54 g/mol.

All compartment amounts are expressed in nmol, whereas administered doses are generally reported in mg.

```math
Dose_{nmol}
=
\frac{Dose_{mg}\times10^6}{472.54}
```

For example, a 5 mg dose corresponds to:

```math
Dose_{nmol}
=
\frac{5\times10^6}{472.54}
\approx10581.96
```

Conversion of plasma concentration from nmol/L to ng/mL:

```math
C_{ng/mL}=C_{nmol/L}\times0.47254
```

The DOSE covariate remains expressed in mg.

## **Population PK Parameters**

The final population PK parameters were reconstructed from Table 4 of Retlich et al. (2015).

| Parameter | Description | Estimate | Unit |
|---|---|---:|---|
| F | Reference relative bioavailability | 1 (fixed) | — |
| Fstudy4 | Relative bioavailability multiplier for study 4 | 1.69 | — |
| KA1 | Absorption rate constant, study 1 | 0.933 | h⁻¹ |
| KA2 | Absorption rate constant, study 2 | 0.795 | h⁻¹ |
| KA34 | Absorption rate constant, studies 3 and 4 | 0.441 | h⁻¹ |
| Vc/F | Apparent central volume of distribution | 715 | L |
| Vp/F | Apparent peripheral volume of distribution | 1650 (fixed) | L |
| Qp/F | Apparent intercompartmental clearance | 412 (fixed) | L/h |
| CL/F | Apparent clearance of unbound drug | 258 | L/h |
| Bmax,c | Central binding capacity, male | 4.97 | nmol/L |
| Kd | Equilibrium dissociation constant | 0.0652 (fixed) | nmol/L |
| Amax,p/F | Peripheral binding capacity | 1650 (fixed) | nmol |

### **Covariate Effect Parameters**

| Parameter | Description | Estimate | Unit |
|---|---|---:|---|
| WT_F | Effect of body weight on F | -0.958 | % per kg |
| DOSE_KA | Effect of dose on KA | -6.51 | % per mg |
| GGT_CL | Effect of GGT on CL | -0.0339 | % per U/L |
| DPP_BMAX | Effect of baseline DPP-4 activity on Bmax,c | 0.00332 | % per RFU |
| DOSE_BMAX | Effect of dose on Bmax,c | 3.41 | % per mg |
| AGE_BMAX | Effect of age on Bmax,c | 0.561 | % per year |
| SEX_BMAX | Difference in Bmax,c between females and males | 0.457 | nmol/L |

### **Reference Covariate Values**

| Covariate | Reference Value | Unit |
|---|---:|---|
| Body weight | 88 | kg |
| Age | 60 | years |
| Dose | 5 | mg |
| GGT | 33 | U/L |
| Baseline DPP-4 activity | 12,497 | RFU |
| Sex | Male | — |

The reference body weight of 88 kg was retained as reported in the final PK model, although the study population median was 89 kg.

## **Covariates**

| Covariate | Associated PK Parameter | Relationship |
|---|---|---|
| Study | F | Categorical |
| Study | KA | Categorical |
| Body weight (WT) | F | Linear |
| Dose | KA | Linear |
| Gamma-glutamyl transferase (GGT) | CL/F | Linear |
| Baseline DPP-4 activity | Bmax,c | Linear |
| Dose | Bmax,c | Linear |
| Age | Bmax,c | Linear |
| Sex | Bmax,c | Additive categorical |

### **Relative Bioavailability**

```math
F_{study}
=
\begin{cases}
1, & Study=1,2,3\\
1.69, & Study=4
\end{cases}
```

```math
F_i=
F_{study}
\left[1-0.00958(WT_i-88)\right]
e^{\eta_{F,i}+\kappa_{F,io}}
```

F represents relative bioavailability rather than absolute bioavailability.

### **Absorption Rate Constant**

```math
K_{a,study}
=
\begin{cases}
0.933, & Study=1\\
0.795, & Study=2\\
0.441, & Study=3,4
\end{cases}
```

```math
K_{a,i}
=
K_{a,study}
\left[1-0.0651(Dose_i-5)\right]
e^{\eta_{KA,i}}
```

### **Individual Clearance**

```math
CL_i
=
258
\left[1-0.000339(GGT_i-33)\right]
e^{\eta_{CL,i}}
```

### **Individual Central Volume of Distribution**

```math
V_{c,i}=715e^{\eta_{Vc,i}}
```

### **Central Binding Capacity**

Sex is coded as:

- 0 = male
- 1 = female

```math
B_{sex,i}=4.97+0.457SEX_i
```

```math
B_{max,c,i}
=
B_{sex,i}
\left[1+0.0000332(DPP_i-12497)\right]
```

```math
\times
\left[1+0.0341(Dose_i-5)\right]
\left[1+0.00561(AGE_i-60)\right]
e^{\eta_{Bmax,i}}
```

Baseline DPP-4 activity is retained as a covariate affecting the central binding capacity in this PK-only reconstruction.

## **Interindividual Variability (IIV)**

Interindividual variability was described using exponential random effects.

```math
P_i=P_{TV}e^{\eta_i}
```

Conversion of reported CV (%) to variance:

```math
\omega^2=
\ln\left(1+\left(\frac{CV}{100}\right)^2\right)
```

| Parameter | Reported IIV (CV%) | Variance (ω²) |
|---|---:|---:|
| F | 47.4 | 0.2027 |
| CL/F | 27.5 | 0.0729 |
| KA | 76.4 | 0.4598 |
| Vc/F | 24.4 | 0.0578 |
| Bmax,c | 15.0 | 0.0223 |

No additional IIV was implemented for the remaining structural parameters.

### **Correlation Between PK Parameters**

The reported correlation coefficient between ETA_F and ETA_CL was -0.765.

```math
\rho_{F,CL}=-0.765
```

Covariance calculation:

```math
Cov(\eta_F,\eta_{CL})
=
-0.765\times\sqrt{0.2027}
\times\sqrt{0.0729}
```

```math
Cov(\eta_F,\eta_{CL})\approx-0.0930
```

| Random Effects | Correlation | Covariance |
|---|---:|---:|
| ETA_F and ETA_CL | -0.765 | -0.0930 |

### **Variance-Covariance Matrix**

The parameter order is F, CL, KA, Vc, and Bmax,c.

```math
\Omega=
\begin{bmatrix}
0.2027 & -0.0930 & 0 & 0 & 0\\
-0.0930 & 0.0729 & 0 & 0 & 0\\
0 & 0 & 0.4598 & 0 & 0\\
0 & 0 & 0 & 0.0578 & 0\\
0 & 0 & 0 & 0 & 0.0223
\end{bmatrix}
```

## **Interoccasion Variability (IOV)**

Interoccasion variability was reported for relative bioavailability.

| Parameter | Reported IOV (CV%) | Variance |
|---|---:|---:|
| F | 40.0 | 0.1484 |

```math
\omega^2_{IOV,F}
=
\ln(1+0.40^2)
=
0.1484
```

```math
\kappa_{F,io}\sim N(0,0.1484)
```

A separate random effect is assigned to each defined occasion for each individual.

```math
F_{io}
=
F_{TV,i}
e^{\eta_{F,i}+\kappa_{F,io}}
```

In this reconstruction, the occasion-specific random effect is supplied through the IOV_F variable in R and the IOVF variable in NONMEM.

IOV is disabled by default when this variable is set to zero.

## **Residual Unexplained Variability (RUV)**

The original analysis used a log-transformed concentration model with different residual variability estimates for studies 1–2 and studies 3–4.

```math
\ln(C_{obs,ij})
=
\ln(C_{pred,ij})+\epsilon_{ij}
```

Back-transformation to the original concentration scale gives:

```math
C_{obs,ij}
=
C_{pred,ij}e^{\epsilon_{ij}}
```

| Study | Reported Residual Variability (CV%) | Variance (σ²) |
|---|---:|---:|
| Studies 1 and 2 | 13.6 | 0.01833 |
| Studies 3 and 4 | 38.3 | 0.13688 |

Variance calculation for studies 1 and 2:

```math
\sigma^2_{12}
=
\ln(1+0.136^2)
=
0.01833
```

Variance calculation for studies 3 and 4:

```math
\sigma^2_{34}
=
\ln(1+0.383^2)
=
0.13688
```

## **Model Reconstruction and Simulation**

The Retlich PK model was reconstructed using the reported PK parameters in NONMEM and R with the mrgsolve package for single-dose and multiple-dose simulations, population concentration-time profiles, and derivation of systemic linagliptin exposure.

The nonlinear target-binding mechanism was retained to account for the concentration-dependent pharmacokinetics of linagliptin.

Both total and model-defined unbound linagliptin concentrations can be derived using the reconstructed model.

## **NONMEM Code**

```NONMEM
$PROBLEM RETLICH LINAGLIPTIN POPPK MODEL 2015

$INPUT ID TIME AMT DV EVID MDV CMT RATE
       WT AGE SEX GGT DPP DOSE STUDY IOVF

$DATA linagliptin_retlich_nonmem.csv IGNORE=@

$SUBROUTINES ADVAN13 TOL=9

$MODEL
COMP=(GUT,DEFDOSE)
COMP=(CENT,DEFOBS)
COMP=(PERI)

$PK

REFWT   = 88
REFAGE  = 60
REFGGT  = 33
REFDPP  = 12497
REFDOSE = 5

; Relative bioavailability

FTYP = 1

IF (STUDY.EQ.4) FTYP = THETA(1)

FTYP = FTYP*(1+THETA(2)/100*(WT-REFWT))

FREL = FTYP*EXP(ETA(1)+IOVF)

F1 = FREL

; Study-specific absorption

KATYP = THETA(5)

IF (STUDY.EQ.1) KATYP = THETA(3)
IF (STUDY.EQ.2) KATYP = THETA(4)

KA = KATYP*(1+THETA(6)/100*(DOSE-REFDOSE))
KA = KA*EXP(ETA(3))

; Distribution and clearance

VC = THETA(7)*EXP(ETA(4))

VP = THETA(8)

QP = THETA(9)

CL = THETA(10)*(1+THETA(11)/100*(GGT-REFGGT))
CL = CL*EXP(ETA(2))

; Central binding capacity

BMAX = THETA(12)+THETA(13)*SEX

BMAX = BMAX*(1+THETA(14)/100*(DPP-REFDPP))

BMAX = BMAX*(1+THETA(15)/100*(DOSE-REFDOSE))

BMAX = BMAX*(1+THETA(16)/100*(AGE-REFAGE))

BMAX = BMAX*EXP(ETA(5))

KD = THETA(17)

AMAX = THETA(18)

BTOT = BMAX*VC

$DES

; Unbound central concentration

AC = A(2)

IF (AC.LT.0) AC = 0

BC = VC*KD+BTOT-AC

DISC1 = BC*BC+4*VC*AC*KD

IF (BC.GE.0) THEN
  CUC = 2*AC*KD/(BC+SQRT(DISC1))
ELSE
  CUC = (SQRT(DISC1)-BC)/(2*VC)
ENDIF

; Unbound peripheral concentration

AP = A(3)

IF (AP.LT.0) AP = 0

BP = VP*KD+AMAX-AP

DISC2 = BP*BP+4*VP*AP*KD

IF (BP.GE.0) THEN
  CUP = 2*AP*KD/(BP+SQRT(DISC2))
ELSE
  CUP = (SQRT(DISC2)-BP)/(2*VP)
ENDIF

; Differential equations

DADT(1) = -KA*A(1)

DADT(2) = KA*A(1)-CL*CUC-QP*(CUC-CUP)

DADT(3) = QP*(CUC-CUP)

$ERROR

; Total plasma concentration (nmol/L)

IPRED = A(2)/VC

; Concentration in ng/mL

CPNG = IPRED*0.47254

; Study-specific lognormal residual variability

IF (STUDY.LE.2) THEN
  Y = IPRED*EXP(EPS(1))
ELSE
  Y = IPRED*EXP(EPS(2))
ENDIF

IRES = DV-IPRED

$THETA
(0,1.69)       ; 1: Relative F, study 4
-0.958         ; 2: WT effect on F
(0,0.933)      ; 3: KA, study 1
(0,0.795)      ; 4: KA, study 2
(0,0.441)      ; 5: KA, studies 3 and 4
-6.51          ; 6: Dose effect on KA
(0,715)        ; 7: Vc/F (L)
1650 FIX       ; 8: Vp/F (L)
412 FIX        ; 9: Qp/F (L/h)
(0,258)        ; 10: CL/F (L/h)
-0.0339        ; 11: GGT effect on CL
(0,4.97)       ; 12: Bmax,c (nmol/L)
0.457          ; 13: Sex effect on Bmax,c
0.00332        ; 14: DPP-4 effect on Bmax,c
3.41           ; 15: Dose effect on Bmax,c
0.561          ; 16: Age effect on Bmax,c
0.0652 FIX     ; 17: Kd (nmol/L)
1650 FIX       ; 18: Amax,p (nmol)

$OMEGA BLOCK(2)
0.2027
-0.0930 0.0729

$OMEGA
0.4598         ; ETA_KA
0.0578         ; ETA_VC
0.0223         ; ETA_BMAX

$SIGMA
0.01833        ; Studies 1 and 2
0.13688        ; Studies 3 and 4

$SIMULATION (123456) ONLYSIM

$TABLE ID TIME AMT DV EVID MDV CMT
IPRED CPNG IRES
WT AGE SEX GGT DPP DOSE STUDY IOVF
KA CL VC VP QP FREL BMAX KD AMAX
NOPRINT ONEHEADER NOAPPEND
FILE=linagliptin_retlich_tab.csv
```

### **NONMEM Dataset Requirements**

| Variable | Description | Unit |
|---|---|---|
| ID | Subject identifier | — |
| TIME | Time | h |
| AMT | Administered drug amount | nmol |
| DV | Total linagliptin concentration | nmol/L |
| EVID | Event identifier | — |
| MDV | Missing dependent variable indicator | — |
| CMT | Compartment identifier | — |
| RATE | Administration rate | nmol/h |
| WT | Body weight | kg |
| AGE | Age | years |
| SEX | 0 = male; 1 = female | — |
| GGT | Gamma-glutamyl transferase | U/L |
| DPP | Baseline DPP-4 activity | RFU |
| DOSE | Administered dose | mg |
| STUDY | Study identifier (1–4) | — |
| IOVF | Occasion-specific random effect on F | — |

The NONMEM implementation is intended for simulation on the original concentration scale rather than re-estimation of the original log-transformed dataset.

## **R Code**

```r
library(mrgsolve)
library(dplyr)
library(ggplot2)

linagliptin_pk <- '
$PROB
- Retlich et al. (2015) linagliptin PopPK model
- Two-compartment model with saturable binding
- DOI: 10.1007/s40262-014-0232-4

$PARAM @annotated
WT           : 88      : Body weight (kg)
AGE          : 60      : Age (years)
SEX          : 0       : 0 = male, 1 = female
GGT          : 33      : Gamma-glutamyl transferase (U/L)
DPP          : 12497   : Baseline DPP-4 activity (RFU)
DOSE         : 5       : Administered dose (mg)
STUDY        : 3       : Study identifier (1-4)
IOV_F        : 0       : Occasion-specific random effect on log-F

FREF         : 1       : Reference relative bioavailability
Fstudy4      : 1.69    : Relative F multiplier for study 4
WT_F         : -0.958  : WT effect on F (% per kg)
WTmed        : 88      : Reference WT (kg)

Ka1          : 0.933   : Absorption rate study 1 (1/h)
Ka2          : 0.795   : Absorption rate study 2 (1/h)
Ka34         : 0.441   : Absorption rate studies 3 and 4 (1/h)
doseKa       : -6.51   : Dose effect on KA (% per mg)
REF_DOSE     : 5       : Reference dose (mg)

Vc           : 715     : Apparent central volume (L)
Vp           : 1650    : Apparent peripheral volume (L)
Qp           : 412     : Intercompartmental clearance (L/h)
CL           : 258     : Apparent unbound clearance (L/h)

GGTmed       : 33      : Reference GGT (U/L)
GGT_CL       : -0.0339 : GGT effect on CL (% per U/L)

Bmax_male    : 4.97    : Male central binding capacity (nmol/L)
DPPmed       : 12497   : Reference DPP-4 activity (RFU)
TH_DPP_Bmax  : 0.00332 : DPP-4 effect on Bmax (% per RFU)
TH_DOSE_Bmax : 3.41    : Dose effect on Bmax (% per mg)
AGEmed       : 60      : Reference age (years)
TH_AGE_Bmax  : 0.561   : Age effect on Bmax (% per year)
TH_SEX_Bmax  : 0.457   : Female-male difference (nmol/L)

Kd           : 0.0652  : Equilibrium dissociation constant (nmol/L)
Amax         : 1650    : Peripheral binding capacity (nmol)
MW           : 472.54  : Molecular weight (g/mol)

$CMT @annotated
GUT  : Dosing/absorption compartment (nmol)
CENT : Total central drug amount (nmol)
PERI : Total peripheral drug amount (nmol)

$OMEGA @block @labels ETA_F ETA_CL
0.2027
-0.0930 0.0729

$OMEGA @labels ETA_KA ETA_VC ETA_BMAX
0.4598
0.0578
0.0223

$SIGMA @labels EPS_STUDY12 EPS_STUDY34
0.01833
0.13688

$GLOBAL

// Calculate the non-negative unbound concentration
// using a numerically stable quadratic solution.

double cunb(double Atot, double V, double Btot, double Kd) {

  if(Atot <= 0.0) {
    return 0.0;
  }

  double b = V*Kd + Btot - Atot;

  double disc = b*b + 4.0*V*Atot*Kd;

  double C;

  if(b >= 0.0) {

    C = 2.0*Atot*Kd/(b + sqrt(disc));

  } else {

    C = (sqrt(disc) - b)/(2.0*V);

  }

  return C;
}

$MAIN

// Convert percentage covariate effects to fractions.

double wtF   = WT_F/100.0;
double dKa   = doseKa/100.0;
double ggtCL = GGT_CL/100.0;
double dppB  = TH_DPP_Bmax/100.0;
double doseB = TH_DOSE_Bmax/100.0;
double ageB  = TH_AGE_Bmax/100.0;

// Study-specific absorption rate constant.

double KAtyp = Ka34;

if(STUDY == 1) {

  KAtyp = Ka1;

} else if(STUDY == 2) {

  KAtyp = Ka2;

}

// Study-specific relative bioavailability.

double Ftyp = FREF;

if(STUDY == 4) {

  Ftyp = FREF*Fstudy4;

}

// Individual relative bioavailability.

double Fi = Ftyp *
            (1.0 + wtF*(WT - WTmed)) *
            exp(ETA_F + IOV_F);

// Individual absorption rate constant.

double KAi = KAtyp *
             (1.0 + dKa*(DOSE - REF_DOSE)) *
             exp(ETA_KA);

// Individual clearance and distribution.

double CLi = CL *
             (1.0 + ggtCL*(GGT - GGTmed)) *
             exp(ETA_CL);

double VCi = Vc*exp(ETA_VC);

double VPi = Vp;

double QPi = Qp;

// Individual central binding capacity.

double BmaxCi = (Bmax_male + TH_SEX_Bmax*SEX) *
                (1.0 + dppB*(DPP - DPPmed)) *
                (1.0 + doseB*(DOSE - REF_DOSE)) *
                (1.0 + ageB*(AGE - AGEmed)) *
                exp(ETA_BMAX);

double Bmax_tot = BmaxCi*VCi;

// Apply relative bioavailability at dose administration.

F_GUT = Fi;

$ODE

// Unbound concentrations.

double Ccu_ode = cunb(CENT, VCi, Bmax_tot, Kd);

double Cpu_ode = cunb(PERI, VPi, Amax, Kd);

// Differential equations.

dxdt_GUT = -KAi*GUT;

dxdt_CENT = KAi*GUT
            - CLi*Ccu_ode
            - QPi*(Ccu_ode - Cpu_ode);

dxdt_PERI = QPi*(Ccu_ode - Cpu_ode);

$TABLE

// Model-defined unbound concentrations (nmol/L).

double Ccu = cunb(CENT, VCi, Bmax_tot, Kd);

double Cpu = cunb(PERI, VPi, Amax, Kd);

// Bound concentrations (nmol/L).

double Ccb = BmaxCi*Ccu/(Kd + Ccu);

double Cpb = (Amax/VPi)*Cpu/(Kd + Cpu);

// Total central plasma concentration (nmol/L).

double Ctot = CENT/VCi;

double IPRED = Ctot;

// Conversion to ng/mL.

double CP_ngmL = IPRED*MW/1000.0;

double CU_ngmL = Ccu*MW/1000.0;

// Study-specific lognormal residual variability.

double DV;

if(STUDY <= 2) {

  DV = IPRED*exp(EPS_STUDY12);

} else {

  DV = IPRED*exp(EPS_STUDY34);

}

double DV_ngmL = DV*MW/1000.0;

$CAPTURE
IPRED DV Ctot CP_ngmL DV_ngmL
Ccu Cpu Ccb Cpb CU_ngmL
KAi Fi CLi VCi VPi QPi BmaxCi
WT AGE SEX GGT DPP DOSE STUDY IOV_F
'

mod <- mcode("linagliptin_retlich_pk", linagliptin_pk)
```

## **Simulation Example**

### **Single-Dose Administration**

```r
dose_mg <- 5

dose_nmol <- dose_mg*1e6/472.54

mod_typical <- mod %>%
  param(DOSE = dose_mg, STUDY = 3, IOV_F = 0) %>%
  zero_re()

dose_event <- ev(
  amt = dose_nmol,
  cmt = 1
)

out <- mod_typical %>%
  mrgsim(
    events = dose_event,
    end = 168,
    delta = 0.25
  ) %>%
  as_tibble()

ggplot(out, aes(time, CP_ngmL)) +
  geom_line(linewidth = 1, color = "steelblue") +
  labs(
    x = "Time (h)",
    y = "Linagliptin concentration (ng/mL)"
  ) +
  theme_classic()
```

### **Multiple-Dose Administration**

```r
dose_event <- ev(
  amt = 5*1e6/472.54,
  cmt = 1,
  ii = 24,
  addl = 13
)

out_md <- mod_typical %>%
  mrgsim(
    events = dose_event,
    end = 336,
    delta = 0.25
  ) %>%
  as_tibble()

ggplot(out_md, aes(time, CP_ngmL)) +
  geom_line(linewidth = 1, color = "steelblue") +
  labs(
    x = "Time (h)",
    y = "Linagliptin concentration (ng/mL)"
  ) +
  theme_classic()
```

### **Simulation of Interoccasion Variability**

When simulating IOV, generate an independent random effect for each defined occasion within each individual.

```r
set.seed(123)

occasion_data <- data.frame(
  ID = c(1, 1, 2, 2),
  OCC = c(1, 2, 1, 2)
) %>%
  mutate(
    IOV_F = rnorm(
      n(),
      mean = 0,
      sd = sqrt(0.1484)
    )
  )
```

The occasion-specific random effects can be merged with the simulation dataset according to ID and OCC.

A single ETA per individual should not be used to represent interoccasion variability across all occasions.

## **Note**

- This reconstruction describes only the PK component of the original publication. The pharmacodynamic model of DPP-4 inhibition is not implemented.

- Linagliptin exhibits nonlinear pharmacokinetics associated with saturable target binding. A conventional linear two-compartment model would not reproduce this concentration-dependent behavior.

- Several structural parameters, including peripheral volume, intercompartmental clearance, equilibrium dissociation constant, and peripheral binding capacity, were fixed in the original model.

- The original study retained the effects of GGT and sex in the final model because of convergence considerations during covariate model development.

- No renal function covariate was retained in the final PK model. This does not establish the absence of a renal function effect in all patient populations.

- Study-specific differences in relative bioavailability and absorption rate may reflect differences in formulation, study design, or concomitant treatment.

- The study-specific and linear covariate effects should be interpreted within the ranges investigated in the original publication. Extrapolation beyond these ranges may produce physiologically implausible parameter values.

- Baseline DPP-4 activity is required for individualization of central binding capacity. When this information is unavailable, the reference value of 12,497 RFU may be used for reference-population simulations.

- Interoccasion variability requires explicit occasion definitions. The original occasion structure has not been independently reproduced in this implementation.

- The reconstructed model has not been independently validated against the original patient-level dataset.

Updated 12/15/2026, by Merilyn.

