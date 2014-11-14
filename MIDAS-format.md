# MIDAS format
See http://www.cellnopt.org/doc/cnodocs/midas.html

# XMIDAS format ideas


- comments with a #
- change header. accepts old format if possible but split TRs into Name:, Stimuli:, Inhibitors:, Time: Species:
- if not provided, values are set to NA in species and 0 in Stimuli and Inhibitors.

# time 0 . How is it handled 
- if no time zero ? --> copy time1 into time0 and set all values to 0
- if time zero
    - match exactly the time1
    - contains only times with no stimuli --> requires to fill the time 0 matrix.