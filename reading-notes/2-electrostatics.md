# 2.1.2 Coulomb's Law

"The force points along the line from *q* to *Q*; it is repulsive if *q* and *Q* have the same sign, and attractive if their signs are opposite."

# 2.1.3 The Electric Field

```math
\vec{F}=\vec{F}_{1}+\vec{F}_{2}+\cdots=\frac{1}{4\pi\epsilon_{0}} \left( \frac{q_{1}Q}{\mathcal{r}^{2}_{1}} \hat{\mathcal{r}}_{1} + \cdots \right)
```
So,

```math
\vec{F}=Q\vec{E}
```
where

```math
\vec{E}(r)\equiv \frac{1}{4 \pi \epsilon _{0}} \sum_{\mathcal{i}=1}^{n} \frac{q_{i}}{\mathcal{r}_{i}}\hat{\mathcal{r}}_{i}
```

# 2.2.1 Field Lines, Flux, and Gauss's Law

"... [field lines] cannot simply terminate in midair... If they *did*, the divergence of $\vec{E}$ would not be zero, and ... that cannot happen in empty space."

## Gauss's Law

"... the flux through any **closed** surface is a measure ofthe total charge inside ... the field lines that originate on a positive charge must either pass out through the surface or else terminate on a negative charge."

"... a charge **outside** the surface will contribute nothing to the total flux, since its field lines pass in one side and out the other."


## Point charge at the origin 

"In the case of a point charge *q* at the origin, the flux of $\vec{E}$ through a spherical surface of radius *r* is 

```math
\oint \vec{E} \bullet d\vec{a} = \int \frac{1}{4\pi\epsilon_{0}} \left(\frac{q}{r^{2}} \hat{r} \right) \bullet \left(r^{2} \sin({\theta}) \, d\theta \, d\phi \, \hat{r} \right) = \frac{1}{\epsilon_{0}} q
```

Radius cancels because surface area and charge density scale inversely.

I.e., the size of a sphere has no effect on the flux of charge flowing through it, unless the sphere's size change results in the inclusion or exclusion of a source charge.

"... the flux thrugh any surface enclosing the charge is $\frac{q}{\epsilon_{0}}$."

## Dispersed charges enclosed in a surface

The total field

```math
\vec{E} = \sum^{n}_{\mathcal{i}=1} \vec{E}_{\mathcal{i}}
```

And the flux through the surface
```math
\oint \vec{E} \bullet d\vec{a} = \sum^{n}_{\mathcal{i}=1} \left( \oint \vec{E}_{\mathcal{i}} \bullet d\vec{a} \right) = \sum^{n}_{\mathcal{i}=1} \left( \frac{1}{\epsilon_{0}} q_{\mathcal{i}}\right)
```

And for any closed surface
```math
\oint \vec{E} \bullet d\vec{a} = \frac{1}{\epsilon_{0}} Q_{\text{enc}}
```

where $Q_{\text{enc}}$ is the total charge enclosed.

## Gauss's Law in differential form

```math
\nabla \bullet \vec{E} = \frac{1}{\epsilon_{0}} \rho
```

# 2.2.4 The Curl of E

## Point charge at the origin

Gotta be zero, obvi.

"In spherical coordinats, $d\vec{l} = dr \, \hat{r} + r \, d\theta \, \hat{\theta} + r \sin (\theta) \, d\phi \, \hat{\phi}$, so 

```math
\vec{E} \bullet d\vec{l} = \frac{1}{4\pi\epsilon_{0}} \frac{q}{r^{2}} dr
```

and

```math
\int^{b}_{a} \vec{E} \bullet d\vec{l} = \frac{1}{4\pi\epsilon_{0}} \int^{b}_{a} \frac{q}{r^{2}} dr = \frac{1}{4\pi\epsilon_{0}} \left( \frac{q}{r_{a}} - \frac{q}{r_{b}} \right)
```

The integral around a closed path is zero, 

```math
\oint \vec{E} \bullet d\vec{l} = 0
```

So Stokes' Theorem results in

```math
\nabla \times \vec{E} = \vec{0}
```
