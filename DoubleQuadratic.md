# Basic double quadratic example from the [user guide](https://zenodo.org/record/58714)

It is simple to set up a basic model analysis with **CppTransport**. Once the platform has been installed, we need only set up a model description file and produce a small C++ program to use it. All of these details are explained in detail in the user guide. Here we briefly show the C++ skeleton as an example of basic usage.

The `main()` function is very short. It needs pass control to the **CppTransport** platform, and register any functions that are used to create tasks. For the example of double-quadratic inflation we need:
```C++
int main(int argc, char* argv[])
  {
    // set up a task_manager instance to control this process
    transport::task_manager<> mgr(argc, argv);

    // set up an instance of the double quadratic model
    std::shared_ptr< transport::dquad_mpi<> > model = mgr.create_model< transport::dquad_mpi<> >();

    // register task writer
    mgr.add_generator([=](transport::repository<>& repo) -> void { write_tasks(repo, model.get()); });

    // hand off control to the task manager
    mgr.process();

    return(EXIT_SUCCESS);
  }
```
The class `transport::dquad_mpi<>` is created automatically by the **CppTransport** translator from the model description file. After creating the `transport::task_manager<>` and model instances, this function simply calls `mgr.add_generator()` to register a function that creates a task, and then passes control to **CppTransport** by calling `mgr.process()`.

All details of the task to be computed appear in `write_tasks()`. At a minimum this should specify appropriate initial conditions, and set up a grid of wavenumber configurations and times at which to sample the correlation functions. The user guide example is
```C++
void write_tasks(transport::repository<>& repo, transport::dquad_mpi<>* model)
  {
    const double Mp   = 1.0;
    const double Mphi = 9E-5 * Mp;
    const double Mchi = 1E-5 * Mp;

    transport::parameters<> params(Mp, {Mphi, Mchi}, model);

    const double phi_init = 10.0 * Mp;
    const double chi_init = 12.9 * Mp;

    const double N_init = 0.0;
    const double N_pre  = 12.0;
    const double N_end  = 60.0;

    transport::initial_conditions<> ics("dquad", params, {phi_init, chi_init}, N_init, N_pre);

    transport::basic_range<> ts(N_init, N_end, 300, transport::spacing::linear);

    const double kt_lo = std::exp(3.0);
    const double kt_hi = std::exp(8.0);

    transport::basic_range<> ks(kt_lo, kt_hi, 50, transport::spacing::log_bottom);

    transport::twopf_task<> tk2("dquad.twopf", ics, ts, ks);
    tk2.set_adaptive_ics_efolds(5.0);
    tk2.set_description("Compute time history of the 2-point function from k ~ e^3 to k ~ e^9");

    transport::threepf_cubic_task<> tk3("dquad.threepf", ics, ts, ks);
    tk3.set_adaptive_ics_efolds(5.0);
    tk3.set_description("Compute time history of the 3-point function on a cubic lattice from k ~ e^3 to k ~ e^9");

    repo.commit(tk2);
    repo.commit(tk3);
  }
```
At the most basic level, this is all that is required. But it is possible to go further by specifying more complex post-processing tasks, or by generating plots and tables to visualize the output.