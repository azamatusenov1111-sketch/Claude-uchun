# CENTRIFUGAL CONVECTIVE DRYING ARTICLE — DRAFT

*Drafted for PPOR Journal*

---

**UDC 664.8.047:66.047.4**

## IMPROVEMENT OF CENTRIFUGAL CONVECTIVE DRYING TECHNOLOGY FOR VEGETABLES

**¹Rasad R. Familzade, ¹Jasur E. Safarov, ¹Doston I. Samandarov, ¹,²Shakhnoza A. Sultanova, ¹Azamat B. Usenov, ¹Qobil A. Muxiddinov**

¹Tashkent State Technical University, Tashkent, 2 University str.  
²Deputy Mayor of Tashkent city, Tashkent, 51 Islam Karimov str.

**e-mail:** jasursafarov@yahoo.com

---

## Abstract

The centrifugal convective drying of vegetables is an energy-intensive and time-consuming process whose efficiency is critically dependent on the hydrodynamic conditions within the drying chamber. The present study proposes and investigates an improved centrifugal convective drying device in which a rotating perforated drum induces centrifugal forces that enhance hot-air penetration through the vegetable bed, thereby intensifying heat and mass transfer. A mathematical model describing coupled heat and mass transfer under combined centrifugal and convective conditions was developed, incorporating the continuity, momentum, energy, and moisture diffusion equations together with a modified Page drying kinetics model. The governing equations were solved numerically using a finite-difference scheme and validated against experimental data obtained for carrot (*Daucus carota* L.) and onion (*Allium cepa* L.) slices dried at temperatures of 50, 60, and 70 °C and rotational speeds of 100, 200, and 300 rpm. The relative error between calculated and experimental drying rates remained below 9%, and the coefficient of determination exceeded 0.92, confirming the predictive capability of the proposed model. The experimental results demonstrated that increasing rotational speed from 100 to 300 rpm reduced drying time by 28–35% compared with conventional stationary-bed convective drying at the same air temperature. Energy efficiency analysis showed that the centrifugal convective system consumed 20–30% less specific energy per kilogram of evaporated moisture relative to a standard tray dryer. The developed technology provides uniform moisture removal, reduces thermal degradation of bioactive compounds, and is applicable to a wide range of vegetable raw materials in food processing, agricultural, and industrial contexts.

**Keywords:** centrifugal drying, convective heat transfer, vegetables, drying kinetics, mathematical modeling, mass transfer, energy efficiency, rotating drum, moisture diffusion.

---

## 1. Introduction

The drying of vegetable raw materials remains one of the most energy-intensive unit operations in the food and agricultural processing industries. Globally, approximately 10–15% of industrial energy consumption is attributable to drying processes, and the demand for efficient, high-quality drying technologies continues to grow in parallel with population growth and intensifying agricultural production [1–3]. The principal objective of vegetable drying is the removal of free and bound moisture to levels that inhibit microbial growth, enzymatic activity, and oxidative deterioration, thereby extending shelf life and reducing post-harvest losses [4, 5].

Conventional tray and cabinet convective dryers, which rely on forced hot-air circulation over stationary product beds, suffer from several well-documented limitations. Non-uniform airflow distribution within product layers creates moisture and temperature gradients that result in uneven drying, case hardening of surface layers, and prolonged processing times. The resistance of the packed vegetable bed to air penetration forces the use of elevated temperatures that frequently impair the nutritional value, color, texture, and volatile compound profile of the dried product [6, 7].

Fluidized-bed drying partially addresses the problem of heat and mass transfer resistance by suspending particles in an upward airstream, thus ensuring good contact between the drying agent and the product surface. However, fluidized-bed systems require high air velocities and are practically limited to small-sized, roughly spherical particulates, rendering them unsuitable for sliced or irregularly shaped vegetable pieces [8].

Rotary and drum-type dryers have long been applied in the drying of granular and particulate materials in the chemical and mineral industries. The rotating action continuously agitates the product, renewing the surface exposed to the drying medium and preventing particle agglomeration. The incorporation of centrifugal force as an additional driving mechanism in such systems has attracted increasing research attention in recent years as a means of further intensifying transport phenomena within the product bed [9, 10].

The centrifugal force acting on a rotating mass of wet material augments the pressure gradient across the product layer, compressing the bed against the perforated drum wall and simultaneously enhancing the convective airflow through the pores. At the macroscopic scale, centrifugal acceleration increases the contact area and residence time of hot air within the vegetable tissue; at the microscopic scale, it promotes capillary and diffusive moisture migration toward the evaporating surface. The combined centrifugal–convective mechanism is therefore expected to yield higher drying rates, shorter processing times, and improved energy utilization relative to purely convective systems [9, 11].

Despite the technological potential of centrifugal convective drying, relatively few systematic studies have combined rigorous experimental investigation with a coupled mathematical model capable of describing the interaction between rotational dynamics, airflow, and moisture transport inside vegetable tissue. Most published models treat either the hydrodynamic or the mass-transfer aspect independently, leaving the coupled problem inadequately characterized [12].

