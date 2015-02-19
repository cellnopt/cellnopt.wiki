# Normalisation
If you have data that starts high and drops at a later time point, there are 2 reasons:
* bad luck: noise data so measurement is not really lower. 
* biological reason: at steady state before stimulation, whatever readout (say x_i) you're measuring is constitutively active and whatever stimulation you're adding is switching it off.

In the latter case, this needs to be reflected in your
model i.e. when you simulate at T=0 (without stimuli), readout x_i
needs to be 1. The only way this will be the case is if you have
inhibitory interactions with x_i as an output. Then x_i should go to 0
after stimulation. 

#Propagating scaling to errors

When normalising data, errors should be changed as well.

If x = N(m,s)

a,b 2 values

E(x-a) = m-a
E(x/a) = m/a

variance(x/a) = s^2/a^2
variance(x-a) = s^2