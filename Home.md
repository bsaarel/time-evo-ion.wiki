Welcome to the time-evo-ion wiki!
The main purpose of this code is to:
1. Simulate heating of an atom trapped in a static harmonic potential
2. Simulate a measurement of the heating rate using Rabi flops

Simulations are performed in the 'time_evo_tc.py,' which generates a rabiObj() object that contains all relevant simulation info, including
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

The heating simulation code is taken directly from the Qutip's pdf documentation, '3.6.5 Example: Harmonic Oscillator in Thermal Bath' with Qutip's mesolve() function, which uses the Lindblad Master Equation, a thermal reservoir @ room temperature, and a coupling coefficient such that the heating rate is ~0.6 quanta/ms (kinda arbitrary but we see this in experiment, although when the trap is clean we see as low as ~200-300 quanta/ms @1MHZ,72um above the surface, which means the coupling coefficient should be reduced accordingly). 

The Rabi flops are generated using the 'self.gen_flops()' function. 