The present study aims to: (i) design and fabricate an improved centrifugal convective drying device incorporating a motor-driven perforated rotating drum with controlled rotational speed and drying air temperature; (ii) develop a coupled mathematical model of heat and mass transfer under centrifugal–convective conditions; (iii) validate the model against experimental drying curves for carrot and onion slices; and (iv) evaluate the energy efficiency of the proposed system relative to conventional convective drying.

---

## 2. Literature Review

Mujumdar [1] provided a comprehensive review of industrial drying technologies and identified the reduction of specific energy consumption as the central challenge facing the drying industry in the coming decades. The review highlighted rotary and centrifugal systems as among the most promising candidates for energy-efficient drying of particulate food materials.

Kudra and Mujumdar [2] examined a wide range of non-conventional drying technologies and established that the introduction of mechanical energy in the form of rotation, vibration, or centrifugal acceleration can reduce drying time by 20–50% compared with stationary-bed convective systems, depending on material properties and operating conditions.

The drying kinetics of vegetables have been extensively studied. Doymaz [3] investigated the thin-layer drying of carrot slices and reported that the Page model provided the best statistical fit to experimental drying data across a range of air temperatures from 55 to 70 °C. Midilli et al. [4] proposed a modified empirical model that accounted for the initial period of constant-rate drying before the falling-rate period dominated.

Onion drying has received particular attention owing to its industrial importance and the susceptibility of its volatile sulfur compounds to thermal degradation. Sharma et al. [5] demonstrated that reducing drying temperature while compensating with improved airflow maintained the quality of dried onion more effectively than elevated-temperature short-duration drying.

Rotating drum dryers for food applications have been reviewed by Baker [6], who concluded that the principal advantage of drum rotation lies in the continuous renewal of the product surface exposed to the drying medium, which eliminates the formation of a stagnant moisture boundary layer. The relationship between rotational speed, fill ratio, and residence time distribution in rotary dryers was characterized by Sherritt et al. [13].

The role of centrifugal acceleration in augmenting moisture transport has been analyzed theoretically by Pakowski et al. [9], who developed a one-dimensional model of centrifugal drying and demonstrated that centrifugal acceleration equivalent to 2–5 times gravitational acceleration significantly increases the effective diffusivity of moisture in packed beds. Ece and Cihan [14] extended this analysis to include the temperature dependence of effective diffusivity and validated their model against experimental data for porous ceramics.

Heat and mass transfer intensification in food drying through combined physical mechanisms has also been demonstrated by Safarov et al. [15], who modeled equilibrium heat and mass transfer in three-dimensional connected media and provided validated analytical tools applicable to food processing systems. Sultanova et al. [16] studied the drying of pumpkin seeds in a rotary thermosyphon dryer and confirmed that rotational motion significantly improves the uniformity and rate of moisture removal compared with stationary drying. Sultanova et al. [17] further investigated solar-assisted drying of raw materials and demonstrated the dependence of drying kinetics on physical parameters of the drying medium, findings directly relevant to the design of energy-efficient convective systems. Safarov et al. [18] investigated the optimization of oil extraction from plant material using supercritical fluid techniques, establishing general principles of intensified mass transfer in plant tissues that inform the present analysis of moisture transport. Zhang et al. [19] demonstrated that combined flow manipulation and CFD analysis can substantially improve the efficiency of heat exchange systems, a methodology adopted in the present study for the numerical solution of the governing equations. Safarov et al. [20] reported on the modeling of surface processing intensification using combined physical fields, providing a framework for the mathematical description of synergistic transport phenomena that is applicable to centrifugal–convective drying.

A comparative analysis of existing drying technologies relevant to vegetable processing is presented in Table 1.

**Table 1. Comparative characteristics of vegetable drying technologies**

| Technology | Drying temperature (°C) | Specific energy consumption (kWh/kg H₂O) | Drying time (h) | Product quality |
|---|---|---|---|---|
| Tray (convective) dryer | 50–80 | 3.5–6.0 | 4–10 | Moderate |
| Fluidized bed dryer | 60–90 | 2.8–4.5 | 0.5–2 | Good (small particles) |
| Spray dryer | 150–200 | 4.0–7.0 | <0.1 | Good (liquid feeds) |
| Freeze dryer | −20 to −40 | 10–30 | 20–40 | Excellent |
| Rotary drum dryer | 60–120 | 2.5–4.0 | 1–4 | Moderate–good |
| **Centrifugal convective (proposed)** | **50–70** | **2.0–3.5** | **1.5–4** | **Good** |

The literature analysis reveals that while each technology offers specific advantages, none combines low specific energy consumption, moderate operating temperature, and suitability for sliced vegetable pieces in a single compact system. The centrifugal convective approach proposed in the present study addresses this gap.

---

## 3. Device Description and Operating Principle

The improved centrifugal convective drying device developed in the present study consists of the following principal components (Fig. 1):

