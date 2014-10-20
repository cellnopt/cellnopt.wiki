>>> DRAFT notes for personal usage.


***



Boolean
===========

conventions about time:

    t0 -> T0  always there but not really the data itself just the control. data is zero in general at t0
    t1  -> T1
    t2  ->T2

constructor
-------------

    b = Bool(pkn, midas)
    b = Bool()
    b = Bool(cnograph)


    b.midas = XMIDAS()
    b.cnograph = cnograph


optimisation
------------
If midas contains only 2 time points (T1 case), no ambiguity

    b.optimise()

If 3 time points no ambiguity but optimisation at T1 and T2 are performed except if T2=None is provided

    b.optimise()
    b.optimise(T2=None)

Iif more than 3, it is ambiguous. Which times should be optimised ?
if 4, T2 can only be 3 or 4

    b.optimise(T1=2)  --> T2 is obviously equal to 3. 
    b.optimise(T1=3)  --> T2 cannot be set
    b.optimise()  T1 = 1, T2 = 2
    b.optimise(T1=1, T2=3) otherwise you can also specify the values of time index


simulation
--------------

- requires a bit string or list of bitstrings

    b.simulate(conditions, bistrings)

bitstrings can be 1 list, or list of lists, in which case assume that T1=1, T2=2
otherwise a dict with {'T1':bitstring, 'T2':bitstring}. Values of T1 and T2 should corrspond
to some valid time to be found in the MIDAS so that it is easy to match sim and data


results
-------------

all rsults should be stored in a dictionary called results
so that classes that will handle the results known where to look at.

What should be found in a results

- pknmodel
- preocessed model
- cnolist
- cnogaph  (redundant but will be useful)
- models as a dataframe where columns are reactions and indices are model ids
- reactions (optional)
- class and parameters used for the analysis



All results should be gathered within a ModelAnalysis /ResultAnalysis class