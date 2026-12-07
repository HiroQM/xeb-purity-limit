# Extracting the Purity-Limited Fidelity of a CZ Gate Using Two-Qubit XEB

> From randomized circuits and speckle purity to a CZ-only driven coherence limit

**Status:** Working note  
**Author:** [Name]  
**Last updated:** [YYYY-MM-DD]  
**Device / qubit pair:** [Device, q1–q2]  
**Analysis code:** [Repository / branch / commit]

---

## Table of contents

[TOC]

---

## Executive summary

Two-qubit cross-entropy benchmarking (XEB) measures the total error of a randomized circuit cycle containing a random single-qubit layer and an entangling gate. Speckle purity benchmarking (SPB), calculated from the same raw probability data, estimates the part of the error that makes the quantum state mixed.

Under the depolarizing-noise model:

$$
\rho=p|\psi\rangle\langle\psi|+(1-p)\frac{I}{D},
$$

the normalized purity is

$$
\mathcal P=p^2,
$$

so that

$$
\sqrt{\mathcal P}=p.
$$

This allows the XEB fidelity and square-root purity to be compared on the same scale:

- **XEB decay:** total circuit error, including coherent control/model error and incoherent error.
- **Purity decay:** incoherent or state-mixing error under the driven circuit conditions.
- **Difference:** approximate coherent control/model error.

Because one XEB cycle contains both the random 1Q layer and the CZ, the direct SPB result is the purity limit of the **complete XEB cycle**, not of the CZ alone. To estimate a CZ-only purity limit, remove the independently measured 1Q-layer contribution:

$$
p_{\mathrm{CZ,purity}} =
\frac{p_{\mathrm{cycle,purity}}}
{p_{\mathrm{1Q\ layer,purity}}}.
$$

For a two-qubit depolarizing channel, the corresponding average gate fidelity is

$$
F_{\mathrm{CZ,purity}} =
\frac{1+3p_{\mathrm{CZ,purity}}}{4}.
$$

The final extraction pipeline is

$$
\text{raw XEB probabilities} \rightarrow
\sqrt{\mathcal P(m)} \rightarrow
p_{\mathrm{cycle,purity}} \rightarrow
p_{\mathrm{CZ,purity}} \rightarrow
F_{\mathrm{CZ,purity}}.
$$

The result is best described as the **CZ purity-limited fidelity** or **driven incoherent-error limit**. It should not automatically be identified with a fundamental $T_1/T_2$ limit.

---

## 1. Objective and terminology

The objective is to quantify how close the measured CZ performance is to its incoherent limit under realistic driven conditions.

Three related quantities should be distinguished.

### 1.1 Intrinsic $T_1/T_2$ coherence limit

This is a model-based estimate of the fidelity expected if the only errors during the gate are relaxation and dephasing. Given the total physical gate duration $t_g$ and measured coherence times for both qubits, define

$$
s_i(t_g) = 1+e^{-t_g/T_{1,i}}+2e^{-t_g/T_{2,i}},
\qquad i\in\{1,2\}.
$$

Under independent Markovian decoherence, the static two-qubit estimate is

$$
\boxed{F_{\mathrm{2Q,coh}}(t_g) = \frac{4+s_1(t_g)s_2(t_g)}{20}}.
$$

The formula uses the measured total $T_2$, not the pure-dephasing time $T_\phi$. If both Ramsey $T_2^*$ and echo $T_{2e}$ are available, calculate and report two reference values by substituting each one separately. They should be labeled **Ramsey-based** and **echo-based static estimates**, because the CZ waveform generally filters noise differently from both experiments.