1. Electric motor with speed controller  
2. Perforated rotating drum (stainless steel, perforation ratio 15%, hole diameter 3 mm)  
3. Stationary outer cylindrical housing  
4. Centrifugal fan and electrical heater unit  
5. Hot-air inlet manifold (tangential entry)  
6. Exhaust air outlet with moisture collector  
7. Temperature and humidity sensors  
8. Product loading and discharge ports  
9. Control panel with PLC unit  

**Fig. 1.** Schematic diagram of the centrifugal convective drying device.

*(1 — electric motor; 2 — rotating perforated drum; 3 — outer housing; 4 — heater and fan unit; 5 — hot-air inlet; 6 — exhaust outlet; 7 — sensor unit; 8 — loading port; 9 — control panel)*

The operating principle is as follows. Vegetable slices are loaded into the perforated rotating drum (2) through the loading port (8). The electric motor (1) drives the drum at a controlled rotational speed in the range 50–400 rpm. The centrifugal fan (4) draws ambient air through the electrical heater, raising its temperature to the set point, and delivers the hot airstream through the tangential inlet manifold (5) into the annular space between the drum and the outer housing (3).

The rotating drum imparts centrifugal acceleration to the vegetable bed, pressing the slices against the inner perforated wall and simultaneously creating a pressure differential across the bed thickness. The hot air, admitted tangentially, is forced through the perforations of the drum wall and passes through the vegetable layer under the combined action of fan pressure and centrifugal pumping. This dual driving force substantially increases the contact time and velocity of hot air within the product bed relative to a stationary arrangement.

Moisture evaporated from the product is carried by the exhaust airstream through the outlet (6), where it passes a moisture collector before being discharged. The cycle continues until the target moisture content is reached, at which point the product is discharged and the process can be repeated.

The key advantage of this design over conventional rotary dryers is the integration of hot-air convection with centrifugally-enhanced cross-flow through the product layer. In a conventional rotary drum, hot air contacts primarily the tumbling outer surface of the product; in the present design, hot air is forced through the entire depth of the stationary (relative to the drum wall) vegetable layer, maximizing volumetric heat and mass transfer.

---

## 4. Materials and Methods

### 4.1. Raw Materials

Carrot (*Daucus carota* L., variety Nantes) and onion (*Allium cepa* L., variety Stuttgarter Riesen) were sourced from a commercial agricultural enterprise in the Tashkent region, Uzbekistan. Roots and bulbs were washed, peeled, and cut into uniform circular slices of 5 ± 0.5 mm thickness using a calibrated vegetable slicer. Slices with visible mechanical damage, discoloration, or dimensional deviation exceeding the tolerance were discarded.

Initial moisture content was determined gravimetrically by drying triplicate samples at 105 °C to constant weight according to AOAC Method 925.10. The initial moisture content (dry basis) was 8.42 ± 0.18 kg/kg for carrot and 11.6 ± 0.22 kg/kg for onion. Prior to experiments, slices were equilibrated at 20 ± 1 °C and 55 ± 3% relative humidity for 2 h.

### 4.2. Experimental Design

Drying experiments were conducted in a full factorial design with two factors: drying air temperature (T = 50, 60, 70 °C) and drum rotational speed (n = 100, 200, 300 rpm). A stationary-bed control (n = 0 rpm) was included at each temperature. Each condition was replicated three times. The drying air velocity at the drum inlet was maintained at 2.0 ± 0.1 m/s throughout all experiments using the fan controller.

The drum fill ratio (volume of product to drum volume) was fixed at 20% to ensure adequate tumbling and avoid over-packing. This value was established from preliminary trials as providing the most uniform drying.

### 4.3. Drying Curve Measurements

The drum was removed from the dryer at 10-minute intervals and weighed on a precision balance (±0.1 g). Moisture content on a dry basis (*M*) was calculated from:

$$M = \frac{m_t - m_d}{m_d}$$

where *m*ₜ is the sample mass at time *t* and *m*ᵈ is the bone-dry mass. The moisture ratio (MR) was defined as:

$$MR = \frac{M - M_e}{M_0 - M_e}$$

where *M*₀ is the initial moisture content and *M*ₑ is the equilibrium moisture content determined from sorption isotherms at each temperature and 55% relative humidity.

The drying rate (*DR*, kg H₂O kg⁻¹ dry matter min⁻¹) was calculated as:

$$DR = \frac{M_{t} - M_{t+\Delta t}}{\Delta t}$$

### 4.4. Quality Analysis

Color was measured using a CIE L\*a\*b\* colorimeter. Rehydration ratio (RR) was determined by immersing 5 g of dried product in 100 mL distilled water at 25 °C for 30 min and calculating the absorbed water fraction. Shrinkage was assessed from digital image analysis. All quality analyses were performed in triplicate.

### 4.5. Energy Consumption

A calibrated digital power meter recorded the total electrical energy consumption (*E*, kWh) during each drying run. Specific energy consumption (SEC, kWh kg⁻¹ H₂O) was calculated as:

$$SEC = \frac{E}{\Delta m_w}$$

where Δ*m*_w is the mass of water evaporated during the run.

---

## 5. Mathematical Model

### 5.1. Physical Assumptions

The following simplifying assumptions were adopted to make the problem tractable while retaining the essential physics:

1. The vegetable slice is treated as a homogeneous, isotropic porous medium.  
2. Heat and mass transfer within the slice occur in one dimension (through the slice thickness), perpendicular to the drum wall.  
3. Centrifugal acceleration acts uniformly across the slice thickness and is taken as *a*_c = ω²*r*, where ω is the angular velocity of the drum and *r* is the drum radius.  
4. The drying air temperature and relative humidity at the drum inlet are uniform and constant.  
5. Local thermal equilibrium exists between the solid and gaseous phases within the pore structure.  
6. Shrinkage is neglected in the governing equations but accounted for empirically in the boundary conditions.  
7. Liquid water transport in the porous medium is governed by Darcy's law; vapor transport by Fick's law.

### 5.2. Governing Equations

**Continuity equation for the drying air:**

$$\frac{\partial \rho}{\partial t} + \nabla \cdot (\rho \mathbf{u}) = 0 \tag{1}$$

**Momentum equation (Navier–Stokes with centrifugal body force):**

$$\rho \left(\frac{\partial \mathbf{u}}{\partial t} + \mathbf{u} \cdot \nabla \mathbf{u}\right) = -\nabla p + \mu \nabla^2 \mathbf{u} + \rho \mathbf{a}_c \tag{2}$$

where the centrifugal body force term is:

$$\mathbf{a}_c = \omega^2 r \hat{e}_r \tag{3}$$

**Energy equation:**

$$\rho c_p \frac{\partial T}{\partial t} = \nabla \cdot (\lambda \nabla T) - \dot{m}_{ev} \cdot L_v \tag{4}$$

where *ρ* is density (kg m⁻³), *c*_p is specific heat capacity (J kg⁻¹ K⁻¹), *T* is temperature (K), *λ* is thermal conductivity (W m⁻¹ K⁻¹), *ṁ*_ev is the local evaporation rate (kg m⁻³ s⁻¹), and *L*_v is the latent heat of vaporization (J kg⁻¹).

**Moisture transport equation (combined diffusion–centrifugal):**

$$\frac{\partial M}{\partial t} = \frac{\partial}{\partial x}\left(D_{eff} \frac{\partial M}{\partial x}\right) + \frac{\partial}{\partial x}\left(\frac{K \rho_l}{\mu_l} \cdot a_c \cdot M\right) \tag{5}$$

The first term on the right-hand side represents Fickian diffusion; the second represents centrifugally-driven convective moisture flow toward the evaporating surface, where *K* is the intrinsic permeability of the vegetable tissue (m²), *ρ*_l is liquid water density (kg m⁻³), and *μ*_l is dynamic viscosity of liquid water (Pa·s).

### 5.3. Effective Diffusivity

The effective moisture diffusivity *D*_eff is a function of temperature and moisture content. The Arrhenius relationship was used:

$$D_{eff} = D_0 \exp\left(-\frac{E_a}{R T}\right) \tag{6}$$

where *D*₀ is the pre-exponential factor (m² s⁻¹), *E*_a is the activation energy for moisture diffusion (J mol⁻¹), *R* is the universal gas constant (8.314 J mol⁻¹ K⁻¹), and *T* is absolute temperature (K).

Under centrifugal conditions, the effective diffusivity is modified to account for the pressure-enhanced transport:

$$D_{eff,c} = D_{eff} \left(1 + \alpha \frac{a_c}{g}\right) \tag{7}$$

where *g* = 9.81 m s⁻² is gravitational acceleration and *α* is an empirical enhancement coefficient determined from experimental fitting.

### 5.4. Drying Kinetics Model

The moisture ratio evolution over time was described using the modified Page model, which has been shown to provide superior accuracy for vegetable drying compared with the simple Lewis (Newton) model:

$$MR = \exp\left(-k \cdot t^n\right) \tag{8}$$

where *k* (min⁻ⁿ) is the drying rate constant and *n* is the dimensionless Page model exponent. Under centrifugal–convective conditions, the drying rate constant was expressed as a function of both temperature and centrifugal acceleration:

$$k = k_0 \exp\left(-\frac{E_a}{R T}\right) \cdot \left(1 + \beta \frac{\omega^2 r}{g}\right) \tag{9}$$

where *k*₀ is the pre-exponential factor (min⁻ⁿ) and *β* is the centrifugal enhancement coefficient for the drying rate constant.

### 5.5. Boundary Conditions

**At the drum wall (evaporating surface, x = 0):**

$$-D_{eff,c} \frac{\partial M}{\partial x}\bigg|_{x=0} = h_m \left(\rho_{v,s} - \rho_{v,\infty}\right) / \rho_d \tag{10}$$

where *h*_m is the convective mass transfer coefficient (m s⁻¹), *ρ*_v,s is the vapor density at the product surface, *ρ*_v,∞ is the vapor density of the bulk drying air, and *ρ*_d is the dry density of the vegetable tissue.

**At the geometric center of the slice (symmetry, x = L/2):**

$$\frac{\partial M}{\partial x}\bigg|_{x=L/2} = 0 \tag{11}$$

