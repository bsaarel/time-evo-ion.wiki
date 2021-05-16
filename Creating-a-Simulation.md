Simulations are performed in the 'time_evo_tc.py,' by generating a rabiObj() object that contains all relevant simulation info, including
* the initial density matrix (self.rho0)
* the time-evolved density matrix (at _every_ simulated time point t, so this contains a lot of memory) (self.rhoTE)
* the size of the h.o. fock space used to simulate the flops, the coupling coefficent to the reservoir (self.N)
* the system Hamiltonian (self.H)
* the coupling operators (self.a)
* the coupling coefficient (self.cp)
* the bare Rabi frequency (self.rabi0)
* the number of nbar measurements to make (self.nbpts)
* the state displacement (alpha)
* a dictionary of where the key is the wait time before the Rabi flop and the entry is the numerically evaluated Rabi flop for self.rhoTE for that wait time (rabi_flop_dict)
* the runfree minimization parameter which minimizes the Rabi flop fit by varying the bare Rabi frequency; the default is to vary the Rabi frequency for the 0 waittime flop, in order to set the bare Rabi frequency, and then keep that bare Rabi frequency fixed fixed after that (self.runfree = False for defualt)
and then using this simulation to time evolve the density matrix and also simulate a Rabi flop measurement

**For an example of implementing this code, please see the sim_script_alpha** which simulates a heating rate and a measurement of a heating rate using a carrier Rabi flop for coherent thermal states with different displacements. The simulated objects were saved in N400SimObj