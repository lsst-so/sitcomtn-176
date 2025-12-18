# M2Hexapod - Strut oscillation analysis

```{abstract}
There are several events and failure modes on M2Hex. Even after replacing one of the struts. This technote compiles the analysis focused on these issues.
```

## Introduction

The M2 Hexapod has been experiencing seemingly random faults which require the system to be reset. In the worst cases, these obstruct regular observations during the night.

With the substitution of one problematic motor strut, the problems have mostly subsided, but there are occasional failures with unidentified causes. Some of the most salient cases during November and December 2025 are summarized in this technote. Despite this fact not being a stopper anymore, this report summarizes the state of M2Hex failures for future reference and as a starting point in case further occurrences of these problems need tackling.

## Related tickets

* [SITCOM-2045](https://rubinobs.atlassian.net/browse/SITCOM-2045): Support investigation on M2Hex recurrent faults

## Test details and results

We have examined the period after the engineering shutdown in September-October 2025, where an intervention replaced one of the M2Hex struts (from 24 October 2025 to 15 December 2025). We have selected those events logged with error code **1** in `MTHexapod.logevent_errorCode` corresponding to `CONTROLLER_FAULT`. With this selection, we identify 20 faults in said period. 

![Daily event counts](controller_fault_occurrences.png)

Of particular interest are those faults which accumulate on 13/11 and 20/11, as they correspond to repeated occurrences within 1 hour during observations (as identified by the time of occurrence and comments in night logs).

We analyzed the currents going through the strut motors (`MTHexapod.electrical.motorCurrent`) in the minutes prior to the failure, finding an erratic behavior, correlated between them. An example is shown in the following plot.

![Failure mode](failure_current_example.png)

Other periods show occasional deviations of the currents (as we assume correspond to usual M2Hex operation) but we have not identified other periods of simultaneous correlated current in all six motors.

## Conclusions

The current status of M2Hex triggers an error every few days, in the last two months it has interrupted observations twice. Prior each fault case, the currents going through the motors experienced large variations, a few seconds before the fault, always in correlation. 