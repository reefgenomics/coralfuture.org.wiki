This page provides a list of terms related to the Coral Future application and their definitions.

### BioSample

A unique coral colony that exists in nature. It is the basic biological unit of our application. You can obtain `Fragments` from a `BioSample`.

### Condition

Descriptor to set apart `Observations` from the same species and site: e.g., probiotic treatment vs. control; nursery vs. wild; diseased vs. healthy. It can be used to designate experimental treatments besides heat stress.

### ED50

The effective dose 50 (`ED50`) is the temperature at which 50% of the initial photosynthetic efficiency (Fv/Fm) is measured. It is an empirically derived proxy for coral thermal tolerance. Note that technically any continuous variable can be used for `ED50` calculation (e.g., coral whitening, black/white pixel intensity, etc.).

### Fragment

A part of a coral colony that you can detach and use for `PAM` measurements. Each `Fragment` belongs to a specific `BioSample`.

### Observation

A record of the `PAM` (Pulse-Amplitude Modulation) measurement of a `Fragment` photosynthetic activity that is stored in the Coral Future database along with other information about the `Fragment` (e.g, `Condition`, `Timepoint` etc.).

### PAM

An `Fv/Fm` value of a given `Fragment` (format: ≥0 and ≤1, e.g. 0.387).