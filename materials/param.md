## hammurabi X Param class

The ``Param`` class is designed for storing, parsing and using simulation related parameters in a collective way.
A parameter may be used in controlling the simulation resolution, output type, etc., or in defining galactic components.
Instead of presenting a method list, we provide a parameter list which would help users/developers/contributers to have a clear view.

- [header file](https://github.com/hammurabi-dev/hammurabiX/tree/master/include/param.h)
- [source file](https://github.com/hammurabi-dev/hammurabiX/tree/master/source/param/param.cc)

## function list:

- **``Param::Param``**
> input arguments
```
const std::string (parameter-set file name)
```
> return
```
-
```
> It parses the parameters from the XML type parameter file.

- **``Param::obs_param``**
> input arguments
```
tinyxml2::XMLDocument * (parameter-set)
```
> return
```
-
```
> It initializes the parameters (directly) related to observable outputs.

- **``Param::breg_param``**
> input arguments
```
tinyxml2::XMLDocument * (parameter-set)
```
> return
```
-
```
> It initializes the parameters related to regular magnetic fields.

- **``Param::brnd_param``**
> input arguments
```
tinyxml2::XMLDocument * (parameter-set)
```
> return
```
-
```
> It initializes the parameters related to random magnetic fields.

- **``Param::tereg_param``**
> input arguments
```
tinyxml2::XMLDocument * (parameter-set)
```
> return
```
-
```
> It initializes the parameters related to regular thermal electron fields.

- **``Param::ternd_param``**
> input arguments
```
tinyxml2::XMLDocument * (parameter-set)
```
> return
```
-
```
> It initializes the parameters related to random thermal electron fields.

- **``Param::cre_param``**
> input arguments
```
tinyxml2::XMLDocument * (parameter-set)
```
> return
```
-
```
> It initializes the parameters related to cosmic ray electron fields.

## parameter list:

### model independent parameters:

#### param_obs_grid
> Observable grid parameters.

- **``write_permission``**
> It tells if any observable output is expected. 
Its default value is false.

- **``nside_dm``**
> It defines the output map resolution of dispersion measure.

- **``nside_fd``**
> It defines the output map resolution of Fraraday rotation.

- **``nside_sync``**
> It is a vector of unsigned integers, since one simulation routine can provide synchrotron emission at various frequencies.
It defines the output map resolution of synchrotron emission.

- **``total_shell``**
> It defines the number of total shperical shells in simulation.

- **``nside_shell``**
> It defines the spherical resolution for each shell, from the inner shell to the outer shell.
It is a vector of unsigned integers.

- **``cut_shell``**
> It defines the ratios of shell dividing radius with respect to the simulation radius limit ``oc_r_min`` and ``oc_r_max``.
It is a vector of doubles.

- **``radii_shell``**
> It defines the physical shell dividing radii.
It is a vector of doubles.
It is calculated by using ``cut_shell``, ``oc_r_min`` and ``oc_r_max``.

- **``oc_r_min``**
> It defines the minimal physical simulation spherical radius with respect to the observer.

- **``oc_r_max``**
> It defines the maximal physical simulation spherical radius with respect to the observer.

- **``gc_r_min``**
> It defines the minimal physical simulation spherical radius with respect to the galactic center.

- **``gc_r_max``**
> It defines the maximal physical simulation spherical radius with respect to the galactic center.

- **``gc_z_min``**
> It defines the lowest physical simulation z direction position with respect to the galactic center.

- **``gc_z_max``**
> It defines the highest physical simulation z direction position with respect to the galactic center.

- **``oc_r_res``**
> It defines the LoS integral resolution for all shells.

- **``do_dm``**
> It tells if dispersion measure map is required as simulation output.
Its default value is false.

- **``do_fd``**
> It tells if Faraday depth map is required as simulation output.
Its default value is false.

- **``do_sync``**
> It tells if synchrotron emission map is required as simulation output.
Its default value is false.

- ** ``sim_fd_name``**
> It defines the file name of Faraday depth output map.

- **``sim_dm_name``**
> It defines the file name of dispersion measure output map.

- **``sim_sync_name``**
> It defines the file name of synchrotron emission output map.

-** ``do_mask``**
> It tells if masking is required in observable outputs.
Its default value is false.

-** ``mask_name``**
> It defines the input mask map file name.
Note that the mask map is applied universally to all output observables.

#### param_breg_grid
> Regular magnetic field grid parameters.

- **``filename``**
> Binary file name of numerical regular magnetic field input.

- **``build_permission``**
> Permission for building the grid for regular magnetic field.

- **``read_permission``**
> Permission for reading in external regular magnetic field.

- **``write_permission``**
> Permission for writing out internal regular magnetic field.

- **``x_max``**
> Upper limit of x direction grid physical range.

- **``x_min``**
> Lower limit of x direction grid physical range.

- **``y_max``**
> Upper limit of y direction grid physical range.

- **``y_min``**
> Lower limit of y direction grid physical range.

- **``z_max``**
> Upper limit of z direction grid physical range.

- **``z_min``**
> Lower limit of z direction grid physical range.

- **``nx``**
> Number of grid vertices (or samples) in x direction.

- **``ny``**
> Number of grid vertices (or samples) in y direction.

- **``nz``**
> Number of grid vertices (or samples) in z direction.

- **``full_size``**
> Full number of grid vertices (or samples), equals to the multiplication of ``nx``, ``ny``, and ``nz``.

#### param_brnd_grid
> Random magnetic field grid parameters.

- **``filename``**
> Binary file name of numerical random magnetic field input.

- **``build_permission``**
> Permission for building the grid for random magnetic field.

- **``read_permission``**
> Permission for reading in external random magnetic field.

- **``write_permission``**
> Permission for writing out internal random magnetic field.

- **``x_max``**
> Upper limit of x direction grid physical range.

- **``x_min``**
> Lower limit of x direction grid physical range.

- **``y_max``**
> Upper limit of y direction grid physical range.

- **``y_min``**
> Lower limit of y direction grid physical range.

- **``z_max``**
> Upper limit of z direction grid physical range.

- **``z_min``**
> Lower limit of z direction grid physical range.

- **``nx``**
> Number of grid vertices (or samples) in x direction.

- **``ny``**
> Number of grid vertices (or samples) in y direction.

- **``nz``**
> Number of grid vertices (or samples) in z direction.

- **``full_size``**
> Full number of grid vertices (or samples), equals to the multiplication of ``nx``, ``ny``, and ``nz``.

#### param_tereg_grid
> Regular thermal electron field grid parameters.

- **``filename``**
> Binary file name of numerical regular thermal electron field input.

- **``build_permission``**
> Permission for building the grid for regular thermal electron field.

- **``read_permission``**
> Permission for reading in external regular thermal electron field.

- **``write_permission``**
> Permission for writing out internal regular thermal electron field.

- **``x_max``**
> Upper limit of x direction grid physical range.

- **``x_min``**
> Lower limit of x direction grid physical range.

- **``y_max``**
> Upper limit of y direction grid physical range.

- **``y_min``**
> Lower limit of y direction grid physical range.

- **``z_max``**
> Upper limit of z direction grid physical range.

- **``z_min``**
> Lower limit of z direction grid physical range.

- **``nx``**
> Number of grid vertices (or samples) in x direction.

- **``ny``**
> Number of grid vertices (or samples) in y direction.

- **``nz``**
> Number of grid vertices (or samples) in z direction.

- **``full_size``**
> Full number of grid vertices (or samples), equals to the multiplication of ``nx``, ``ny``, and ``nz``.

#### param_ternd_grid
> Random thermal electron field grid parameters.

- **``filename``**
> Binary file name of numerical random thermal electron field input.

- **``build_permission``**
> Permission for building the grid for random thermal electron field.

- **``read_permission``**
> Permission for reading in external random thermal electron field.

- **``write_permission``**
> Permission for writing out internal random thermal electron field.

- **``x_max``**
> Upper limit of x direction grid physical range.

- **``x_min``**
> Lower limit of x direction grid physical range.

- **``y_max``**
> Upper limit of y direction grid physical range.

- **``y_min``**
> Lower limit of y direction grid physical range.

- **``z_max``**
> Upper limit of z direction grid physical range.

- **``z_min``**
> Lower limit of z direction grid physical range.

- **``nx``**
> Number of grid vertices (or samples) in x direction.

- **``ny``**
> Number of grid vertices (or samples) in y direction.

- **``nz``**
> Number of grid vertices (or samples) in z direction.

- **``full_size``**
> Full number of grid vertices (or samples), equals to the multiplication of ``nx``, ``ny``, and ``nz``.

#### param_cre_grid
> Cosmic-ray electron field grid parameters.

- **``filename``**
> Binary file name of numerical cosmic ray electron field input.

- **``build_permission``**
> Permission for building the grid for cosmic ray electron field.

- **``read_permission``**
> Permission for reading in external cosmic ray electron field.

- **``write_permission``**
> Permission for writing out internal cosmic ray electron field.

- **``x_max``**
> Upper limit of x direction grid physical range.

- **``x_min``**
> Lower limit of x direction grid physical range.

- **``y_max``**
> Upper limit of y direction grid physical range.

- **``y_min``**
> Lower limit of y direction grid physical range.

- **``z_max``**
> Upper limit of z direction grid physical range.

- **``z_min``**
> Lower limit of z direction grid physical range.

- **``E_max``**
> Upper limit of E (energy) direction grid physical range.

- **``E_min``**
> Lower limit of E (energy) direction grid physical range.

- **``E_fact``**
> E (energy) direction logarithmic difference, which can be uderstood by
$$E_\mathrm{max} = E_\mathrm{min} \exp\{n_E E_\mathrm{fact}\} ~,$$
where $$n_E$$ is given by ``nE``.

- **``nx``**
> Number of grid vertices (or samples) in x direction.

- **``ny``**
> Number of grid vertices (or samples) in y direction.

- **``nz``**
> Number of grid vertices (or samples) in z direction.

- **``nE``**
> Number of grid vertices (or samples) in E (energy) direction.

- **``cre_size``**
> Full number of grid vertices (or samples), equals to the multiplication of ``nx``, ``ny``, and ``nz``.

### (non-trivial) model dependent parameters:

#### param_breg_lsa
> LSA (logarithmic-spiral-arm) magnetic field model parameters.

- **``b0``**
> Corresponds to $$B_0$$ in LSA model.

- **``psi0``**
> Corresponds to $$\psi_0$$ in LSA model.

- **``psi1``**
> Corresponds to $$\psi_1$$ in LSA model.

- **``chi0``**
> Corresponds to $$\chi_0$$ in LSA model.

For the detailed description of the LSA regular(mean) magnetic field modelling,
please check the following articles:

[Three-Year Wilkinson Microwave Anisotropy Probe (WMAP) Observations: Polarization Analysis](http://iopscience.iop.org/article/10.1086/513699/meta)

with its [erratum](https://lambda.gsfc.nasa.gov/product/map/dr2/pub_papers/threeyear/polarization/errata.cfm)

#### param_breg_jaffe
> Jaffe magnetic field model parameters.

For the detailed description of the Jaffe regular(mean) magnetic field modelling,
please check the following articles:

[Modelling the Galactic magnetic field on the plane in two dimensions](https://academic.oup.com/mnras/article/401/2/1013/1150693)

[Planck intermediate results XLII. Large-scale Galactic magnetic fields](https://www.aanda.org/articles/aa/abs/2016/12/aa28033-15/aa28033-15.html)

#### param_brnd_global_es
> Ensslin-Steininger global random magnetic field model parameters.

- **``rms``**
> The RMS (root mean square) of the random magnetic field amplitude.

- **``k0``**
> $$k_0$$, the magnetic turbulence injection scale.

- **``k1``**
> $$k_1$$, the magnetic turublence inverse cascade scale.

- **``a0``**
> $$a_0$$, magnetic turbulence power spectral index beyond $$k_0$$.

- **``a1``**
> $$a_0$$, magnetic turbulence power spectral index between $$k_1$$ and $$k_0$$.

- **``rho``**
> $$\rho$$, random magnetic field alignment parameter.

- **``r0``**
> $$r_0$$, random magnetic field cylindrical radius scaling factor.

- **``z0``**
> $$r_0$$, random magnetic field cylindrical height scaling factor.

The explicit global random magnetic field distribution is described within the section 3.2-3.3 of:

[hammurabi X: Simulating Galactic Synchrotron Emission with Random Magnetic Fields](https://iopscience.iop.org/article/10.3847/1538-4365/ab72a2).

#### param_brnd_local_mhd
> Parameterized MHD magnetic field model parameters.

- **``pa0``**
> $$P_A$$, the MHD Alfven mode power spectrum normalization.

- **``pf0``**
> $$P_f$$, the MHD fast mode power spectrum normalization.

- **``ps0``**
> $$P_s$$, the MHD slow mode power spectrum normalization.

- **``k0``**
> $$k_0$$, the magnetic turbulence injection scale.

- **``k1``**
> $$k_1$$, the magnetic turublence inverse cascade scale.

- **``aa0``**
> $$a_0$$, MHD Alfven mode power spectral index beyond $$k_0$$.

- **``af0``**
> $$a_0$$, MHD fast mode power spectral index beyond $$k_0$$.

- **``as0``**
> $$a_0$$, MHD slow mode power spectral index beyond $$k_0$$.

- **``a1``**
> $$a_0$$, MHD turbulence power spectral index between $$k_1$$ and $$k_0$$.

- **``ma``**
> $$M_A$$, MHD turbulence Alfven Mach number.

- **``beta``**
> $$\beta$$, MHD turbulence plasma parameter.


The explicit global random magnetic field distribution is described within the section 3.4-4.1 of:

[hammurabi X: Simulating Galactic Synchrotron Emission with Random Magnetic Fields](https://iopscience.iop.org/article/10.3847/1538-4365/ab72a2).

#### param_tereg_ymw16
> YMW16 thermal electron field model parameters.

For the detailed description of the YMW16 regular(mean) thermal electron field modelling,
please check:

[YMW16 website](https://www.atnf.csiro.au/research/pulsar/ymw16/)

[A NEW ELECTRON-DENSITY MODEL FOR ESTIMATION OF PULSAR AND FRB DISTANCES](https://iopscience.iop.org/article/10.3847/1538-4357/835/1/29)

#### param_cre_ana
> Analytic position-dependent-constant spectral index cosmic ray electron field model parameters.

- **``alpha``**
> $$\alpha$$, the cosmic-ray electorn spectral index intrinsic value.

- **``beta``**
> $$\beta$$, the cosmic-ray electron spectral index cylindrical radius correction parameter.

- **``theta``**
> $$\theta$$, the cosmic-ray electron spectral index cylindrical height correction parameter.

- **``r0``**
> $$r_0$$, the cylindrical radial scaling factor.

- **``z0``**
> $$z_0$$, the height scaling factor.

- **``E0``**
> $$E_0$$, the cosmic-ray normalization energy scale.

- **``j0``**
> $$j_0$$, the cosmic-ray electron normalization flux at $$E_0$$.

The explicit ``analytic`` cosmic-ray electron flux distribution reads

$$\Phi(E,r,z) = j_0(\frac{\beta}{\beta_0})\gamma_0^{-idx_\odot}\gamma^{idx}\exp(\frac{r_\odot-r}{r_0})sech^2(\frac{z}{z_0})$$

$$\gamma_0 = E_0/m_e c^2$$

$$idx = -\alpha + \beta r + \theta z$$

$$idx_\odot = -\alpha + \beta r_\odot + \theta z_\odot$$

where E is the cosmic-ray electron energy in GeV, r is the cylindrical radius with respect to the galactic center, z is the cylindrical height with respect to the galactic disk.

### (testing) model dependent parameters:

#### param_breg_unif
> Uniform magnetic field model parameters.

- **``bp``**
> $$B_p$$, the magnetic field component parallel to the galactic disk.

- **``bv``**
> $$B_v$$, the magnetic field component perpendicular to the galactic disk, pointing towards the northern galactic pole.

- **``l0``**
> $$l_0$$, the galactic longitude, defines the direction of $$B_p$$.

The explicit uniform magnetic field distribution is described within the section 2.2 of:

[hammurabi X: Simulating Galactic Synchrotron Emission with Random Magnetic Fields](https://iopscience.iop.org/article/10.3847/1538-4365/ab72a2).

#### param_tereg_unif
> Uniform thermal electron field model parameters.

- **``n0``**
> $$n_0$$, the uniform regular(mean) thermal electron number density.

- **``r0``**
> $$r_0$$, the spheircal radius limit centered on the observer, indicates that the electron density is set to zero outside of the limit.

#### param_cre_unif
> Uniform cosmic-ray electron field model parameters.

- **``alpha``**
> $$\alpha$$, the cosmic-ray electron spectral index.

- **``E0``**
> $$E_0$$, the cosmic-ray normalization energy scale.

- **``j0``**
> $$j_0$$, the cosmic-ray electron normalization flux at $$E_0$$.

- **``r0``**
> $$r_0$$, the spheircal radius limit centered on the observer, indicates that the electron density is set to zero outside of the limit.

The explicit uniform cosmic-ray electron field distribution is described within the section 2.2 of:

[hammurabi X: Simulating Galactic Synchrotron Emission with Random Magnetic Fields](https://iopscience.iop.org/article/10.3847/1538-4365/ab72a2).