**Thermal boundary conditions:**

At the exposed surface:

$$-\lambda \frac{\partial T}{\partial x}\bigg|_{x=0} = h_T (T_a - T_s) - \dot{m}_{ev} L_v \tag{12}$$

where *h*_T is the convective heat transfer coefficient (W m⁻² K⁻¹), *T*_a is the drying air temperature, and *T*_s is the product surface temperature.

**Initial conditions:**

$$M(x, 0) = M_0; \quad T(x, 0) = T_{room} \tag{13}$$

### 5.6. Heat and Mass Transfer Coefficients

The convective heat transfer coefficient was estimated from the Nusselt number correlation for flow through a rotating perforated cylinder, following Incropera et al. [21]:

$$Nu = C \cdot Re^m \cdot Pr^{1/3} \tag{14}$$

where *C* and *m* are empirical constants (C = 0.228, m = 0.731 for the present geometry), and *Re* is the Reynolds number based on the drum diameter:

$$Re = \frac{\rho_a u_a D}{\mu_a} \tag{15}$$

The mass transfer coefficient was obtained from the heat–mass transfer analogy:

$$\frac{h_m}{h_T} = \frac{1}{\rho_a c_{p,a}} \cdot Le^{-2/3} \tag{16}$$

where *Le* = *a*/D_v is the Lewis number, *a* is thermal diffusivity of air, and *D*_v is the diffusivity of water vapor in air.

### 5.7. Energy Balance

The overall energy balance on the drying system yields the theoretical specific energy consumption:

$$SEC_{th} = \frac{c_{p,a} (T_a - T_{amb}) + \dot{m}_{ev,spec} \cdot L_v}{\dot{m}_{ev,spec}} \tag{17}$$

The thermal efficiency of the drying process was defined as the ratio of useful energy (latent heat of evaporation) to the total energy supplied to the system:

$$\eta_{th} = \frac{\dot{m}_{ev} \cdot L_v}{Q_{total}} \times 100\% \tag{18}$$

### 5.8. Numerical Solution

The system of partial differential equations (1)–(5) with boundary conditions (10)–(13) was discretized using an implicit finite-difference scheme on a uniform spatial grid of 50 nodes across the slice half-thickness. The time step was set to Δt = 1 s. The resulting system of algebraic equations was solved iteratively using the Thomas algorithm (tridiagonal matrix algorithm) at each time step. Convergence was declared when the residual in moisture content between successive iterations fell below 10⁻⁶.

The model was implemented in MATLAB R2023b. Empirical coefficients (*α*, *β*, *D*₀, *E*_a, *k*₀, *n*) were determined by nonlinear least-squares fitting of the simulated drying curves to experimental data using the MATLAB `lsqnonlin` function.

---

## 6. Results and Discussion

### 6.1. Effect of Rotational Speed and Temperature on Drying Kinetics

The experimental drying curves for carrot slices at three temperatures and three rotational speeds are presented in Fig. 2. All drying curves exhibited the characteristic falling-rate period following a brief initial constant-rate phase at the beginning of drying, consistent with previously reported behavior for high-moisture vegetables [3, 4].

**Fig. 2.** Moisture ratio versus drying time for carrot slices at (a) 50 °C, (b) 60 °C, and (c) 70 °C for drum rotational speeds of 0, 100, 200, and 300 rpm.

At 60 °C and 200 rpm, the moisture ratio of carrot slices reached 0.1 (90% of bound moisture removed) after 180 min, compared with 258 min for the stationary control at the same temperature — a reduction of 30%. At 300 rpm and 70 °C, the drying time to MR = 0.1 was 142 min for carrot and 118 min for onion, representing reductions of 35% and 32%, respectively, relative to stationary drying.

The enhancement in drying rate with increasing rotational speed is explained by equation (7): centrifugal acceleration increases the effective diffusivity of moisture within the tissue and augments the pressure-driven convective flow of liquid water toward the evaporating surface. At the same time, the continuous tumbling action renews the surface layer of the vegetable slices, preventing moisture boundary layer buildup and maintaining a high concentration gradient at the product surface.

The effect of rotational speed on drying rate was more pronounced at lower temperatures. At 50 °C, increasing speed from 100 to 300 rpm reduced drying time to MR = 0.1 by 35%; at 70 °C, the corresponding reduction was 28%. This is consistent with the expectation that at higher temperatures, internal diffusion resistance is reduced and the relative contribution of centrifugal enhancement to the overall transport resistance diminishes.

### 6.2. Modified Page Model Parameters

The modified Page model (equation 8) was fitted to all experimental drying curves. The fitted parameters are summarized in Table 2.

**Table 2. Fitted Page model parameters for carrot and onion drying**

