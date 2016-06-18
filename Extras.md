### Case for U2F Zero

I made a case that you can 3D print for a U2F Zero.  See [hardware/case](https://github.com/conorpp/u2f-zero/blob/master/hardware/case/u2f-zero-case%20.stl).

### Using the TRNG

You can access the U2F Zero's internal random number generator to get some high quality entropy.

```bash
# output
cd tools/u2f_zero_client
./client.py rng

# or seed 
./client.py seed < /dev/urandom
```

### Resetting the key

U2F Zero has 15 slots to register services.  You can delete all registered keys by running the following

```bash
cd tools/u2f_zero_client
./client.py wipe
```

After pressing the button 5 times, all the keys will be wiped.  You cannot undo this.