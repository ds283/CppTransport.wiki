# Generating a 3D surface plot of the bispectrum shape

## Producing a rectangular grid
Sometimes it is desirable to produce plots of the bispectrum shape S = (k1 k2 k3)^2 B(k1, k2, k3). In general the shape is a function of the three parameters k1, k2, k3 or kt, alpha, beta. But if it is nearly scale-invariant then the dependence on k_t drops out, leaving only a dependence on the shape of the momentum-configuration triangle as a function of alpha and beta. (Of course, the same can be done even if the bispectrum is scale-dependent, but then S can vary as a function of kt.)

A typical task is to produce such a shape plot. This is easy to do in **CppTransport**, although it normally requires an explicit `TrianglePolicy` because the default policy restricts to triangles for which k1 > k2 > k3. This restriction is efficient (any other ordering of the momenta can be obtained just by permutation) but isn't always desirable for plotting because the permutations don't produce a rectangular grid. To handle this it's easiest to specify a policy that allows any ordering of the ks. However, it's worth being aware that this strategy will make **CppTransport** perform 6 times as much work. For very complex models it may be more efficient to sample the region k1 > k2 > k3 and interpolate to fill in the other regions.

If we are specifying an explicit `TrianglePolicy` then we also need an explicit `StoragePolicy`, but ordinarily this will not differ from the default one that accepts any physical triangle. A suitable storage policy is therefore
```C++
struct StoragePolicy
  {
  public:
    transport::storage_outcome operator()(const transport::threepf_kconfig& data)
      {
        return transport::storage_outcome::accept;
      }
  };
```
The `TrianglePolicy` should check that the combination of alpha and beta forms a physical triangle, but nothing else. This means that 0 < beta < 1 and 1-beta < alpha < beta-1. To avoid infinitely squeezed triangles we can impose a cutoff on the squeezing.
```C++
struct TrianglePolicy
  {
  public:
    bool operator()(double alpha, double beta)
      {
        // require only triangle condition, but *not* ordering condition

        // beta should lie between 0 and 1
        if(beta < 0.0) return false;
        if(beta > 1.0) return false;

        // alpha should lie between 1-beta and beta-1
        if(beta - 1.0 - alpha > 1E-6) return false;
        if(alpha - (1.0 - beta) > 1E-6) return false;

        // demand that squeezing should not be too small
        if(std::abs(1.0 - beta) < 1E-6) return false;
        if(std::abs(1.0 + alpha + beta) < 1E-6) return false;
        if(std::abs(1.0 - alpha + beta) < 1E-6) return false;

        return true;
      }
  };
```

To use these policies we need only specify them when setting up a task; for example:
```C++
transport::threepf_alphabeta_task<> tk3("axion_shape.threepf", ics, times,
                                        ks, alphas, betas, false,
                                        StoragePolicy(), TrianglePolicy());
```

## Making a surface plot
**CppTransport** includes a built-in visualization suite, but this produces only two-dimensional plots. For three-dimensional plots you must export the data and produce the plot yourself. This is a reflection of the fact that it is much more difficult to automatically produce good-looking three-dimensional plots.

Extracting the required bispectrum values can be done using an SQL query, but there is a further complication because the database will only contain values for (alpha, beta) combinations that yield physical triangles. 3D plotting libraries or applications often require a genuinely rectangular grid from which unwanted entries can be masked off.

This could be achieved by extracting the physical combinations and using a script to insert them into a rectangular grid. But in fact we can do the whole operation in SQL, first by setting up a table containing all (alpha, beta) combinations as a tensor product of the individual alpha and beta tables, and then by `LEFT JOIN`ing to the value table. We will get null entries for any combinations that are not physical, but the SQL `COALESCE` function can be used to exchange these nulls for a numerical value such as `-99999999` that can easily be masked away.

A suitable query is
```SQL
SELECT
  grid.alpha_id                          AS alpha_id,
  grid.beta_id                           AS beta_id,
  grid.alpha                             AS alpha,
  grid.beta                              AS beta,
  grid.tserial                           AS tserial,
  grid.time                              AS time,
  COALESCE(shape_list.shape, -99999999)  AS shape,
  COALESCE(shape_list.redbsp, -99999999) AS redbsp
FROM
  (SELECT
     time_list.tserial AS tserial,
     time_list.time    AS time,
     alpha_list.ROWID  AS alpha_id,
     beta_list.ROWID   AS beta_id,
     alpha_list.alpha  AS alpha,
     beta_list.beta    AS beta
   FROM
     (SELECT DISTINCT (alpha)
      FROM threepf_samples
      ORDER BY alpha) alpha_list,
     (SELECT DISTINCT (beta)
      FROM threepf_samples
      ORDER BY beta) beta_list,
     (SELECT DISTINCT
        (serial) AS tserial,
        time     AS time
      FROM time_samples
      ORDER BY tserial) time_list) grid
  LEFT JOIN
  (SELECT
     threepf_samples.alpha AS alpha,
     threepf_samples.beta  AS beta,
     zeta_threepf.tserial  AS tserial,
     zeta_threepf.threepf  AS shape,
     zeta_threepf.redbsp   AS redbsp
   FROM zeta_threepf
     INNER JOIN threepf_samples ON zeta_threepf.kserial = threepf_samples.serial) shape_list
    ON ABS(shape_list.alpha - grid.alpha) < 1E-4
       AND ABS(shape_list.beta - grid.beta) < 1E-4
       AND shape_list.tserial = grid.tserial
ORDER BY tserial, alpha, beta;
```
Notice that no post processing is required to convert the bispectrum to the shape function (k1 k2 k3)^2 B(k1, k2, k3)—which is what we usually plot—because **CppTransport** stores the shape function in the database. (This is done in order that the stored value is dimensionless, and therefore independent of our conventions for normalizing the scale factor.)

The result can be saved as a CSV file and used as input to any 3D plotting tool, such as [Matplotlib](http://matplotlib.org), [MayaVI](http://mayavi.sourceforge.net) or [VisIt](https://wci.llnl.gov/simulation/computer-codes/visit/).

The surface and contour plots in Dias et al. (2016) were produced using [DataTank](http://www.visualdatatools.com). This is a commercial macOS-only product, although it is free for PDRAs and students.