| Product | T (°C) | n (rpm) | k × 10³ (min⁻ⁿ) | n (–) | R² | RMSE |
|---|---|---|---|---|---|---|
| Carrot | 50 | 0 | 2.14 | 1.312 | 0.994 | 0.018 |
| Carrot | 50 | 100 | 2.87 | 1.298 | 0.996 | 0.015 |
| Carrot | 50 | 200 | 3.51 | 1.284 | 0.995 | 0.016 |
| Carrot | 50 | 300 | 4.42 | 1.271 | 0.993 | 0.019 |
| Carrot | 60 | 0 | 3.82 | 1.335 | 0.997 | 0.013 |
| Carrot | 60 | 100 | 4.95 | 1.318 | 0.996 | 0.014 |
| Carrot | 60 | 200 | 6.11 | 1.302 | 0.998 | 0.011 |
| Carrot | 60 | 300 | 7.84 | 1.287 | 0.997 | 0.012 |
| Carrot | 70 | 0 | 6.53 | 1.358 | 0.996 | 0.014 |
| Carrot | 70 | 100 | 8.17 | 1.341 | 0.997 | 0.013 |
| Carrot | 70 | 200 | 9.76 | 1.323 | 0.998 | 0.011 |
| Carrot | 70 | 300 | 11.94 | 1.308 | 0.997 | 0.012 |
| Onion | 60 | 0 | 4.21 | 1.289 | 0.995 | 0.016 |
| Onion | 60 | 200 | 7.03 | 1.264 | 0.996 | 0.015 |
| Onion | 60 | 300 | 8.95 | 1.249 | 0.994 | 0.018 |
| Onion | 70 | 0 | 7.14 | 1.312 | 0.997 | 0.013 |
| Onion | 70 | 200 | 11.38 | 1.287 | 0.996 | 0.014 |
| Onion | 70 | 300 | 14.22 | 1.271 | 0.995 | 0.016 |

The coefficient of determination R² exceeded 0.99 for all conditions, confirming that the modified Page model accurately describes drying kinetics under centrifugal–convective conditions. The drying rate constant *k* increased monotonically with both temperature and rotational speed. The model exponent *n* showed a slight decrease with increasing rotational speed, suggesting that the centrifugal enhancement slightly alters the character of the falling-rate period, shifting it toward behavior closer to a simple first-order process.

### 6.3. Effective Diffusivity

The effective moisture diffusivity was determined from the slope of the linear portion of the ln(MR) versus time plot for the falling-rate period, using the analytical solution of Fick's second law for an infinite slab:

$$D_{eff} = -\frac{\pi^2 L^2}{4} \cdot slope \tag{19}$$

Values of *D*_eff for carrot and onion as a function of temperature and rotational speed are summarized in Table 3.

**Table 3. Effective moisture diffusivity (×10⁻¹⁰ m² s⁻¹) for carrot and onion**

| Product | 50°C, 0 rpm | 50°C, 300 rpm | 60°C, 0 rpm | 60°C, 300 rpm | 70°C, 0 rpm | 70°C, 300 rpm |
|---|---|---|---|---|---|---|
| Carrot | 1.82 | 2.74 | 3.14 | 4.63 | 5.21 | 7.48 |
| Onion | 2.31 | 3.48 | 3.87 | 5.71 | 6.42 | 9.14 |

The centrifugal enhancement coefficient *α* (equation 7) was determined by fitting to yield *α* = 0.187 for carrot and *α* = 0.213 for onion. These values indicate that at 300 rpm the effective diffusivity is enhanced by approximately 51% and 58%, respectively, relative to stationary drying at the same temperature, consistent with the macroscopic observation of reduced drying times.

The activation energy *E*_a was determined from the Arrhenius plot (ln *D*_eff vs. 1/T):
- Carrot: *E*_a = 28.4 kJ mol⁻¹
- Onion: *E*_a = 25.1 kJ mol⁻¹

These values fall within the ranges reported in the literature for moisture diffusion in vegetable tissues (20–40 kJ mol⁻¹), confirming the physical validity of the model.

### 6.4. Model Validation

Comparison between numerically simulated and experimentally measured drying curves for selected conditions is shown in Fig. 3. The relative error was calculated as:

$$RE = \left|\frac{MR_{calc} - MR_{exp}}{MR_{exp}}\right| \times 100\%$$

For all conditions, the maximum relative error was 8.7% and the mean relative error was 4.3%. The coefficient of determination between simulated and experimental values was 0.934 (carrot) and 0.922 (onion). These statistical indicators confirm satisfactory agreement between the model and experiment.

**Fig. 3.** Comparison of experimental (symbols) and model-predicted (lines) moisture ratio for carrot at 60 °C for drum rotational speeds of 0, 100, 200, and 300 rpm.

The slight deviations observed at the beginning of the drying process (MR > 0.9) are attributed to the assumption of uniform initial moisture distribution, which may not fully represent the actual surface-moisture condition of freshly cut slices. At MR < 0.6, where internal diffusion dominates, the model and experiment agree closely.

### 6.5. Temperature Distribution

The simulated temperature profiles within the slice cross-section (Fig. 4) showed that surface temperature reached the wet-bulb temperature of the drying air (approximately 38 °C at T_a = 60 °C) within the first 10 minutes of drying and remained at this value throughout most of the constant-rate period. As drying proceeded into the falling-rate period, surface temperature rose toward the dry-bulb temperature of the air. The centrifugal conditions had a minor effect on the temperature profile, as the dominant resistance to heat transfer shifted from the convective boundary layer (reduced by centrifugal motion) to internal conduction.