For a flux-driven diabatic CZ, the coherence rates and dressed-state composition change along the pulse trajectory. The static estimate is therefore a useful baseline, not necessarily the physical limit of the gate [1,2]. The derivation, short-time approximation, and time-dependent multilevel extension are given in [Appendix A](#appendix-a-t1-t2).

### 1.2 Purity limit

The purity limit is measured from the decay of state purity under the actual randomized, driven circuit [3,4]. It captures errors that make the ensemble-averaged state mixed, including relaxation, stochastic dephasing, drive-induced noise, heating, and incoherent leakage.

A reproducible unitary control error can lower XEB fidelity while preserving purity. Purity decay therefore estimates the error that appears incoherent on the experimental averaging timescale. Slowly drifting coherent errors may also contribute if they vary between repetitions, so the result is an operational **driven purity limit**, not necessarily a fundamental material-decoherence limit.

The density-matrix, entropy, and purity definitions are developed in Sections 2 and 3.

### 1.3 Measured gate fidelity

This is obtained using RB, XEB, GST, or another benchmarking protocol and generally contains both coherent and incoherent errors.

Conceptually, for small errors,

$$
r_{\mathrm{measured}} \approx
r_{\mathrm{incoherent}}
+
r_{\mathrm{coherent}}.
$$

In this note, **CZ coherence limit** is used operationally to mean the CZ-only purity-limited fidelity extracted from driven XEB/SPB data. Where precision matters, the term **purity limit** is preferred.


### 1.4 Relationship among RB, XEB, coherent error, and incoherent error

Randomized benchmarking (RB) and cross-entropy benchmarking (XEB) both quantify how rapidly experimental performance degrades as the circuit depth increases. Neither protocol, by itself, should be interpreted as measuring only decoherence. Their decay generally contains contributions from both coherent and incoherent errors.

A useful conceptual decomposition is

$$
r_{\mathrm{total}} \approx
r_{\mathrm{incoherent}}+r_{\mathrm{coherent}},
$$

where the approximation is meaningful for small errors and after all quantities have been expressed using the same cycle definition and fidelity convention.

Here:

- **Coherent errors** are reproducible unitary miscalibrations, such as overrotations, incorrect conditional phase, residual swap angle, unwanted local $Z$ rotations, or pulse distortion. They can move the state away from the target while leaving it pure.
- **Incoherent errors** make the experimentally averaged state mixed. Examples include relaxation, stochastic dephasing, heating, random control fluctuations, incoherent leakage, and coupling to unobserved degrees of freedom.

A slowly varying coherent error can appear incoherent if it changes between experimental repetitions. The coherent–incoherent distinction is therefore operational and depends on the averaging timescale.

#### What RB measures

Standard RB applies random Clifford operations followed by an inversion Clifford. The survival probability is fitted to an exponential decay,

$$
P_{\mathrm{RB}}(m) =
A p_{\mathrm{RB}}^m+B.
$$

The fitted decay parameter is converted into an average error per Clifford or per gate. Clifford randomization approximately twirls the physical noise into a depolarizing decay, making RB relatively insensitive to state-preparation and measurement errors.

Standard RB provides a robust scalar estimate of average gate performance, but it normally does not determine:

- which coherent unitary error is present;
- whether the error is predominantly coherent or incoherent;
- the implemented swap angle, conditional phase, or local phases;
- the state-purity decay associated with the benchmark.

Interleaved RB can isolate the average error of a target gate such as CZ, but it still mainly produces a single total-error parameter. Specialized extensions, such as purity or unitarity benchmarking, are required to separate coherent and incoherent contributions.

#### What XEB measures

XEB applies randomized circuits and compares the experimentally observed bitstring probabilities with the probabilities calculated for an ideal circuit model. For a circuit depth $m$, the XEB fidelity is fitted as

$$
F_{\mathrm{XEB}}(m) =
A_Xp_X^m+B_X.
$$

Like RB, the XEB decay is a total-error metric. XEB alone does not separate coherent and incoherent errors.

The important difference is that XEB retains information about the complete output-probability distribution. This allows the ideal two-qubit unitary model to be varied and optimized over physically meaningful parameters, for example,

$$
U_{\mathrm{2Q}} =
U(\theta_{\mathrm{swap}},
\phi_{\mathrm{conditional}},
\phi_{ZI},
\phi_{IZ}).
$$

XEB can therefore determine not only how quickly circuit fidelity decays, but also which unitary model best explains the observed probabilities. This is particularly useful for gates that are not exactly Clifford gates or whose implemented unitary contains residual swap and phase components.

#### Why use XEB in addition to RB?

XEB should be viewed as complementary to RB rather than as a replacement.

| Question | Standard/interleaved RB | XEB with SPB |
|---|---|---|
| What is the average gate error? | Yes | Yes |
| Is the result relatively insensitive to SPAM? | Yes | Partly; requires suitable normalization and readout treatment |
| Can the target gate be isolated? | Yes, using interleaved RB | Yes, after removing the reference-layer contribution |
| Can a general native two-qubit unitary be benchmarked? | Requires a suitable Clifford construction | Yes |
| Can unitary parameters be fitted? | Not normally | Yes |
| Can coherent and incoherent errors be separated? | Not with standard RB alone | Approximately, by comparing XEB and purity decay |
| Is classical circuit simulation required? | No substantial simulation | Yes |

For a two-qubit CZ experiment, the classical simulation required by XEB is inexpensive. XEB therefore provides several practical advantages:

1. It benchmarks the native randomized circuit cycle without requiring every operation to be compiled into a two-qubit Clifford.
2. It can optimize the assumed gate model and expose coherent errors such as an incorrect conditional phase or residual swap angle.
3. The same experimental probabilities can be used for speckle purity benchmarking.
4. It provides an independent cross-check of the RB result.

#### Separating total and incoherent error using XEB and purity

The XEB decay measures the loss of agreement with the ideal circuit and is sensitive to both coherent and incoherent errors. The purity decay measures the loss of state purity and is primarily sensitive to processes that produce mixedness.

After placing the XEB and square-root-purity decays on the same scale, one may write schematically

$$
r_{\mathrm{XEB}} \approx
r_{\mathrm{purity}}+r_{\mathrm{control/model}}.
$$

Therefore,

$$
r_{\mathrm{control/model}} \approx
r_{\mathrm{XEB}}-r_{\mathrm{purity}}.
$$

This difference should be interpreted as an approximate coherent or model-mismatch contribution, not as an exact decomposition for an arbitrary noise channel.

The comparison can be understood through two limiting cases:

- If the implemented gate has a stable coherent phase error but negligible decoherence, XEB fidelity decreases while purity remains close to one.
- If the dominant error is stochastic dephasing or relaxation, both XEB fidelity and purity decay at similar rates.

Thus:

$$
r_{\mathrm{XEB}}\approx r_{\mathrm{purity}}
$$

suggests that the circuit is close to its driven incoherent limit, whereas

$$
r_{\mathrm{XEB}}>r_{\mathrm{purity}}
$$

indicates remaining coherent control error, an incorrect unitary model, or another error that reduces fidelity without producing the same amount of purity loss.

The value of XEB in this analysis is therefore not simply that it supplies another fidelity number. Its value is that the output-probability data support both unitary-model optimization and an experimental purity measurement. RB provides a robust target-gate fidelity, while XEB and SPB help explain **why** that fidelity is limited.

The most complete characterization is consequently:

$$
\boxed{
\text{IRB for target-gate fidelity}
\;+\;
\text{XEB for circuit fidelity and unitary-model validation}
\;+\;
\text{SPB for the driven incoherent limit}
}
$$

Agreement between RB and XEB increases confidence that the reported gate error is not an artifact of one benchmarking protocol. Agreement between XEB and the purity limit further supports the claim that the gate is operating near its driven coherence limit.

---

## 2. Quantum states and density matrices

### 2.1 Pure states

A pure state in a $D$-dimensional Hilbert space is

$$
|\psi\rangle=\sum_x c_x|x\rangle,
\qquad
\sum_x|c_x|^2=1.
$$

The probability of measuring bit string $x$ is

$$
P(x)=|\langle x|\psi\rangle|^2.
$$

### 2.2 Density matrices

For a pure state,

$$
\rho=|\psi\rangle\langle\psi|.
$$

For a statistical mixture,

$$
\rho=\sum_k q_k|\psi_k\rangle\langle\psi_k|,
\qquad
\sum_k q_k=1.
$$

The diagonal elements of $\rho$ describe populations, while the off-diagonal elements describe coherences. Every physical density matrix satisfies

$$
\rho\succeq0,
\qquad
\operatorname{Tr}(\rho)=1.
$$

### 2.3 Coherent and incoherent errors

A coherent unitary error can produce the wrong pure state:

$$
|\psi_{\mathrm{actual}}\rangle =U_{\mathrm{error}}|\psi_{\mathrm{ideal}}\rangle.
$$

The state can have poor fidelity with the target while remaining pure:

$$
\operatorname{Tr}(\rho^2)=1.
$$

By contrast, relaxation, dephasing, stochastic fluctuations, and coupling to unobserved degrees of freedom generally produce a mixed state with

$$
\operatorname{Tr}(\rho^2)<1.
$$

This distinction is the motivation for comparing XEB fidelity with purity.

---

## 3. Fidelity and purity

### 3.1 State fidelity

For a pure target state,

$$
F_{\mathrm{state}} =
\langle\psi_{\mathrm{ideal}}|\rho|\psi_{\mathrm{ideal}}\rangle.
$$

### 3.2 Ordinary purity and mixedness

The ordinary purity is

$$
\gamma(\rho)=\operatorname{Tr}(\rho^2).
$$

For dimension $D$,

$$
\frac{1}{D}\leq\gamma\leq1.
$$

A pure state has $\gamma=1$, while the maximally mixed state $I/D$ has $\gamma=1/D$.

Purity is the second moment of the eigenvalues of the density matrix. If

$$
\rho = \sum_i\lambda_i|i\rangle\langle i|,
$$

then

$$
\gamma(\rho) = \operatorname{Tr}(\rho^2)=\sum_i\lambda_i^2.
$$

The second moment is large when the eigenvalue weight is concentrated in one state and small when it is spread across many states. Purity therefore measures **mixedness**, not whether the state has off-diagonal matrix elements in a particular basis. It is invariant under a unitary basis change:

$$
\operatorname{Tr}\!\left[(U\rho U^\dagger)^2\right] =
\operatorname{Tr}(\rho^2).
$$

Consequently, an incorrect but reproducible unitary can rotate the state away from the target and reduce XEB fidelity without changing its purity. Relaxation, stochastic dephasing, heating, and other entropy-producing processes generally change the eigenvalue spectrum and reduce purity.

Here, **entropy-producing** means that information about the system becomes correlated with uncontrolled degrees of freedom or with an unrecorded classical fluctuation. After those degrees of freedom are ignored and repeated experiments are averaged, the system is described by a mixture rather than one pure state. This is an operational statement about the experimental ensemble: a slowly drifting coherent error can also appear entropy-producing when different repetitions experience different rotations.

### 3.3 Von Neumann entropy and Rényi-2 entropy

The von Neumann entropy is

$$
S_{\mathrm{vN}}(\rho) =
-\operatorname{Tr}(\rho\log\rho)
=-\sum_i\lambda_i\log\lambda_i.
$$

It is the quantum analogue of Shannon entropy and is central to thermodynamics, information theory, and entanglement theory. The order-2 Rényi entropy is [5]

$$
S_2(\rho) =
-\log\operatorname{Tr}(\rho^2)
=-\log\left(\sum_i\lambda_i^2\right).
$$

Both vanish for a pure state and reach $\log D$ for the maximally mixed state. They summarize the same eigenvalue spectrum differently:

| Quantity | Definition | Weighting | Experimental implication here |
|---|---|---|---|
| Purity $\gamma$ | $\sum_i\lambda_i^2$ | Quadratic; emphasizes large eigenvalues | Directly estimated by SPB |
| Rényi-2 entropy $S_2$ | $-\log\gamma$ | Monotonic transform of purity | Obtained directly after estimating $\gamma$ |
| von Neumann entropy $S_{\mathrm{vN}}$ | $-\sum_i\lambda_i\log\lambda_i$ | Logarithmic weighting of the full spectrum | Not determined by purity alone |

For the same state,

$$
S_2(\rho) \leq S_{\mathrm{vN}}(\rho),
$$

with equality for a pure state, a maximally mixed state, or a state uniform on its occupied support. In general, knowing $S_2$ does not uniquely determine $S_{\mathrm{vN}}$ because different spectra can have the same value of $\sum_i\lambda_i^2$.

SPB naturally accesses Rényi-2 rather than von Neumann entropy because its estimator is built from a **second moment** of randomized measurement probabilities. Averaging quadratic probability correlations over an appropriate random ensemble reproduces the two-copy invariant $\operatorname{Tr}(\rho^2)$ [6]. By contrast, $S_{\mathrm{vN}}$ is a nonlinear function of the entire eigenvalue spectrum and generally requires tomography, spectral reconstruction, or a family of higher-order moments.

Thus, SPB should be described as measuring purity—or equivalently Rényi-2 entropy—not von Neumann entropy. The detailed derivation and the role of the two-copy measurement are given in [Appendix B](#appendix-b-purity-entropy).

### 3.4 Normalized purity used by SPB

SPB uses the rescaled definition

$$
\boxed{\mathcal P =
\frac{D}{D-1}
\left(
\operatorname{Tr}(\rho^2)-\frac1D
\right)
}.
$$

Therefore,

$$
\mathcal P=
\begin{cases}
1,&\rho\text{ pure},\\
0,&\rho=I/D.
\end{cases}
$$

Normalized purity is an affine rescaling of ordinary purity; it is not itself an entropy. Its derivation is given in [Appendix B](#appendix-b-purity-entropy).

---

## 4. Randomized benchmarking

### 4.1 Standard RB

Standard RB applies a sequence of random Clifford gates followed by an inversion Clifford [7]:

$$
C_{\mathrm{inv}}C_m\cdots C_2C_1.
$$

The survival probability is fitted as

$$
P_{\mathrm{survival}}(m)=A p_{\mathrm{RB}}^m+B.
$$

The fitted decay parameter is converted into an error per Clifford or per primitive gate according to the selected convention and gate decomposition.

### 4.2 Interleaved RB

To estimate the error of a target gate $G$, reference RB is compared with a sequence in which $G$ is interleaved between random Cliffords [8,9]:

$$
C_{\mathrm{inv}}(GC_m)\cdots(GC_2)(GC_1).
$$

Under the usual assumptions,

$$
p_G\approx\frac{p_{\mathrm{interleaved}}}{p_{\mathrm{reference}}}.
$$

The decay ratio $p_G$ is not itself the average gate fidelity. For a $d$-dimensional system, it is converted as

$$
F_G^{\mathrm{est}} = \frac{1+(d-1)p_G}{d}.
$$

For a two-qubit gate, $d=4$. The complete extraction procedure, statistical treatment, and rigorous IRB systematic bounds are given in [Appendix C](#appendix-c-irb-target-gate).

### 4.3 Strengths and limitations

RB is relatively insensitive to SPAM and provides a robust average decay parameter. Standard RB does not, by itself, distinguish coherent error from incoherent error or learn the implemented two-qubit unitary.

---

## 5. Cross-entropy benchmarking

Cross-entropy benchmarking compares experimentally sampled outputs with the ideal probabilities of the same randomized circuits [3,10].

### 5.1 Two-qubit XEB cycle

For two qubits, define one XEB cycle as

$$
\mathcal C_j =
U_{\mathrm{CZ}}
\left(U_{1,j}\otimes U_{2,j}\right),
$$

where $U_{1,j}$ and $U_{2,j}$ are randomly selected 1Q gates. A depth-$m$ circuit is

$$
U_m=\mathcal C_m\cdots\mathcal C_2\mathcal C_1.
$$

Conceptually:

```text
q1: ──Random 1Q──■──Random 1Q──■── ...
                 │             │
q2: ──Random 1Q──■──Random 1Q──■── ...
```

### 5.2 Ideal probabilities

For circuit $U$, the ideal probability of bit string $x$ is

$$
P_U^{\mathrm{ideal}}(x) =
|\langle x|U|00\rangle|^2.
$$

For two qubits,

$$
x\in\{00,01,10,11\},
\qquad D=4.
$$

### 5.3 Experimental probabilities

Run the same circuit for $N_{\mathrm{shots}}$ repetitions. The experimental probability is

$$
P_U^{\mathrm{exp}}(x) =
\frac{N_U(x)}{N_{\mathrm{shots}}}.
$$

### 5.4 Linear XEB fidelity

For a small system where all output probabilities can be estimated,

$$
F_{\mathrm{XEB}} =
D\sum_x
P_U^{\mathrm{exp}}(x)
P_U^{\mathrm{ideal}}(x)-1.
$$

Equivalently, using the experimentally sampled bit strings $x_s$,

$$
F_{\mathrm{XEB}} =
\frac{D}{N_{\mathrm{shots}}}
\sum_s P_U^{\mathrm{ideal}}(x_s)-1.
$$

After averaging over random circuit instances, fit versus cycle depth:

$$
F_{\mathrm{XEB}}(m) =
A_Xp_X^m+B_X.
$$

The XEB decay is sensitive to both coherent/model errors and incoherent errors.

---

## 6. XEB compared with RB

| Property | RB | XEB |
|---|---|---|
| Random gate set | Clifford gates | General/random gates |
| Final inversion | Required | Not required |
| Classical simulation | Minimal | Required |
| Learns a two-qubit unitary model | No | Can optimize model parameters |
| Measures total decay | Yes | Yes |
| Separates incoherent error | Not standard RB alone | Yes, with SPB |
| Natural result | Error per Clifford/gate | Error per XEB cycle |

XEB is useful for a general entangling gate because the assumed unitary can be optimized over parameters such as swap angle, conditional phase, and local $Z$ phases. The optimized XEB error can then be compared with the purity error.

---

## 7. Porter–Thomas statistics

Random circuits generate nonuniform output probabilities, producing a high-contrast probability “speckle” pattern. For a nearly pure state, some bit strings are much more probable than others, so the probability variance is large. As the state becomes mixed, the probabilities approach the uniform value $1/D$ and the speckle contrast decreases.

For a Haar-random state in dimension $D$, one output probability $P$ follows

$$
f(P)=(D-1)(1-P)^{D-2},
\qquad 0\leq P\leq1.
$$

Its moments are

$$
\mathbb E[P]=\frac1D,
$$

$$
\mathbb E[P^2]=\frac{2}{D(D+1)},
$$

and

$$
\boxed{\operatorname{Var}_{\mathrm{PT}}(P) =
\frac{D-1}{D^2(D+1)}
}.
$$

For two qubits,

$$
D=4,
\qquad
\operatorname{Var}_{\mathrm{PT}}=\frac3{80}=0.0375.
$$

The central connection is that random circuits convert the basis-independent state purity into a measurable probability variance:

$$
\operatorname{Var}_U[P_U(x)] = \frac{D\operatorname{Tr}(\rho^2)-1}{D^2(D+1)}.
$$

This relation holds for Haar-random unitaries and for exact unitary 2-designs [11]. A sufficiently deep random circuit can approximate the same second-order statistics [12]. See [Appendix D](#appendix-d-random-moments) for the Porter–Thomas, Haar-average, swap-operator, and 2-design derivations.

### 7.1 Is a discrete primitive-gate set sufficient?

Yes, potentially. Haar randomness refers to the distribution of the **complete circuit unitary**, not to drawing each primitive gate continuously from $U(D)$. The rotations

$$
X_{\pm\pi/2},\;Y_{\pm\pi/2},\;Z_{\pm\pi/2},\;X_\pi,\;Y_\pi,\;Z_\pi
$$

are Clifford operations. Uniform sampling from the complete Clifford group reproduces the Haar first and second moments exactly, even though the Clifford group is finite. It is therefore an exact unitary 2-design and is sufficient for a purity estimator that depends only on second moments.

However, choosing one gate from the primitive list is not automatically a 2-design. Repeated random products perform a random walk over the group. For two qubits, local Clifford generators together with CZ can generate the two-qubit Clifford group, but a finite-depth distribution may not yet be uniform. Moreover, Clifford circuits reproduce Haar second moments but not the full continuous Porter–Thomas distribution or higher Haar moments.

For a small and shallow two-qubit experiment, the exact circuit sampler should therefore be simulated. If its ideal probability variance has not converged to the Haar value, use an ensemble-specific ideal variance rather than assuming the Porter–Thomas denominator. The validation procedure is given in [Appendix D.6](#appendix-d6-discrete-ensemble).

---

## 8. Speckle purity benchmarking

### 8.1 Depolarizing model

Assume

$$
\rho =
p|\psi\rangle\langle\psi|
+
(1-p)\frac ID.
$$

Under this model,

$$
\boxed{\mathcal P=p^2},
$$

so

$$
\boxed{\sqrt{\mathcal P}=p}.
$$

The derivation is given in [Appendix E](#appendix-e-p2).

### 8.2 Extracting purity from probability variance

SPB does not directly measure the eigenvalues $\lambda_i$ of $\rho$. Instead, for each random circuit $U$, it measures computational-basis probabilities

$$
P_U(x) = \langle x|U\rho U^\dagger|x\rangle.
$$

For one fixed basis, $\sum_xP_U(x)^2$ is generally not equal to $\operatorname{Tr}(\rho^2)$ because it contains only the diagonal elements of $U\rho U^\dagger$. Averaging over random circuits supplies many effective measurement bases. If the circuit ensemble is Haar-random or forms a unitary 2-design, the averaged second moment obeys

$$
\mathbb E_U[P_U(x)^2] = \frac{1+\operatorname{Tr}(\rho^2)}{D(D+1)}.
$$

Since $\mathbb E_U[P_U(x)]=1/D$, its variance is

$$
\operatorname{Var}_U[P_U(x)] = \frac{D\operatorname{Tr}(\rho^2)-1}{D^2(D+1)}.
$$

Thus, the experimentally accessible second moment of randomized output probabilities reveals the second moment of the density-matrix eigenvalues. The complete derivation is given in [Appendix D](#appendix-d-random-moments).

Under depolarization,

$$
P_x^{\mathrm{exp}} =
pP_x^{\mathrm{ideal}}
+
(1-p)\frac1D.
$$

Subtracting the uniform mean gives

$$
P_x^{\mathrm{exp}}-\frac1D =
p\left(P_x^{\mathrm{ideal}}-\frac1D\right).
$$

Therefore,

$$
\operatorname{Var}(P_x^{\mathrm{exp}}) =
p^2\operatorname{Var}_{\mathrm{PT}}.
$$

Since $\mathcal P=p^2$,

$$
\boxed{\mathcal P =
\frac{\operatorname{Var}(P_x^{\mathrm{exp}})}
{\operatorname{Var}_{\mathrm{PT}}}
}
$$

or

$$
\boxed{\mathcal P =
\operatorname{Var}(P_x^{\mathrm{exp}})
\frac{D^2(D+1)}{D-1}
}.
$$

Finite-shot sampling adds variance and must be corrected; see [Appendix F](#appendix-f-bitstrings).

### 8.3 Average over all bitstrings or use one fixed outcome?

For an exact unitary 2-design, any fixed bitstring $x$ has the same ensemble moments. In principle, measuring the variance of $P_U(00)$ over sufficiently many independent random circuits is enough to estimate purity.

For a two-qubit experiment, however, every shot already returns one of the four bitstrings. It is therefore more statistically efficient and generally more robust to use the complete probability vector from each circuit. For depth $m$, define

$$
V(m) =
\frac{1}{N_{\mathrm{circ}}D}
\sum_{j=1}^{N_{\mathrm{circ}}}
\sum_x
\left[P_j(x)-\frac1D\right]^2.
$$

Then

$$
\mathcal P(m) = \frac{V(m)}{\operatorname{Var}_{\mathrm{PT}}(P)}.
$$

For two qubits,

$$
\mathcal P(m) = \frac{80}{3}V(m).
$$

The bitstring probabilities within one circuit are correlated because $\sum_xP_j(x)=1$. They may all be used in the estimator, but they must not be treated as independent circuits when calculating uncertainty. Bootstrap complete circuit instances and keep all outcomes from each selected circuit together.

Using only $x=00$ is defensible after verifying that the exact circuit ensemble gives equivalent ideal moments for all four outcomes. Pooling all outcomes is recommended for small systems because it improves statistical efficiency and reduces sensitivity to outcome-specific bias. The finite-shot-corrected estimator and detailed procedure are given in [Appendix F](#appendix-f-bitstrings).

### 8.4 Fit versus cycle depth

Fit the square root of purity as

$$
\sqrt{\mathcal P(m)} =
A_Pp_P^m+B_P.
$$

The parameter $p_P$ is the purity polarization retained per complete XEB cycle.

---

## 9. XEB decay versus purity decay

The two fitted decays have different interpretations:

$$
1-p_X \approx
\text{total polarization loss per cycle},
$$

$$
1-p_P \approx
\text{incoherent/purity loss per cycle}.
$$

For small errors, the remaining coherent/model contribution is approximately

$$
\boxed{
r_{\mathrm{control}} \approx
r_{\mathrm{XEB}}-r_{\mathrm{purity}}
}.
$$

A coherent unitary error can reduce XEB fidelity by changing the probability pattern relative to the ideal model, while leaving the experimental state pure. Incoherent processes reduce both XEB fidelity and purity.

### Literature example

The Sycamore supplementary information reports approximately

$$
\epsilon_{\mathrm{purity}}=0.541(3)\%,
$$

$$
\epsilon_{\mathrm{XEB,optimized}}=0.62(2)\%,
$$

and

$$
\epsilon_{\mathrm{XEB,initial}}=1.06(5)\%.
$$

After optimizing the two-qubit unitary model, the residual control/model contribution is approximately

$$
0.62\%-0.541\%\approx0.08\%
$$

per XEB cycle. This is why the gate cycle is described as nearly purity limited.

---

## 10. Why the raw SPB result is not CZ-only

One XEB cycle contains

$$
\text{random 1Q layer}+\text{CZ block}.
$$

Consequently, $p_P$ contains purity loss from

- the random 1Q gate on qubit 1;
- the random 1Q gate on qubit 2;
- the CZ waveform;
- buffers and waits;
- simultaneous-drive crosstalk;
- leakage, depending on the analysis convention.

The raw result should therefore be reported as the **purity-limited error per XEB cycle**.

---

## 11. Measure the 1Q-layer purity contribution

Run a separate purity or unitarity experiment for each qubit using

- the same random 1Q gate ensemble as the two-qubit XEB sequence;
- the same pulse definitions and durations;
- simultaneous operation on both qubits, if possible;
- no CZ block.

Fit

$$
\sqrt{\mathcal P_1(m)}=A_1p_1^m+B_1,
$$

$$
\sqrt{\mathcal P_2(m)}=A_2p_2^m+B_2.
$$

If one XEB layer uses $n_i$ physical 1Q gates on qubit $i$, replace

$$
p_i\rightarrow p_i^{n_i}.
$$

Ordinary 1Q RB fidelity may be used as an approximation, but it contains coherent as well as incoherent error and can over-subtract the 1Q contribution from a purity budget.

---

## 12. Construct the combined 1Q-layer purity parameter

For independent local depolarizing channels, the two-qubit Pauli space contains

- 3 nonidentity operators on qubit 1 only;
- 3 nonidentity operators on qubit 2 only;
- 9 two-body operators.

The combined 1Q-layer purity parameter is

$$
\boxed{p_{\mathrm{1Q\ layer}} =
\sqrt{
\frac{
3p_1^2+3p_2^2+9p_1^2p_2^2
}{15}
}
}.
$$

For small errors,

$$
1-p_{\mathrm{1Q\ layer}} \approx
\frac45\left[(1-p_1)+(1-p_2)\right].
$$

See [Appendix G](#appendix-g-1q-layer).

---

## 13. Remove the 1Q contribution

Assuming approximately independent, stationary, Markovian errors,

$$
p_{\mathrm{cycle,purity}} \approx
p_{\mathrm{1Q\ layer,purity}}
p_{\mathrm{CZ,purity}}.
$$

Therefore,

$$
\boxed{p_{\mathrm{CZ,purity}} =
\frac{p_{\mathrm{cycle,purity}}}
{p_{\mathrm{1Q\ layer,purity}}}
}.
$$

The ratio of decay parameters is preferred over direct fidelity subtraction. For small errors only,

$$
1-p_{\mathrm{CZ,purity}} \approx
(1-p_{\mathrm{cycle,purity}})
-(1-p_{\mathrm{1Q\ layer,purity}}).
$$

---

## 14. Convert the CZ decay parameter to average fidelity

For a depolarizing channel in dimension $D$,

$$
F_{\mathrm{avg}} =
\frac{1+(D-1)p}{D}.
$$

For two qubits, $D=4$:

$$
\boxed{F_{\mathrm{CZ,purity}} =
\frac{1+3p_{\mathrm{CZ,purity}}}{4}
}
$$

and

$$
\boxed{r_{\mathrm{CZ,purity}} =
1-F_{\mathrm{CZ,purity}} =
\frac34\left(1-p_{\mathrm{CZ,purity}}\right)
}.
$$

Be explicit about conventions:

- $1-p$: polarization loss, sometimes called Pauli error;
- $\frac34(1-p)$: two-qubit average gate infidelity.

See [Appendix H](#appendix-h-depolarizing-fidelity).

---

## 15. Leakage treatment

SPB is normally formulated in a fixed $D=4$ computational space. Leakage can bias the result depending on whether leaked shots are discarded, renormalized, classified separately, or mapped into computational outcomes.

Recommended reporting:

1. Report $F_{\mathrm{CZ,purity}}$ for the computational-subspace purity limit.
2. Report CZ leakage $L_{\mathrm{CZ}}$ separately.
3. State exactly how leakage was treated in the SPB estimator.

If leakage was measured independently and is not already included in the purity loss, a first-order combined estimate is

$$
r_{\mathrm{CZ,total\ incoherent}} \approx
r_{\mathrm{CZ,purity}}+L_{\mathrm{CZ}}.
$$

Do not add leakage twice.

---

## 16. Reference and control experiments

### 16.1 1Q-only reference

```text
Random 1Q layer
```

This estimates the 1Q-layer contribution. Removing it leaves the full CZ block, including decoherence accumulated during its duration.

### 16.2 Matched-idle reference

```text
Random 1Q layer
Idle for the CZ-block duration
```

Comparing the driven CZ cycle with this reference estimates the additional purity loss caused by activating the CZ relative to waiting for the same duration.

These references answer different questions and should not be conflated.

---

## 17. Worked numerical example

Assume the full-cycle purity fit gives

$$
p_{\mathrm{cycle}}=0.99459.
$$

The separate driven 1Q purity fits give

$$
p_1=0.9995,
\qquad
p_2=0.9994.
$$

The combined 1Q-layer parameter is

$$
p_{\mathrm{1Q\ layer}} =
\sqrt{
\frac{
3(0.9995)^2+3(0.9994)^2
+9(0.9995)^2(0.9994)^2
}{15}
} \approx0.99912.
$$

Therefore,

$$
p_{\mathrm{CZ,purity}} =
\frac{0.99459}{0.99912} \approx0.99547.
$$

The corresponding average CZ purity-limited fidelity is

$$
F_{\mathrm{CZ,purity}} =
\frac{1+3(0.99547)}4 \approx0.99660.
$$

Thus,

$$
\boxed{F_{\mathrm{CZ,purity}}\approx99.66\%}.
$$

Replace these values with the experimental results:

| Quantity | Value | Uncertainty | Notes |
|---|---:|---:|---|
| $p_{\mathrm{cycle,purity}}$ | [ ] | [ ] | From 2Q SPB fit |
| $p_1$ | [ ] | [ ] | Driven 1Q purity fit |
| $p_2$ | [ ] | [ ] | Driven 1Q purity fit |
| $p_{\mathrm{1Q\ layer}}$ | [ ] | [ ] | Combined local contribution |
| $p_{\mathrm{CZ,purity}}$ | [ ] | [ ] | Ratio extraction |
| $F_{\mathrm{CZ,purity}}$ | [ ] | [ ] | Average fidelity convention |
| $F_{\mathrm{CZ,XEB}}$ | [ ] | [ ] | Measured optimized XEB result |
| $L_{\mathrm{CZ}}$ | [ ] | [ ] | Leakage reported separately |

---

## 18. Recommended plots

1. XEB fidelity versus cycle depth.
2. $\sqrt{\mathcal P}$ versus cycle depth.
3. XEB and square-root-purity decays overlaid.
4. Individual 1Q purity decays.
5. Error-budget bar chart showing 1Q incoherent, CZ incoherent, coherent/model, and leakage contributions.
6. Residual plots for each exponential fit.

---

## 19. Recommended reporting language

> Two-qubit XEB yielded a total error of **[x]% per cycle**. Speckle purity benchmarking yielded an incoherent error of **[y]% per cycle**. After removing the independently measured purity loss of the simultaneous 1Q layer, we estimate a CZ-only purity-limited average fidelity of **[z]%**. The measured CZ fidelity is therefore **[description / ratio / difference]** from its driven purity limit. Leakage of **[L]%** is reported separately.

Avoid stating simply that the “$T_2$-limited CZ fidelity” is $z\%$ unless it was independently calculated from coherence measurements or a time-dependent open-system model.

---

## 20. Assumptions and limitations

The extraction assumes:

- sufficient randomization of the two-qubit Hilbert space at the level of the required second moment, or use of an ensemble-specific ideal normalization;
- verification that the finite-depth primitive-gate sampler is sufficiently mixed for the analyzed depths;
- an approximately exponential decay versus cycle depth;
- approximately Markovian and stationary noise;
- a useful depolarizing interpretation of the fitted parameter;
- weak gate dependence of the noise;
- multiplicative separation of the 1Q layer and CZ block;
- stable calibration throughout the experiment;
- appropriate readout/SPAM correction;
- finite-shot variance correction;
- explicit and consistent leakage handling.

Purity loss can include more than intrinsic $T_1/T_2$ decoherence. It may also include stochastic control fluctuations, drift, heating, incoherent crosstalk, and interactions with unobserved degrees of freedom. The result is therefore an operational driven limit.

---

# Appendices

<a id="appendix-a-t1-t2"></a>

## Appendix A — Intrinsic $T_1/T_2$ coherence limit

### A.1 Inputs and assumptions

The static coherence estimate requires

$$
t_g,\quad T_{1,1},\quad T_{2,1},\quad T_{1,2},\quad T_{2,2}.
$$

The duration $t_g$ should include every physical interval during which the gate occupies the qubits:

$$
t_g = t_{\mathrm{flux\ pulse}}+t_{\mathrm{buffer}}+t_{\mathrm{settling}}+t_{\mathrm{added\ wait}}.
$$

Instantaneous virtual-$Z$ frame updates add no direct $T_1/T_2$ error. Physical pulses and waits must be included.

The calculation assumes independent, stationary, Markovian relaxation and dephasing; constant coherence times during the gate; no leakage; and no coherent control error. It approximates the noisy operation as the ideal gate combined with independent single-qubit decoherence channels.

The measured transverse coherence time contains relaxation and pure dephasing:

$$
\frac{1}{T_2} = \frac{1}{2T_1}+\frac{1}{T_\phi}.
$$

Therefore,

$$
\frac{1}{T_\phi} = \frac{1}{T_2}-\frac{1}{2T_1}.
$$

The formulas below use measured total $T_2$, not $T_\phi$.

A stationary Markovian qubit channel requires $T_2\leq2T_1$. If a fitted $T_2^*$ or $T_{2e}$ exceeds $2T_1$ because of uncertainty, non-exponential decay, or drift, converting it to $T_\phi$ would produce an unphysical negative dephasing rate. In that case, report the measurements and uncertainties explicitly and do not interpret the extracted $T_\phi$ literally.

### A.2 Single-qubit result

For amplitude damping and dephasing over duration $t_g$, the Bloch-vector contraction factors are

$$
\lambda_x=\lambda_y=e^{-t_g/T_2},
\qquad
\lambda_z=e^{-t_g/T_1}.
$$

The single-qubit coherence-limited average fidelity is

$$
\boxed{F_{\mathrm{1Q,coh}} = \frac{3+e^{-t_g/T_1}+2e^{-t_g/T_2}}{6}}.
$$

For $t_g\ll T_1,T_2$,

$$
\boxed{r_{\mathrm{1Q,coh}} \approx \frac{t_g}{6T_1}+\frac{t_g}{3T_2}}.
$$

Equivalently,

$$
r_{\mathrm{1Q,coh}} \approx \frac{t_g}{3T_1}+\frac{t_g}{3T_\phi}.
$$

The last expression uses $T_\phi$; measured $T_2$ should not be substituted in its place.

### A.3 Two-qubit result

For a trace-preserving channel with superoperator $\mathcal S$ acting in dimension $d$, the average fidelity relative to the identity channel is [13]

$$
F_{\mathrm{avg}} = \frac{\operatorname{Tr}(\mathcal S)+d}{d(d+1)}.
$$

For independent channels, $\mathcal S=\mathcal S_1\otimes\mathcal S_2$ and

$$
\operatorname{Tr}(\mathcal S) = \operatorname{Tr}(\mathcal S_1)\operatorname{Tr}(\mathcal S_2).
$$

For each qubit, define

$$
s_i(t_g) = 1+e^{-t_g/T_{1,i}}+2e^{-t_g/T_{2,i}}.
$$

For independent noise, the two-qubit coherence-limited average fidelity is

$$
\boxed{F_{\mathrm{2Q,coh}}(t_g) = \frac{4+s_1(t_g)s_2(t_g)}{20}}.
$$

Explicitly,

$$
\boxed{F_{\mathrm{2Q,coh}}(t_g) =
\frac{
4+
\left(1+e^{-t_g/T_{1,1}}+2e^{-t_g/T_{2,1}}\right)
\left(1+e^{-t_g/T_{1,2}}+2e^{-t_g/T_{2,2}}\right)
}{20}}.
$$

The coherence-limited error is

$$
r_{\mathrm{2Q,coh}} = 1-F_{\mathrm{2Q,coh}}.
$$

For a short gate,

$$
\boxed{r_{\mathrm{2Q,coh}} \approx
\frac{t_g}{5}
\left(
\frac{1}{T_{1,1}}+
\frac{2}{T_{2,1}}+
\frac{1}{T_{1,2}}+
\frac{2}{T_{2,2}}
\right)}.
$$

In terms of pure-dephasing times,

$$
\boxed{r_{\mathrm{2Q,coh}} \approx
\frac{2t_g}{5}
\left(
\frac{1}{T_{1,1}}+
\frac{1}{T_{\phi,1}}+
\frac{1}{T_{1,2}}+
\frac{1}{T_{\phi,2}}
\right)}.
$$

The exact exponential expression should be used for numerical reporting. The linear expression is mainly useful for interpreting the error budget. A related implementation of the static $T_1/T_2$ calculation is available in the legacy Qiskit Ignis `coherence_limit` utility [14].

### A.4 Choosing $T_2^*$ or $T_{2e}$

Ramsey and echo experiments apply different temporal filters to the noise:

- $T_2^*$ includes quasi-static and low-frequency fluctuations;
- $T_{2e}$ suppresses part of that low-frequency noise;
- the CZ waveform has its own sensitivity function and filter function.

Calculate two static reference estimates:

$$
F_{\mathrm{CZ,coh}}^{(*)} =
F_{\mathrm{2Q,coh}}
\left(T_{2,1}=T_{2,1}^*,\;T_{2,2}=T_{2,2}^*\right),
$$

and

$$
F_{\mathrm{CZ,coh}}^{(e)} =
F_{\mathrm{2Q,coh}}
\left(T_{2,1}=T_{2e,1},\;T_{2,2}=T_{2e,2}\right).
$$

Normally,

$$
F_{\mathrm{CZ,coh}}^{(*)}\lesssim F_{\mathrm{CZ,coh}}^{(e)}.
$$

These are Ramsey-based and echo-based reference estimates, not rigorous bounds. An unrefocused flux excursion may behave closer to the Ramsey estimate, while a symmetric or net-zero waveform may reject some low-frequency noise and behave closer to the echo estimate. Noise near the waveform modulation frequencies may be represented by neither value.

### A.5 Time-dependent model for a diabatic CZ

During a flux-driven diabatic CZ,

$$
T_{1,i}=T_{1,i}[\Phi_i(t)],
\qquad
T_{\phi,i}=T_{\phi,i}[\Phi_i(t)]
$$

may vary along the trajectory. In addition, $|11\rangle$ hybridizes with $|02\rangle$ or $|20\rangle$. A physical model may therefore require

- flux-dependent qubit relaxation and dephasing;
- higher-level relaxation and dephasing;
- the instantaneous $|02\rangle$ or $|20\rangle$ population;
- coupler participation and decoherence;
- leakage and pulse distortion;
- the complete flux waveform and its noise-filtering properties.

The corresponding multilevel master equation is

$$
\frac{d\rho}{dt} =
-i[H(t),\rho]
+
\sum_k
\left[
L_k(t)\rho L_k^\dagger(t)
-\frac12
\left\{L_k^\dagger(t)L_k(t),\rho\right\}
\right].
$$

Propagate this equation over the complete gate waveform, construct the resulting quantum channel on the computational subspace, and compare it with the ideal CZ using average gate fidelity. Leakage should be reported separately because projection or renormalization can hide lost population.

### A.6 Comparison and reporting

Compare the independently obtained estimates:

| Estimate | Fidelity | Main content |
|---|---:|---|
| XEB/SPB purity limit | [ ] | Driven state-mixing processes in the benchmark cycle or extracted CZ block |
| Static $T_1/T_2^*$ estimate | [ ] | Idle-coherence model including Ramsey-visible noise |
| Static $T_1/T_{2e}$ estimate | [ ] | Idle-coherence model with low-frequency noise partially refocused |
| Master-equation estimate | [ ] | Time-dependent modeled channels along the CZ trajectory |

Suggested reporting language:

> Using the measured idle $T_1$, $T_2^*$, $T_{2e}$, and a CZ duration of **[value]**, the Ramsey-based and echo-based static coherence-limited fidelities are **[value]** and **[value]**, respectively. These provide reference estimates and do not include flux-dependent coherence, higher-level dynamics, coupler decoherence, or leakage during the diabatic CZ trajectory. The experimentally extracted CZ purity-limited fidelity is **[value]**.

Agreement between the driven purity limit and the modeled intrinsic limit supports the claim that the gate is coherence limited. Disagreement can indicate stochastic control noise, incorrect leakage treatment, non-Markovian noise, drift, or an incomplete physical model.

<a id="appendix-b-purity-entropy"></a>

## Appendix B — Purity, von Neumann entropy, and Rényi-2 entropy

### B.1 Spectral form and unitary invariance

Diagonalize the density matrix as

$$
\rho = \sum_i \lambda_i |i\rangle\langle i|,
\qquad
\lambda_i\geq0,
\qquad
\sum_i\lambda_i=1.
$$

Squaring and taking the trace gives

$$
\gamma(\rho) =
\operatorname{Tr}(\rho^2)
=\sum_i\lambda_i^2.
$$

For any unitary $U$,

$$
\gamma(U\rho U^\dagger) =
\operatorname{Tr}\!\left(U\rho^2U^\dagger\right)
=\operatorname{Tr}(\rho^2)
=\gamma(\rho).
$$

Purity therefore depends only on the eigenvalues, not on the eigenvectors or measurement basis. A coherent unitary control error preserves the spectrum of each individual state realization. It can reduce target-state fidelity while leaving purity equal to one.

An open-system process has the schematic form

$$
\rho_S' =
\operatorname{Tr}_E
\left[
U_{SE}(\rho_S\otimes\rho_E)U_{SE}^\dagger
\right].
$$

Although the joint system-environment evolution is unitary, tracing out the unobserved environment can make $\rho_S'$ mixed. The same mathematical mixing occurs when an unrecorded classical noise realization applies a different unitary in each shot:

$$
\rho' =
\sum_k q_k U_k\rho U_k^\dagger.
$$

This explains why relaxation, stochastic dephasing, heating, and shot-to-shot drift can all contribute to purity decay, while a stable overrotation need not.

### B.2 Von Neumann and Rényi entropies

The Rényi entropy of order $\alpha$ is [5]

$$
S_\alpha(\rho) =
\frac{1}{1-\alpha}
\log\operatorname{Tr}(\rho^\alpha),
\qquad \alpha>0,
\quad \alpha\neq1.
$$

Taking the limit $\alpha\rightarrow1$ gives the von Neumann entropy:

$$
\lim_{\alpha\rightarrow1}S_\alpha(\rho) =
S_{\mathrm{vN}}(\rho)
=-\operatorname{Tr}(\rho\log\rho).
$$

Setting $\alpha=2$ gives

$$
S_2(\rho) =
-\log\operatorname{Tr}(\rho^2)
=-\log\gamma(\rho).
$$

Thus purity and Rényi-2 entropy contain exactly the same scalar information:

$$
\gamma=e^{-S_2},
\qquad
S_2=-\log\gamma.
$$

If the logarithm is natural, entropy is measured in nats; if it is base 2, entropy is measured in bits. The choice of base changes only the unit.

For example, consider two four-dimensional spectra:

$$
\boldsymbol\lambda_{mathrm{pure}}=(1,0,0,0),
\qquad
\boldsymbol\lambda_{mathrm{mix}}=\left(\frac12,\frac12,0,0\right).
$$

Their purities and Rényi-2 entropies are

$$
\gamma_{mathrm{pure}}=1,
\qquad
S_{2,mathrm{pure}}=0,
$$

and

$$
\gamma_{mathrm{mix}}=\frac12,
\qquad
S_{2,mathrm{mix}}=\log2.
$$

The maximally mixed two-qubit state has $\lambda_i=1/4$, so

$$
\gamma_{I/4}=\frac14,
\qquad
S_2(I/4)=\log4.
$$

### B.3 Why SPB accesses Rényi-2 rather than von Neumann entropy

For a randomized measurement basis $U$, define

$$
P_U(x) =
\langle x|U\rho U^\dagger|x\rangle.
$$

SPB forms quadratic statistics such as $P_U(x)^2$ or the variance of $P_U(x)$ across random circuits and outcomes. These are two-copy quantities because

$$
P_U(x)^2 =
\operatorname{Tr}
\left[
(\rho\otimes\rho)
\left(U^\dagger|x\rangle\langle x|U\right)^{\otimes2}
\right].
$$

Averaging over Haar-random unitaries—or an exact unitary 2-design—reduces this two-copy operator to a combination of the identity and swap operators. The swap term yields

$$
\operatorname{Tr}\!\left[(\rho\otimes\rho)\,\mathrm{SWAP}\right] =
\operatorname{Tr}(\rho^2).
$$

Therefore the measured second moment determines $\gamma$, and hence $S_2$, without reconstructing every matrix element of $\rho$ [6]. Appendix D gives the full Haar-average and swap derivation used by SPB.

There is no analogous single second-moment identity for

$$
S_{\mathrm{vN}} =
-\sum_i\lambda_i\log\lambda_i.
$$

Purity supplies only the number $\sum_i\lambda_i^2$; it does not supply the complete set $\{\lambda_i\}$. Recovering von Neumann entropy generally requires the spectrum itself, full or structured tomography, or enough higher-order moments $\operatorname{Tr}(\rho^n)$ to constrain that spectrum. This is why reporting SPB as a measurement of von Neumann entropy would be too strong.

### B.4 Derivation of normalized purity

Ordinary purity ranges from $1/D$ to $1$. Rescale this interval to $[0,1]$:

$$
\mathcal P =
\frac{\operatorname{Tr}(\rho^2)-1/D}{1-1/D}.
$$

Since

$$
1-\frac1D =
\frac{D-1}{D},
$$

we obtain

$$
\boxed{\mathcal P =
\frac{D}{D-1}
\left(
\operatorname{Tr}(\rho^2)-\frac1D
\right)
}.
$$

For a pure state, $\operatorname{Tr}(\rho^2)=1$, giving $\mathcal P=1$. For $\rho=I/D$, $\operatorname{Tr}(\rho^2)=1/D$, giving $\mathcal P=0$.

The relation between normalized purity and Rényi-2 entropy is

$$
S_2 =
-\log\left[
\frac{1+(D-1)\mathcal P}{D}
\right].
$$

Normalized purity is convenient because its endpoints are zero and one. It should not be confused with $S_2$ itself, and the exponential fit in SPB is normally performed on $\sqrt{\mathcal P}$ under the depolarizing model, as derived in Appendix E.

<a id="appendix-c-irb-target-gate"></a>

## Appendix C — Extraction of a target-gate fidelity from interleaved RB

### C.1 Reference and interleaved experiments

Let $G$ be the target Clifford gate. For a CZ gate acting on two qubits, the Hilbert-space dimension is

$$
d=2^2=4.
$$

Run reference RB using sequences of $m$ random Clifford operations followed by the ideal recovery Clifford. Fit the mean survival probability to

$$
P_{\mathrm{ref}}(m) = A_{\mathrm{ref}}p_{\mathrm{ref}}^m+B_{\mathrm{ref}}.
$$

Run interleaved RB using the same depth set and, preferably, matched random Clifford draws, with $G$ inserted after every random Clifford. The final recovery operation must invert the complete ideal sequence, including all inserted gates. Fit

$$
P_{\mathrm{int}}(m) = A_{\mathrm{int}}p_{\mathrm{int}}^m+B_{\mathrm{int}}.
$$

The parameters $A$ and $B$ absorb state-preparation, measurement, and final-inversion effects. They need not be identical between the two experiments. Unless independently justified, do not fix $B$ to $1/d$.

The two datasets should use the same

- circuit depths;
- number of random sequences per depth;
- number of shots per sequence;
- Clifford compiler and primitive-gate definitions;
- calibration state and acquisition window.

Interleave or randomize the acquisition order of reference and interleaved circuits to reduce drift bias.

### C.2 Point estimate of the target-gate decay parameter

Under gate-independent Markovian noise, Clifford twirling maps the average reference noise to a depolarizing channel. If the reference layer retains polarization $p_{\mathrm{ref}}$ and the target gate retains polarization $p_G$, their composition retains

$$
p_{\mathrm{int}} \approx p_{\mathrm{ref}}p_G.
$$

Therefore, the IRB point estimate is

$$
\boxed{p_G^{\mathrm{est}} = \frac{p_{\mathrm{int}}}{p_{\mathrm{ref}}}}.
$$

This ratio approximately removes the decay associated with the random reference Clifford layer. It is a depolarizing or polarization parameter, not yet an average gate fidelity.

#### C.2.1 Why the polarization parameters multiply

The $d$-dimensional depolarizing channel with polarization parameter $p$ is

$$
\mathcal D_p(\rho) =
p\rho+(1-p)\frac{I}{d}.
$$

Apply first $\mathcal D_{p_b}$ and then $\mathcal D_{p_a}$:

$$
\begin{aligned}
\mathcal D_{p_a}\!\circ\mathcal D_{p_b}(\rho)
&=
p_a\left[p_b\rho+(1-p_b)\frac{I}{d}\right]
+(1-p_a)\frac{I}{d}\\
&=
p_ap_b\rho
+\left[p_a(1-p_b)+(1-p_a)\right]\frac{I}{d}\\
&=
p_ap_b\rho+(1-p_ap_b)\frac{I}{d}\\
&=
\mathcal D_{p_ap_b}(\rho).
\end{aligned}
$$

Thus depolarizing channels compose by multiplying their polarization parameters. In the idealized IRB model, one interleaved step contains the reference Clifford noise and the target-gate noise, so

$$
p_{\mathrm{int}} =
p_{\mathrm{ref}}p_G.
$$

Solving for the target-gate parameter gives

$$
p_G^{\mathrm{est}} =
\frac{p_{\mathrm{int}}}{p_{\mathrm{ref}}}.
$$

The equality is exact for the composed depolarizing-channel model. For real gate-dependent or non-Markovian noise, the ratio is an IRB point estimate and carries the systematic uncertainty discussed in the interleaved-RB literature [8].

#### C.2.2 From polarization to average infidelity

Let the ideal output for an arbitrary pure input be

$$
\rho_\psi =
|\psi\rangle\langle\psi|.
$$

After a depolarizing channel,

$$
\mathcal D_p(\rho_\psi) =
p\rho_\psi+(1-p)\frac{I}{d}.
$$

The state fidelity with the ideal output is

$$
\begin{aligned}
F_\psi
&=
\langle\psi|\mathcal D_p(\rho_\psi)|\psi\rangle\\
&=
p\langle\psi|\rho_\psi|\psi\rangle
+\frac{1-p}{d}\langle\psi|I|\psi\rangle\\
&=
p+\frac{1-p}{d}\\
&=
\frac{1+(d-1)p}{d}.
\end{aligned}
$$

This value is independent of $|\psi\rangle$, so averaging over all pure inputs gives the same average gate fidelity:

$$
F_{\mathrm{avg}}(\mathcal D_p) =
\frac{1+(d-1)p}{d}.
$$

The average gate infidelity is therefore

$$
\begin{aligned}
r
&=
1-F_{\mathrm{avg}}\\
&=
1-\frac{1+(d-1)p}{d}\\
&=
\frac{d-1}{d}(1-p).
\end{aligned}
$$

Equivalently,

$$
p =
1-\frac{d}{d-1}r.
$$

Applying this relation to $p_G^{\mathrm{est}}$ gives the estimated average gate infidelity

$$
\boxed{r_G^{\mathrm{est}} = \frac{d-1}{d}\left(1-p_G^{\mathrm{est}}\right)}.
$$

The estimated average gate fidelity is

$$
\boxed{F_G^{\mathrm{est}} = 1-r_G^{\mathrm{est}} = \frac{1+(d-1)p_G^{\mathrm{est}}}{d}}.
$$

For a two-qubit target gate,

$$
\boxed{r_G^{\mathrm{est}} = \frac34\left(1-\frac{p_{\mathrm{int}}}{p_{\mathrm{ref}}}\right)},
$$

and

$$
\boxed{F_G^{\mathrm{est}} = \frac{1+3p_{\mathrm{int}}/p_{\mathrm{ref}}}{4}}.
$$

#### C.2.3 Direct relation among the reference, interleaved, and target infidelities

Define the effective depolarizing infidelities associated with the fitted RB decays:

$$
r_{\mathrm{ref}} =
\frac{d-1}{d}(1-p_{\mathrm{ref}}),
\qquad
r_{\mathrm{int}} =
\frac{d-1}{d}(1-p_{\mathrm{int}}).
$$

Using

$$
p_k =
1-\frac{d}{d-1}r_k,
$$

in $p_{\mathrm{int}}=p_{\mathrm{ref}}p_G$ gives

$$
1-\frac{d}{d-1}r_{\mathrm{int}} =
\left(1-\frac{d}{d-1}r_{\mathrm{ref}}\right)
\left(1-\frac{d}{d-1}r_G\right).
$$

Expanding,

$$
r_{\mathrm{int}} =
r_{\mathrm{ref}}+r_G
-\frac{d}{d-1}r_{\mathrm{ref}}r_G.
$$

Therefore,

$$
\boxed{r_G^{\mathrm{est}} =
\frac{r_{\mathrm{int}}-r_{\mathrm{ref}}}
{1-\dfrac{d}{d-1}r_{\mathrm{ref}}}
}.
$$

This is equivalent to

$$
r_G^{\mathrm{est}} =
\frac{d-1}{d}
\left(1-\frac{p_{\mathrm{int}}}{p_{\mathrm{ref}}}\right).
$$

When all errors are small, the product term is second order, and the familiar approximation is

$$
\boxed{r_G^{\mathrm{est}} \approx
r_{\mathrm{int}}-r_{\mathrm{ref}}}.
$$

Thus, subtracting the two RB infidelities is only the small-error approximation. The decay-parameter ratio retains the finite-error correction implied by the depolarizing composition model.

### C.3 Worked two-qubit example

Suppose

$$
p_{\mathrm{ref}}=0.960,
\qquad
p_{\mathrm{int}}=0.948.
$$

Then

$$
p_G^{\mathrm{est}} = \frac{0.948}{0.960}=0.9875.
$$

The effective reference and interleaved infidelities are

$$
r_{\mathrm{ref}} =
\frac34(1-0.960)=0.030,
$$

and

$$
r_{\mathrm{int}} =
\frac34(1-0.948)=0.039.
$$

Using the direct infidelity relation,

$$
r_G^{\mathrm{est}} =
\frac{0.039-0.030}{1-\frac43(0.030)}
=\frac{0.009}{0.960}
=0.009375.
$$

The naive subtraction would give $0.039-0.030=0.009$. The ratio method supplies the finite-error correction and gives $0.009375$.

For $d=4$,

$$
r_G^{\mathrm{est}} = \frac34(1-0.9875)=0.009375,
$$

and

$$
F_G^{\mathrm{est}} = 1-0.009375=0.990625\approx99.06\%.
$$

For these values, the first candidate in the systematic bound is

$$
E_1 = \frac34\left[\left|0.960-0.9875\right|+(1-0.960)\right]=0.050625.
$$

It is smaller than the general second candidate, so $E=0.050625$. The rigorous systematic infidelity interval is consequently

$$
r_G\in[0,0.0600],
$$

or, equivalently,

$$
F_G\in[0.9400,1].
$$

This example illustrates that the rigorous theoretical bound can be much wider than the statistical confidence interval. A complete report should include the point estimate, bootstrap confidence interval, systematic interval, fit diagnostics, and leakage.


---

<a id="appendix-d-random-moments"></a>

## Appendix D — Random probability moments, Haar averages, and unitary 2-designs

### D.1 Porter–Thomas moments

For a finite-dimensional Haar-random state,

$$
f(P)=(D-1)(1-P)^{D-2}.
$$

The mean is

$$
\mathbb E[P] =
(D-1)\int_0^1P(1-P)^{D-2}\,dP =
\frac1D.
$$

For the second moment,

$$
\mathbb E[P^2] =
(D-1)\int_0^1P^2(1-P)^{D-2}\,dP.
$$

Using

$$
B(a,b)=\int_0^1x^{a-1}(1-x)^{b-1}\,dx =
\frac{\Gamma(a)\Gamma(b)}{\Gamma(a+b)},
$$

identify $a=3$ and $b=D-1$:

$$
\mathbb E[P^2] =(D-1)B(3,D-1).
$$

Therefore,

$$
\mathbb E[P^2] =(D-1)
\frac{\Gamma(3)\Gamma(D-1)}{\Gamma(D+2)} =(D-1)
\frac{2(D-2)!}{(D+1)!}.
$$

Since

$$
(D+1)!=(D+1)D(D-1)(D-2)!,
$$

we obtain

$$
\boxed{\mathbb E[P^2]=\frac{2}{D(D+1)}
}.
$$

The variance is

$$
\operatorname{Var}_{\mathrm{PT}}(P) =
\mathbb E[P^2]-\mathbb E[P]^2 =
\frac{2}{D(D+1)}-\frac1{D^2},
$$

so

$$
\boxed{\operatorname{Var}_{\mathrm{PT}}(P) =
\frac{D-1}{D^2(D+1)}
}.
$$

### D.2 From randomized probabilities to state purity

Let $\rho$ be a state in dimension $D$. After applying a random unitary $U$, the probability of obtaining a fixed computational-basis outcome $x$ is

$$
P_U(x) = \langle x|U\rho U^\dagger|x\rangle.
$$

Define $|\psi\rangle=U^\dagger|x\rangle$. For Haar-random $U$ and fixed $x$, $|\psi\rangle$ is a Haar-random pure state, and

$$
P_U(x) = \langle\psi|\rho|\psi\rangle.
$$

The squared probability can be written on two copies of the Hilbert space:

$$
P_U(x)^2 = \operatorname{Tr}\!\left[(\rho\otimes\rho)|\psi\rangle\langle\psi|^{\otimes2}\right].
$$

Averaging over the random state gives

$$
\mathbb E_U[P_U(x)^2] = \operatorname{Tr}\!\left[(\rho\otimes\rho)\,\mathbb E_\psi\!\left(|\psi\rangle\langle\psi|^{\otimes2}\right)\right].
$$

### D.3 Haar average of two copies

The state $|\psi\rangle^{\otimes2}$ is invariant under exchanging its two copies, so it lies entirely in the symmetric subspace. The projector onto that subspace is

$$
\Pi_{\mathrm{sym}} = \frac{I+\mathsf S}{2},
$$

where $\mathsf S$ is the swap operator. Haar invariance implies that the averaged two-copy state is uniform within the symmetric subspace:

$$
\mathbb E_\psi\!\left[|\psi\rangle\langle\psi|^{\otimes2}\right] = c\,\Pi_{\mathrm{sym}}.
$$

Since the symmetric subspace has dimension $D(D+1)/2$ and the averaged state has trace one,

$$
1 = c\operatorname{Tr}(\Pi_{\mathrm{sym}})=c\frac{D(D+1)}2,
$$

so

$$
c = \frac{2}{D(D+1)}.
$$

Therefore,

$$
\boxed{\mathbb E_\psi\!\left[|\psi\rangle\langle\psi|^{\otimes2}\right] = \frac{I+\mathsf S}{D(D+1)}}.
$$

### D.4 The swap trick

For arbitrary operators $A$ and $B$,

$$
\operatorname{Tr}[(A\otimes B)\mathsf S] = \operatorname{Tr}(AB).
$$

Using $\mathsf S=\sum_{ij}|i\rangle\langle j|\otimes|j\rangle\langle i|$,

$$
\begin{aligned}
\operatorname{Tr}[(A\otimes B)\mathsf S]
&=\sum_{ij}\langle j|A|i\rangle\langle i|B|j\rangle\\
&=\operatorname{Tr}(AB).
\end{aligned}
$$

Consequently,

$$
\operatorname{Tr}[(\rho\otimes\rho)I] = \operatorname{Tr}(\rho)^2=1,
$$

and

$$
\operatorname{Tr}[(\rho\otimes\rho)\mathsf S] = \operatorname{Tr}(\rho^2).
$$

Substitution into the two-copy average gives

$$
\boxed{\mathbb E_U[P_U(x)^2] = \frac{1+\operatorname{Tr}(\rho^2)}{D(D+1)}}.
$$

The first moment follows from $\mathbb E_\psi[|\psi\rangle\langle\psi|]=I/D$:

$$
\mathbb E_U[P_U(x)] = \frac1D.
$$

Therefore,

$$
\begin{aligned}
\operatorname{Var}_U[P_U(x)]
&=\mathbb E_U[P_U(x)^2]-\mathbb E_U[P_U(x)]^2\\
&=\frac{1+\operatorname{Tr}(\rho^2)}{D(D+1)}-\frac1{D^2}\\
&=\boxed{\frac{D\operatorname{Tr}(\rho^2)-1}{D^2(D+1)}}.
\end{aligned}
$$

For a pure state, $\operatorname{Tr}(\rho^2)=1$, recovering the Porter–Thomas variance. For the maximally mixed state, $\operatorname{Tr}(\rho^2)=1/D$, and the variance vanishes.

### D.5 Why a unitary 2-design is sufficient

The squared probability contains two copies of $U$ and two copies of $U^\dagger$:

$$
P_U(x)^2 = \operatorname{Tr}\!\left[(|x\rangle\langle x|)^{\otimes2}U^{\otimes2}\rho^{\otimes2}(U^\dagger)^{\otimes2}\right].
$$

Its ensemble average therefore depends only on the second-order unitary moment

$$
\mathbb E_U\!\left[U^{\otimes2}X(U^\dagger)^{\otimes2}\right].
$$

An exact unitary 2-design is an ensemble $\mathcal E$ whose second-order moment equals the Haar average:

$$
\mathbb E_{U\sim\mathcal E}\!\left[U^{\otimes2}X(U^\dagger)^{\otimes2}\right] = \mathbb E_{U\sim\mathrm{Haar}}\!\left[U^{\otimes2}X(U^\dagger)^{\otimes2}\right].
$$

Therefore, an exact 2-design gives the same $\mathbb E[P_U(x)^2]$ and probability variance as Haar-random unitaries. A finite-depth random circuit is generally only an approximate 2-design; insufficient scrambling can bias the inferred purity and should be checked through simulation or convergence with circuit depth.

Finally, dividing the measured variance by the pure-state Porter–Thomas variance gives the normalized purity:

$$
\boxed{\mathcal P = \frac{\operatorname{Var}_U[P_U(x)]}{\operatorname{Var}_{\mathrm{PT}}(P)}=\frac{D\operatorname{Tr}(\rho^2)-1}{D-1}}.
$$

<a id="appendix-d6-discrete-ensemble"></a>

### D.6 Validating the actual discrete circuit ensemble

Suppose each two-qubit cycle has the form

$$
\mathcal C_j = \mathrm{CZ}\left(G_{1,j}\otimes G_{2,j}\right),
$$

where each $G_{k,j}$ is selected from a finite set such as

$$
\left\{X_{\pm\pi/2},Y_{\pm\pi/2},Z_{\pm\pi/2},X_\pi,Y_\pi,Z_\pi\right\}.
$$

Every listed primitive is a Clifford operation, and CZ is also Clifford. The complete circuit therefore remains in the two-qubit Clifford group. Local Cliffords together with CZ can generate that group, so sufficiently mixed random products can reproduce the Haar second moment. Nevertheless, three statements must be kept separate:

1. Uniform sampling from the complete Clifford group is an exact 2-design.
2. Sampling one primitive from the listed gate set is generally not a 2-design.
3. A finite-depth random walk generated by those primitives may approach a 2-design, but its convergence must be checked.

For each depth $m$, generate many ideal circuits using exactly the same gate probabilities and ordering as the experiment. Calculate

$$
P_U^{\mathrm{ideal}}(x) = |\langle x|U|00\rangle|^2
$$

for every circuit instance and output string, then evaluate

$$
\mu_{\mathrm{ideal}}(m) = \mathbb E_{U,x}[P_U^{\mathrm{ideal}}(x)]
$$

and

$$
V_{\mathrm{ideal}}(m) = \operatorname{Var}_{U,x}[P_U^{\mathrm{ideal}}(x)].
$$

Compare these with the Haar predictions

$$
\mu_{\mathrm{Haar}} = \frac1D
$$

and

$$
V_{\mathrm{Haar}} = \frac{D-1}{D^2(D+1)}.
$$

For two qubits,

$$
D=4,\qquad \mu_{\mathrm{Haar}}=\frac14,\qquad V_{\mathrm{Haar}}=\frac3{80}=0.0375.
$$

Convergence of $V_{\mathrm{ideal}}(m)$ toward $3/80$ is a practical check that the circuit ensemble reproduces the second moment relevant to SPB for the chosen input and measurement. A stronger, state-independent test compares the ensemble second-moment superoperator

$$
\mathcal M_{\mathcal E}(A) = \mathbb E_{U\sim\mathcal E}\!\left[U^{\otimes2}A(U^\dagger)^{\otimes2}\right]
$$

with the Haar twirl.

If the finite-depth ideal variance differs appreciably from the Haar value, then under the depolarizing model it is safer to use the ensemble-specific normalization

$$
\boxed{\mathcal P_{\mathrm{est}}(m) = \frac{V_{\mathrm{exp,corr}}(m)}{V_{\mathrm{ideal}}(m)}}.
$$

Here $V_{\mathrm{exp,corr}}$ is the measured probability variance after subtracting finite-shot sampling variance. More generally, if the analysis convention leaves a nonzero mixed-state baseline $V_{\mathrm{mixed}}$, use

$$
\boxed{\mathcal P_{\mathrm{est}}(m) = \frac{V_{\mathrm{exp,corr}}(m)-V_{\mathrm{mixed}}}{V_{\mathrm{ideal}}(m)-V_{\mathrm{mixed}}}}.
$$

This calibration removes finite-depth and finite-ensemble structure from the ideal circuit sampler. It does not establish full Haar randomness: a Clifford ensemble can match the Haar second moment while retaining discrete, non-Porter–Thomas higher-order statistics.

<a id="appendix-e-p2"></a>

## Appendix E — Why normalized purity equals $p^2$

Let

$$
\rho=p\Pi+(1-p)\frac ID,
\qquad
\Pi=|\psi\rangle\langle\psi|.
$$

Because $\Pi^2=\Pi$, $\Pi I=\Pi$, and $I^2=I$,

$$
\rho^2 =
p^2\Pi
+
\frac{2p(1-p)}D\Pi
+
\frac{(1-p)^2}{D^2}I.
$$

Taking the trace gives

$$
\operatorname{Tr}(\rho^2) =
p^2
+
\frac{2p(1-p)}D
+
\frac{(1-p)^2}D.
$$

Since

$$
2p(1-p)+(1-p)^2=1-p^2,
$$

we have

$$
\operatorname{Tr}(\rho^2) =
p^2+\frac{1-p^2}{D} =
\frac1D+\left(1-\frac1D\right)p^2.
$$

Substitution into normalized purity yields

$$
\mathcal P =
\frac{D}{D-1}
\left[
\frac1D+\left(1-\frac1D\right)p^2-\frac1D
\right] =p^2.
$$

Thus,

$$
\boxed{\sqrt{\mathcal P}=p}.
$$

<a id="appendix-f-bitstrings"></a>

## Appendix F — Finite-shot correction and bitstring averaging

### F.1 Why all bitstrings are recommended

For circuit instance $j$, let

$$
\mathbf P_j = \left[P_j(0),\ldots,P_j(D-1)\right].
$$

For a Haar-random or exact 2-design ensemble, every fixed outcome has the same distribution over circuits. A single fixed outcome such as $x=00$ is therefore sufficient in principle. Using all outcomes is preferable because

- the full count vector is already obtained from the same shots;
- it provides more information per random circuit;
- it permits direct checks for outcome-dependent readout bias;
- it is less sensitive to incomplete output symmetry at shallow depth.

The pooled physical variance is

$$
V(m) =
\frac{1}{N_{\mathrm{circ}}D}
\sum_{j,x}
\left[P_j(x)-\frac1D\right]^2.
$$

Although all outcomes enter this expression, they are not independent because

$$
\sum_xP_j(x)=1.
$$

Uncertainty must therefore be evaluated by resampling complete circuit instances rather than individual $(j,x)$ entries.

### F.2 Shot noise in measured frequencies

For $N$ shots of circuit $j$, let $n_{j,x}$ be the count for outcome $x$ and

$$
\widehat P_j(x)=\frac{n_{j,x}}{N}.
$$

Conditioned on the true probability, the marginal binomial variance is

$$
\operatorname{Var}[\widehat P_j(x)\mid P_j(x)] = \frac{P_j(x)[1-P_j(x)]}{N}.
$$

Consequently, directly taking the variance of the observed frequencies adds classical sampling variance and overestimates the quantum-state purity.

### F.3 Unbiased factorial-moment estimator

For raw multinomial counts, an unbiased estimator of $P_j(x)^2$ is

$$
\widehat{P_j(x)^2} = \frac{n_{j,x}(n_{j,x}-1)}{N(N-1)}.
$$

Since pooling all bitstrings fixes the mean probability exactly to $1/D$, an unbiased estimator of the physical speckle variance is

$$
\boxed{\widehat V(m) =
\frac{1}{N_{\mathrm{circ}}D}
\sum_{j,x}
\frac{n_{j,x}(n_{j,x}-1)}{N(N-1)}
-\frac1{D^2}}.
$$

The normalized-purity estimator is

$$
\boxed{\widehat{\mathcal P}(m) =
\frac{D^2(D+1)}{D-1}\widehat V(m)}.
$$

For two qubits,

$$
\boxed{\widehat{\mathcal P}(m) = \frac{80}{3}\widehat V(m)}.
$$

If the number of shots depends on the circuit, replace $N$ with the corresponding $N_j$ inside the sum.

### F.4 Using only one outcome

If only $x=00$ is used, estimate

$$
V_{00}(m) = \operatorname{Var}_j[P_j(00)]
$$

over independent random circuits and correct its shot-noise contribution. This method is valid only when the ensemble gives the required first and second moments for that fixed outcome. Verify in ideal simulation that

$$
V_{00}^{\mathrm{ideal}}(m)\approx
V_{01}^{\mathrm{ideal}}(m)\approx
V_{10}^{\mathrm{ideal}}(m)\approx
V_{11}^{\mathrm{ideal}}(m).
$$

For a shallow or incompletely mixed ensemble, normalize using the simulated fixed-outcome ideal variance rather than automatically using the Haar value.

### F.5 Ensemble-specific normalization

If the actual ideal circuit ensemble has variance $V_{\mathrm{ideal}}(m)$ different from the Haar value, use

$$
\boxed{\mathcal P_{\mathrm{est}}(m) = \frac{V_{\mathrm{exp,corr}}(m)}{V_{\mathrm{ideal}}(m)}}
$$

under the depolarizing model. If the analysis convention has a nonzero mixed-state baseline, use

$$
\boxed{\mathcal P_{\mathrm{est}}(m) =
\frac{V_{\mathrm{exp,corr}}(m)-V_{\mathrm{mixed}}}
{V_{\mathrm{ideal}}(m)-V_{\mathrm{mixed}}}}.
$$

### F.6 Readout correction and uncertainty

The factorial-moment formula assumes raw multinomial counts. If readout-error mitigation transforms the counts into corrected probabilities, propagate shot noise through the same correction map, preferably by resampling raw counts and rerunning the complete correction and purity analysis.

Recommended bootstrap procedure:

1. Resample complete random-circuit instances at each depth.
2. Keep the full bitstring count vector for every selected circuit.
3. Resample counts from the corresponding multinomial distribution when including shot uncertainty.
4. Apply the same readout correction used for the reported data.
5. Recalculate $\widehat V(m)$ and $\widehat{\mathcal P}(m)$.
6. Fit the purity decay and form confidence intervals from the bootstrap distribution.

Record the selected estimator, readout treatment, number of circuits, number of shots, and bootstrap convention.

<a id="appendix-g-1q-layer"></a>

## Appendix G — Combining the two 1Q purity parameters

The 15 nonidentity two-qubit Pauli operators are divided into

$$
\{XI,YI,ZI\},
$$

$$
\{IX,IY,IZ\},
$$

and nine two-body products

$$
\{XX,XY,XZ,YX,YY,YZ,ZX,ZY,ZZ\}.
$$

If local depolarizing channels have polarization parameters $p_1$ and $p_2$, the corresponding Pauli components decay as

$$
p_1,
\qquad
p_2,
\qquad
p_1p_2,
$$

respectively. Purity depends on the squared Pauli-vector components. Averaging over the 15 nonidentity directions gives

$$
p_{\mathrm{1Q\ layer}}^2 =
\frac{3p_1^2+3p_2^2+9p_1^2p_2^2}{15}.
$$

Therefore,

$$
\boxed{p_{\mathrm{1Q\ layer}} =
\sqrt{
\frac{3p_1^2+3p_2^2+9p_1^2p_2^2}{15}
}
}.
$$

<a id="appendix-h-depolarizing-fidelity"></a>

## Appendix H — Depolarizing parameter and average gate fidelity

For the depolarizing channel

$$
\mathcal E(\rho) =
p\rho+(1-p)\frac ID,
$$

the fidelity for any pure input $|\psi\rangle$ is

$$
\langle\psi|\mathcal E(|\psi\rangle\langle\psi|)|\psi\rangle =
p+\frac{1-p}{D}.
$$

Therefore,

$$
F_{\mathrm{avg}} =
p+\frac{1-p}{D} =
\frac{1+(D-1)p}{D}.
$$

For two qubits, $D=4$:

$$
\boxed{F_{\mathrm{avg}}=\frac{1+3p}{4}},
$$

$$
\boxed{r_{\mathrm{avg}}=\frac34(1-p)}.
$$

## Appendix I — Error conventions

| Quantity | Definition | Comment |
|---|---|---|
| Decay parameter | $p$ | Polarization retained per layer |
| Polarization loss | $1-p$ | Sometimes called Pauli error |
| Average gate fidelity | $[1+(D-1)p]/D$ | Under depolarizing model |
| Average gate infidelity | $(D-1)(1-p)/D$ | For two qubits: $3(1-p)/4$ |
| Error per Clifford | Extracted from RB | Depends on Clifford decomposition |
| Error per XEB cycle | Extracted from XEB/SPB | Includes all gates in one cycle |
| Error per primitive gate | Decomposed estimate | Requires gate-count/model assumptions |

Always state which convention is being reported.

## Appendix J — Uncertainty propagation

Recommended approach: bootstrap the complete pipeline.

1. Resample random circuit instances at each depth.
2. Optionally resample measurement outcomes within each circuit.
3. Recalculate XEB and purity at every depth.
4. Refit $p_{\mathrm{cycle}}$, $p_1$, and $p_2$.
5. Recalculate $p_{\mathrm{1Q\ layer}}$, $p_{\mathrm{CZ}}$, and $F_{\mathrm{CZ}}$.
6. Use the bootstrap distribution for confidence intervals.

This automatically propagates nonlinearities and correlations through

$$
p_{\mathrm{CZ}} =
\frac{p_{\mathrm{cycle}}}{p_{\mathrm{1Q\ layer}}}.
$$

Record the number of bootstrap samples and confidence-interval convention:

```text
Bootstrap samples: [ ]
Confidence interval: [percentile / BCa / other]
Confidence level: [ ]
```

## Appendix K — Reproducibility checklist

- **Device / cooldown:** [ ]
- **Qubit pair:** [ ]
- **CZ type:** [diabatic / adiabatic / other]
- **CZ duration:** [ ]
- **$T_1$ for each qubit:** [ ]
- **Ramsey $T_2^*$ for each qubit:** [ ]
- **Echo $T_{2e}$ for each qubit:** [ ]
- **Static Ramsey/echo coherence estimates:** [ ]
- **1Q-layer duration:** [ ]
- **Total cycle duration:** [ ]
- **Cycle depths:** [ ]
- **Random circuits per depth:** [ ]
- **Shots per circuit:** [ ]
- **Random 1Q gate ensemble:** [ ]
- **Primitive-gate selection probabilities:** [ ]
- **Ideal ensemble variance versus depth:** [ ]
- **Haar value or ensemble-specific SPB normalization:** [ ]
- **Purity outcomes:** [all bitstrings / fixed outcome]
- **Fixed-outcome symmetry check, if applicable:** [ ]
- **Readout correction:** [ ]
- **Leakage classifier:** [ ]
- **SPB finite-shot estimator:** [factorial moment / subtraction / resampling / other]
- **Bootstrap resampling unit:** [complete circuit instance]
- **Fit model and parameter bounds:** [ ]
- **Bootstrap method:** [ ]
- **Reference-RB decay $p_{\mathrm{ref}}$:** [ ]
- **Interleaved-RB decay $p_{\mathrm{int}}$:** [ ]
- **IRB point estimate and statistical interval:** [ ]
- **IRB systematic bound $E$:** [ ]
- **Software repository / commit:** [ ]
- **Calibration timestamp / identifiers:** [ ]

## References

1. E. A. Sete *et al.*, “Error budget of a parametric resonance entangling gate with a tunable coupler,” *Physical Review Applied* **22**, 014059 (2024). [DOI: 10.1103/PhysRevApplied.22.014059](https://doi.org/10.1103/PhysRevApplied.22.014059).
2. T. Abad *et al.*, “Universal Fidelity Reduction of Quantum Operations from Weak Dissipation,” *Physical Review Letters* **129**, 150504 (2022). [DOI: 10.1103/PhysRevLett.129.150504](https://doi.org/10.1103/PhysRevLett.129.150504).
3. F. Arute *et al.*, “Quantum supremacy using a programmable superconducting processor,” *Nature* **574**, 505–510 (2019). Supplementary Information, especially Sec. VI.C. [arXiv:1910.11333](https://arxiv.org/abs/1910.11333).
4. J. J. Wallman *et al.*, “Estimating the coherence of noise,” *New Journal of Physics* **17**, 113020 (2015). [arXiv:1503.07865](https://arxiv.org/abs/1503.07865).
5. A. Rényi, “On measures of entropy and information,” in *Proceedings of the Fourth Berkeley Symposium on Mathematical Statistics and Probability*, Vol. 1, pp. 547–561 (1961). [Project Euclid](https://projecteuclid.org/euclid.bsmsp/1200512181).
6. T. Brydges *et al.*, “Probing Rényi entanglement entropy via randomized measurements,” *Science* **364**, 260–263 (2019). [arXiv:1806.05747](https://arxiv.org/abs/1806.05747).
7. E. Magesan, J. M. Gambetta, and J. Emerson, “Scalable and robust randomized benchmarking of quantum processes,” *Physical Review Letters* **106**, 180504 (2011). [arXiv:1009.3639](https://arxiv.org/abs/1009.3639).
8. E. Magesan *et al.*, “Efficient measurement of quantum gate error by interleaved randomized benchmarking,” *Physical Review Letters* **109**, 080505 (2012). [arXiv:1203.4550](https://arxiv.org/abs/1203.4550).
9. A. D. Córcoles *et al.*, “Process verification of two-qubit quantum gates by randomized benchmarking,” *Physical Review A* **87**, 030301(R) (2013). [arXiv:1210.7011](https://arxiv.org/abs/1210.7011).
10. S. Boixo *et al.*, “Characterizing quantum supremacy in near-term devices,” *Nature Physics* **14**, 595–600 (2018). [arXiv:1608.00263](https://arxiv.org/abs/1608.00263).
11. C. Dankert, R. Cleve, J. Emerson, and E. Livine, “Exact and approximate unitary 2-designs and their application to fidelity estimation,” *Physical Review A* **80**, 012304 (2009). [DOI: 10.1103/PhysRevA.80.012304](https://doi.org/10.1103/PhysRevA.80.012304).
12. A. W. Harrow and R. A. Low, “Random quantum circuits are approximate 2-designs,” *Communications in Mathematical Physics* **291**, 257–302 (2009). [DOI: 10.1007/s00220-009-0873-6](https://doi.org/10.1007/s00220-009-0873-6).
13. M. A. Nielsen, “A simple formula for the average gate fidelity of a quantum dynamical operation,” *Physics Letters A* **303**, 249–252 (2002). [arXiv:quant-ph/0205035](https://arxiv.org/abs/quant-ph/0205035).
14. IBM Quantum, “`coherence_limit`,” legacy Qiskit Ignis documentation. [IBM Quantum documentation](https://quantum.cloud.ibm.com/docs/api/qiskit/0.27/qiskit.ignis.verification.coherence_limit).
