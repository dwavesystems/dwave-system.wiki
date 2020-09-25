Between versions `0.9.x` and `1.x.x`, the samplers in `dwave.system.samplers.*` slightly modified their solver selection behavior.

The changes are introduced in the [specialized samplers PR](https://github.com/dwavesystems/dwave-system/pull/317) and supported by [instance-level `Client` config defaults](https://github.com/dwavesystems/dwave-cloud-client/pull/427) (released as part of [`dwave-cloud-client==0.8.0`](https://github.com/dwavesystems/dwave-cloud-client/releases/tag/0.8.0)).


# DWaveSampler / DWaveCliqueSampler

- [`client`](https://docs.ocean.dwavesys.com/projects/cloud-client/en/latest/reference/generated/dwave.cloud.client.Client.from_config.html#dwave.cloud.client.Client.from_config) set to `"qpu"`, kwarg override possible.

- [`solver`](https://docs.ocean.dwavesys.com/projects/cloud-client/en/latest/reference/resources.html#class) preference set as client instance default (solver hint). Override possible on config file/env/kwarg levels.


## Local install

1. In a clean environment (default, first time install):
```
sampler = DWaveSampler()
```
selects a QPU with the highest number of qubits, i.e. an Advantage QPU.

2. In an environment where user has already set the `solver` to a valid QPU one, in either config file or env var, the default instantiation:
```
sampler = DWaveSampler()
```
will select exactly that QPU the user externally set.

3. In an environment where user has already set the `solver` to a non-QPU one (i.e. hybrid or software), in either config file or env var, the default instantiation:
```
sampler = DWaveSampler()
```
**will fail** with:
```
SolverNotFoundError: Solver with the requested features not available
```
That's because `DWaveSampler` tries to use a QPU client for an externally/user-set non-QPU solver. `dwave.cloud.qpu.Client` filters out non-QPU solvers.

There are two main workarounds in this scenario:

i) Modify user preference for solver by modifying config file/env, or overriding with `DWAVE_API_SOLVER` environment variable. It's enough to invoke the program like: `DWAVE_API_SOLVER= python program.py`. That sets the process `DWAVE_API_SOLVER` environment variable to an empty string.

ii) Explicitly set `solver` when calling `DWaveSampler`:
```
sampler = DWaveSampler(solver=dict(qpu=True))
# or
sampler = DWaveSampler(solver='...')
```

4. When solver is specified explicitly in the constructor (like in most of our current examples):
```
sampler = DWaveSampler(solver=dict(qpu=True))
```
the solver hint to use an Advantage system is overridden, and the behavior is identical to the previous one. For the code above, a QPU solver with the least average load is selected (might be Chimera or Pegasus).


## LeapIDE

### New users

Users registered after 2020-09-23 will **not have** `DWAVE_API_SOLVER` environment variable set in their profile. With Ocean 3 pre-installed since 2020-09-25, the behavior falls under (1) or (4) above.

### Existing users

Existing users have their `DWAVE_API_SOLVER` (re-)set to `'{"qpu": true}'`, as described in (2) above.


# Hybrid Samplers

Minor changes.

TODO: give more details.