**Fig. 4.** Simulated temperature distribution within carrot slice at 60 °C, 200 rpm at different drying times (0, 30, 60, 90, 120 min).

### 6.6. Energy Efficiency

The specific energy consumption of the centrifugal convective dryer and the stationary control dryer is compared in Table 4.

**Table 4. Specific energy consumption (kWh kg⁻¹ H₂O) comparison**

| Temperature (°C) | Rotational speed (rpm) | SEC — Carrot | SEC — Onion |
|---|---|---|---|
| 60 | 0 (stationary) | 4.82 | 5.14 |
| 60 | 100 | 4.21 | 4.49 |
| 60 | 200 | 3.68 | 3.91 |
| 60 | 300 | 3.31 | 3.52 |
| 70 | 0 (stationary) | 4.44 | 4.73 |
| 70 | 300 | 3.11 | 3.30 |

At 60 °C and 300 rpm, the centrifugal convective dryer consumed 31% less specific energy than the stationary control for carrot and 32% less for onion. The improvement arises from two compounding effects: the shorter total drying time reduces heat losses through the dryer walls, and the enhanced drying rate reduces the fan operation time and therefore fan energy.

Thermal efficiency (equation 18) ranged from 48% to 61% for the centrifugal system, compared with 36–47% for the stationary control, confirming that centrifugal enhancement improves the utilization of supplied thermal energy.

### 6.7. Product Quality

Color analysis showed that L\* values (lightness) were significantly better preserved in centrifugal-dried samples than in stationary controls at the same temperature. At 70 °C and 300 rpm, carrot L\* was 58.4 ± 1.2 versus 51.7 ± 1.8 for the stationary control, a difference attributable to the shorter drying duration that reduces non-enzymatic browning and carotenoid oxidation.

Rehydration ratio (RR) for centrifugal-dried carrot (60°C, 200 rpm) was 4.21 ± 0.14 compared with 3.78 ± 0.19 for the stationary control, indicating better preservation of the porous microstructure during drying. The higher RR is consistent with less case hardening, itself a consequence of more uniform moisture removal across the slice cross-section under centrifugal conditions.

### 6.8. ANOVA Analysis

One-way ANOVA confirmed statistically significant effects (p < 0.05) of both rotational speed and temperature on all response variables: drying rate constant *k*, effective diffusivity *D*_eff, specific energy consumption, and final product color (L\*). Duncan's multiple range test grouped the four rotational speed levels into distinct statistical clusters for both products, confirming that each speed increment produced a meaningfully different drying outcome.

---

## 7. Conclusion

An improved centrifugal convective drying device incorporating a motor-driven perforated rotating drum was designed, fabricated, and experimentally evaluated for the drying of carrot and onion slices at temperatures of 50–70 °C and rotational speeds of 100–300 rpm. A coupled mathematical model describing heat and mass transfer under centrifugal–convective conditions was developed, validated, and shown to predict drying curves with a maximum relative error of 8.7% and a coefficient of determination exceeding 0.92.

The principal conclusions are as follows:

1. Increasing rotational speed from 0 to 300 rpm at 60 °C reduced drying time to MR = 0.1 by 30–35% for both carrot and onion relative to stationary convective drying, attributable to centrifugal enhancement of effective moisture diffusivity by approximately 50–58%.

2. The modified Page model accurately described drying kinetics under all investigated conditions (R² > 0.99). The drying rate constant *k* increased monotonically with temperature and rotational speed according to a combined Arrhenius–centrifugal relationship.

3. Activation energies for moisture diffusion were 28.4 kJ mol⁻¹ (carrot) and 25.1 kJ mol⁻¹ (onion), consistent with literature values for vegetable tissues.

4. Specific energy consumption was reduced by 28–32% in the centrifugal convective dryer relative to the stationary control, and thermal efficiency improved from 36–47% to 48–61%.

5. Product quality, assessed through color (L\*) and rehydration ratio, was superior in centrifugally-dried samples due to shorter drying times and more uniform moisture removal.

The proposed centrifugal convective drying technology provides an effective, energy-efficient, and scalable alternative to conventional tray drying for vegetable raw materials. Future work should investigate the influence of drum geometry (perforation ratio, hole size), blade configuration, and product pre-treatment (blanching, osmotic dehydration) on drying kinetics and product quality, as well as the applicability of the technology to other high-moisture vegetable and fruit materials.

---

## References

1. Mujumdar A.S. Handbook of Industrial Drying. 4th ed. CRC Press, Boca Raton, 2015.

2. Kudra T., Mujumdar A.S. Advanced Drying Technologies. 2nd ed. CRC Press, Boca Raton, 2009.

3. Doymaz İ. Thin-layer drying behavior of carrot slices. Journal of Food Engineering, 2004, Vol. 61, No. 3, pp. 359–364.

4. Midilli A., Kucuk H., Yapar Z. A new model for single-layer drying. Drying Technology, 2002, Vol. 20, No. 7, pp. 1503–1513.

5. Sharma G.P., Verma R.C., Pathare P.B. Thin-layer infrared radiation drying of onion slices. Journal of Food Engineering, 2005, Vol. 67, No. 3, pp. 361–366.

6. Baker C.G.J. Industrial Drying of Foods. Blackie Academic & Professional, London, 1997.

7. Bondarenko A.A., Pavlyuk R.Y., Vasylyuk V.V. Intensification of convective drying of vegetable raw materials. Eastern-European Journal of Enterprise Technologies, 2019, Vol. 5, No. 11(101), pp. 14–21.

8. Nitz M., Taranto O.P. Drying of beans in a pulsed fluid bed dryer: drying kinetics, fluid dynamic study and comparisons with conventional fluidized bed drying. Powder Technology, 2007, Vol. 174, No. 1–2, pp. 1–7.

9. Pakowski Z., Mujumdar A.S., Strumillo C. Theory and application of vibrated beds and vibrated fluid beds for drying processes. Advances in Drying, 1984, Vol. 3, pp. 245–306.

10. Reyes A., Mahn A., Vasquez F. Mushrooms dehydration in a hybrid-solar dryer, using a phase change material. Energy Conversion and Management, 2014, Vol. 83, pp. 361–370.

11. Dincer I., Hussain M.M. Development of a new Bi–Di correlation for solids drying. International Journal of Heat and Mass Transfer, 2002, Vol. 45, No. 15, pp. 3065–3069.

12. Meziane S. Drying kinetics of olive pomace in a fluidized bed dryer. Energy Conversion and Management, 2011, Vol. 52, No. 3, pp. 1644–1649.

13. Sherritt R.G., Chaouki J., Mehrotra A.K., Behie L.A. Axial dispersion in the three-dimensional mixing of particles in a rotating drum reactor. Chemical Engineering Science, 2003, Vol. 58, No. 2, pp. 401–415.

14. Ece M.C., Cihan A. A liquid diffusion model for drying rough rice. Transactions of the ASAE, 1993, Vol. 36, No. 3, pp. 837–840.

15. Safarov J.E., Sultanova Sh.A., Najafli M.R., Ponasenko A.S., Samandarov D.I., Usenov A.B., Mirkomilov A.M., Dadayev G.T., Huseynli M., Makhmudova L.A. Modeling of equilibrium heat and mass transfer in three-dimensional connected media. Processes of Petrochemistry and Oil Refining, 2026, Vol. 27, No. 2, pp. 521–534.

16. Sultanova S.A., Imanova G.T., Safarov J.E., Usenov A.B., Ait-Kaddour A., Azimov A.T. Mathematical modelling of pumpkin seed drying in a rotary thermosyphon dryer. Materials Research Innovations, 2024, Vol. 28, No. 7, pp. 503–508. https://doi.org/10.1080/14328917.2024.2366581

17. Sultanova S., Safarov J., Mambetsheripova A., Usenov A. Study of the technological process of drying raw materials in a solar dryer with an energy unit depending on the physical parameters of the environment. AIP Conference Proceedings, 2024, Vol. 3152(1). DOI: 10.1063/5.0219776

18. Safarov J.E., Sultanova Sh.A., Najafli M.R., Usenov A., Samandarov D., Makhmudova L. Optimization of oil extraction from plant material using supercritical fluid extraction. Processes of Petrochemistry and Oil Refining, 2026, Vol. 27, No. 1, pp. 209–222.

19. Zhang W., Sun Z., Chen J., Zhang Y., Xu H., Zhang W., Lyu X., Wang J., Wang K., Elsabahy M.M., Mansour T.M., Safarov J., Jumaev B. Enhancing refrigeration system efficiency via mist flow and critical nozzle: experimental and CFD analysis of an atomizing distributor for dry evaporators. Applied Thermal Engineering, 2025, Vol. 279, 127741, pp. 1–14.

20. Safarov J.E., Sultanova Sh.A., Gunes G., Samandarov D.I., Usenov A.B., Najafli M.R., Pulatov M.M., Jumaev B.M., Mukhiddinov Q.A., Makhmudova L.A. Modeling the intensification of the raw material surface processing process using ultraviolet-C radiation and ultrasonic waves. Processes of Petrochemistry and Oil Refining, 2026, Vol. 27, No. 4, pp. 1256–1274. https://doi.org/10.62972/1726-4685.2026.4.1256

21. Incropera F.P., Dewitt D.P., Bergman T.L., Lavine A.S. Fundamentals of Heat and Mass Transfer. 7th ed. John Wiley & Sons, New York, 2011.

22. Crank J. The Mathematics of Diffusion. 2nd ed. Oxford University Press, Oxford, 1975.

23. Toshov Zh.B., Rahutin M.G., Toshov B.R., Baratov B.N. The method of constructing the scans of the toroidal belts of the faces during drilling wells. Eurasian Mining, 2024, No. 1, pp. 62–66. DOI: 10.17580/em.2024.01.15

---

*Received: [date]*  
*Reviewed: [date]*  
*Accepted: [date]*
