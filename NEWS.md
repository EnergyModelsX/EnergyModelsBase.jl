# Release notes

## Unversioned

### Enhancement

* Added the function `resource_family(p::Resource)` for grouping resource types in the segmentation (`res_types`, `res_types_vec`).
* Added the function `check_resources(case, 𝒫ˢᵘᵇ, modeltype, check_timeprofiles)` for every resource family of the case products.
* Use `has_repr_periods` from `TimeStruct` for declaring representative period variables.
* Added methods to `check_profile` for `SimpleTimes`, `OperationalScenarios`, and `RepresentativePeriods` as time structure of a `Case`.
* `Storage` nodes can be used with `SimpleTimes`, `OperationalScenarios`, and `RepresentativePeriods` as time structure of a `Case`.
* Added a section on operational time structures without strategic periods to the page on utilizing `TimeStruct`.
* `link_res(l)` and `link_sub(ℒ, n)` compute each result only once while `create_model` builds a model, reducing the time for building a model.

### Minor updates

* Split `src/checks.jl` into several files in the folder `src/checks/`.
* The examples are run in a separate process using only the environment of the `examples` folder, so that a missing dependency of an example fails the tests and the active environment of the test session is not changed.

## Version 0.10.8 (2026-09-30)

* Updated the variable page description to improve clarity regarding inclusion of scaling.
* Included `OperationalScenarios` in the page on utilizing `TimeStruct`.
* Corrected stale docstrings.
* Corrected typos in both docstrings and documentation.

### Bug fixes

* Fixed the dispatch in the fallback of the function `check_partition_profile`

## Version 0.10.7 (2026-08-11)

### Bug fixes

* Fixed a problem introduced in version 0.10.5.
* The problem was associated with wrong breaks from the check of the type of the time profile.

## Version 0.10.6 (2026-08-04)

### Bug fixes

* Fixed the variable name-collision guard in `variables_elements` and `variables_element_ext_data` to match the updated JuMP error message:
  * JuMP changed the wording from "is already attached to this model." to "is already registered in this model.".
  * Both variants are now accepted for cross-version compatibility.

## Version 0.10.5 (2026-06-28)

* Increased robustness for checking whether a `TimeProfile` is of the correct type for indexing.
* Added support in checks for `PartitionProfile`:
  * This support is only included for indexing.
  * Support for check of length infeasible due to the problems related potentially differing partitions.

## Version 0.10.4 (2026-06-15)

### Bug fixes

* Fixed a bug regarding the branch probability when using a `TwoLevelTree` structure:
  * This bug resulted in strategic variables being scaled when calculated from operational variables through the function `scale_op_sp`.
  * As a consequence, for example, emission limits were wrongly applied.

## Version 0.10.3 (2026-06-10)

### Bug fixes

* Fixed addition bugs with `StrategicProfile` and `TwoLevelTree` in the checks for the investment data.

## Version 0.10.2 (2026-06-09)

### Bug fixes

* Fixed a bug for using `StrategicProfile` in the field `opex_fixed` of a node and `TwoLevelTree` as time structure.
* Fixed a bug for using `StrategicProfile` in the field `emission_limit` of a modeltype and `TwoLevelTree` as time structure.
* Fixed bug in function `check_strategic_profile` when utilizing  `StrategicStochasticProfile`.

## Version 0.10.1 (2026-04-14)

### Minor updates

* Add support for JuMP.AbstractModel to allow custom model types, *e.g.*, for decomposition.

### Bug fixes

* Fixed a bug in the function `check_scenario_profile` resulting in an error, if utilized.

## Version 0.10.0 (2026-04-09)

### Breaking changes

* Adjusted to the changes introduced in [`EnergyModelsInvestments` 0.9](https://github.com/EnergyModelsX/EnergyModelsInvestments.jl/releases/tag/v0.9.0):
  * Breaking change required as early retirement is now allowed.
  * Changed the function call arguments for [`add_investment_constraints`](https://github.com/EnergyModelsX/EnergyModelsInvestments.jl/blob/0c84eb4fabdf6f3c188812a3555b40f2681e916b/src/model.jl#L1).
* Removed legacy constructors for the old descriptions of `RefStorage` as outlined in the *[documentation](https://energymodelsx.github.io/EnergyModelsBase.jl/stable/how-to/update-models/#how_to-update-06-nodes)*.
* Removed legacy constructors for `SingleInvData` (based on the change of the field `initial` in `EnergyModelsInvestments`), `InvData`, `InvDataStorage`, and all `Investment` modes and `LifetimeMode`s.

### Minor updates

* Introduced support in checks for `TwoLevelTree` and `StrategicStochasticProfile`.

## Version 0.9.5 (2026-03-25)

### Minor updates

* Minor updates in the documentation.

### Support for resource specific variables and constraints

* New functions (`variables_flow_resource()`, `constraints_resource()`,  `constraints_couple_resource()`) that dispatch on resource types.
* New function to identify the unique resource types of a vector of resources.
* New function that segments the vector of resources into sub-vectors based on each resource type.
* This allows for creation of new resource-specific variables and constraints in extension packages.

## Version 0.9.4 (2025-11-26)

### Bugfixes

* Fix a bug in which field names for the capacities of a `Storage` node resulted in error message for the investment data checks.

### Minor updates

* Added checks
  * that the `inputs` and `outputs` resources of a `Link` are present in the connected nodes.
  * that a `Direct` link has actually `inputs` and `outputs`,

## Version 0.9.3 (2025-10-23)

### Bugfixes

* Fix a bug in which field names for the capacities of a `Storage` node resulted in unconstrained capacities.

### Minor updates

* Added additional comments (and processing routines) to the examples for improving the understanding.

## Version 0.9.2 (2025-07-03)

### Bugfixes

* Fixed a bug when a `Link` did not have the same `input` and `output` `Resource`.
* Fixed a bug when using `Storage{CyclicStrategic}` with `TwoLevel{OperationalScenarios}`:
  * The storage balance was wrongly calculated.
  * Updated constraints on the storage level when using `OperationalScenarios` without `RepresentativePeriods`.
  * Added tests to avoid these problems in the future.

### Changes to checks

* Add check that `stor_res` is included in both `input` and `output`.
* Minor rewriting of function flow in tests of checks.

## Version 0.9.1 (2025-06-24)

### Rework of data

* Renamed extension data related functions and types:
  * `Data` is now called `ExtensionData`.
  * `create_data` is now called `create_ext_data`.
* The old version is still accessible, but will be removed in release 0.10.
* Allow for variable creation for `ExtensionData` types and implemented the approach for `InvestmentData` for both `Node`s and `Link`s.

### Minor updates

* Minor grammatical and structural changes to the documentation.
* Return empty `Resource` vectors in the function `inputs` (for `RefSource`) and `outputs` (for `RefSink`) instead of empty vectors.

## Version 0.9.0 (2025-01-29)

### Major rework of input data structure

* Set links and nodes as subtype of a new `AbstractElement` type.
* Moved from a dictionary to a type called `Case`.
* The type allows extensions without having to create a new `create_model` function, and hence, run in potential problems with several extensions packages.

### Minor updates

* Allow for checks for links.
* Changed functions to allow for nodes without OPEX that are not `Availability` nodes and nodes without capacity that are not `Availability` nodes.
* Restructured the arguments in `create_link` to be consistent with `create_node`.
* Allow for `OperationalProfile` in emission prices.
* Updated the time profile checks to include also check operational scenarios.

## Version 0.8.3 (2024-11-29)

### Reference checks possible to be called

* Created function `check_node_default()`.
* The function can be called from other `check_node` to include all default checks

## Version 0.8.2 (2024-11-27)

### Restructuring of function calls

* Restructured function flow for variable and constraint.
* Allows extension with new types that we have not yet considered for the cost function and the emissions.

### Incorporation of bidirectional flow

* Allow (in theory) for nodes and links with bidirectional flow through avoiding hard-coding a lower bound on flow variables.
* No existing links and nodes allow for bidirectional flow.
* Bidirectional flow requires new links and nodes with new methods for the function `is_unidirectional`.

### Rework of links

* Extended the functionality of links significantly.
* Allow for
  * differing input and output resources of links as well as specifying these directly,
  * emissions of links,
  * OPEX of links (with both fixed and variable OPEX created at the same time),
  * capacity of links,
  * inclusion of specific link variables, and
  * investments in links if the links have a capacity.
* The majority of changes are incorporated through filter functions and require the user to define new methods for the included functions (*i.e.*, `has_opex`, `has_emissions`, and `has_capacity`)
* Inclusion of variables follows principle of additional node variables.

### Minor updates

* Updated some docstrings.
* Updated some minor changes in the documentation.

## Version 0.8.1 (2024-10-16)

### Bugfixes

* Fixed a bug in which it was possible to have wrong profiles if it must be indexed over an operational scenario or representative period.

### Adjustment to EnergyModelsInvestments changes

* Adjusted the investment data checks.
* Provided legacy constructors for the previous usage of `SingleInvData`.
* Introduced the investment examples to the example sections.
* Added investment options tests.

### Rework of documentation

* The documentation received a significant rework.
  The rework consists of:
  * Providing webpages for the individual nodal descriptions in which the fields are described more in detail as well as a description of the constraints of the individual nodes.
  * Restructured both the public and internal libraries

### Minor updates

* Included an option to deactivate the checks entirely while printing a warning.
* Introduced the variable ``\texttt{stor\_level\_Δ\_sp}`` using `SparseVariables` to simplify the extension in other `Storage` nodes.
* Replaced the function `EMB.multiple` with the function `scale_op_sp` to avoid issues with respect to a function of the same name in `TimeStruct`.
  * This type is now exported, simplifying its application in other packages.
  * `EMB.multiple` is still included through a deprecation notice. It is however advisable to switch to the new function.

## Version 0.8.0 (2024-08-20)

### Introduced `EnergyModelsInvestments` as extension

* `EnergyModelsInvestments` was switched to be an independent package in [PR #28](https://github.com/EnergyModelsX/EnergyModelsInvestments.jl/pull/28).
* This approach required `EnergyModelsBase` to include all functions and type declarations internally.
* An extension was introduced to handle these problems.

### Minor updates

* Updated minor issues in the documentation (docstrings, indices, and quick start).
* Use dev version of EMB for examples when running as part of tests, solving [Issue #17](https://github.com/EnergyModelsX/EnergyModelsBase.jl/issues/17).
* Naming of the total emission constraint to allow for updates in the coefficients in other packages.

## Version 0.7.0 (2024-05-24)

### Introduction of `AbstractStorageParameters` type for increasing potential for `Storage` variations

* Introduced a `:discharge` capacity for `Storage` nodes in addition to the existing capacities.
* `AbstractStorageParameters` type allows for `Storage` capacities (`:charge`, `:level`, and `:discharge`) to include a capacity, variable OPEX, and or fixed OPEX.
* This increases the flexibility for `Storage` node utilization.

### Introduction of `StorageBehavior` type for reusability of level balances

* Introduction of `CyclicRepresentative` behavior with support for `OperationalScenarios`.
  In this `StorageBehavior`, the accumulation within a representative period is set to 0.
* Change in `Storage{AccumulatingEmissions}` to avoid requiring a capacity when only emissions are present.

### Checks

* Do not print a warning, when using `OperationalProfile` with a time structure containing `RepresentativePeriods`.

## Version 0.6.8 (2024-04-18)

* Added potential for negative emissions.
  This change requires the user to always constrain the variable `emissions_node` if it is defined by the user.
  By default, this is achieved in the developed packages through `EmissionsData` or the addition of additional bounds on
  the variable `:emissions_node` through the JuMP function [`set_lower_bound`](https://jump.dev/JuMP.jl/stable/api/JuMP/#set_lower_bound).
* Provided a contribution section in the documentation.
* Minor changes in the naming convention in the documentation.
* Removed `\texttt{}` from docstrings.

## Version 0.6.7 (2024-03-21)

* Allow for deactivation of timeprofile checks while printing a warning in this case.
* Fixed a bug for a too short `StrategicProfile` in the checks.
* Added checks for the case dictionary.
* Extended checks for the modeltype.
* Added functions that can be used to check whether a `TimeProfile` can be indexed over `StrategicPeriod`s, `RepresentativePeriod`s, or `OperationalScenario`s.

## Version 0.6.6 (2024-03-04)

### Examples

* Fixed a bug when running the examples from a non-cloned version of `EnergyModelsBase`.
* This is achieved through a separate Project.toml in the examples folder.

### Checks

* Fixed the bug preventing the time profile checks to run.
* Included checks of the input data and for all nodes.
* Included tests for checks.

### Minor updates

* Added functions `inputs`, `outputs`, and `data_nodes` for `Availability` and `outputs` for `Source` nodes.
* Allow availability to not require all resources in the `input` and `output` field.
* Moved all files declaring structures to a separate folder for improved readability.
* Reworked the structure of the test folder.

## Version 0.6.5 (2024-01-31)

* Updated the restrictions on the fields of individual types to be consistent.

## Version 0.6.4 (2024-01-18)

* Minor modification to the `EmissionsData` allowing now also time dependent process emissions.
* This is achieved through switching to a parametric type.

## Version 0.6.3 (2024-01-17)

* Changed name of `constraints_level`  to `constraints_level_sp` when the time input is given as a `StrategicPeriod` to improve understandability.
* Add `modeltype::EnergyModel` as an argument to the methods `constraints_level_sp` (see above) and `constraints_level_aux`.

## Version 0.6.2 (2024-01-17)

* When variables are created with the method `variables_nodes`, it will lead to an `ErrorException` when the method tries to create a variable that has already been created. This is ok, and this error should be ignored. This change specifies exactly what error should be ignored, to avoid that other types of errors are also ignored.

## Version 0.6.1 (2024-01-11)

* Fix: add missing parenthesis in the objective function.

## Version 0.6.0 (2023-12-14)

* Switched fields `Input` and `Output` of `Availability` nodes from `Dict{Resource, Real}` to `Array{<:Resource}`. The former is still available as a constructor, while a new constructor is introduced which requires the input only once.
* All fields in composite types are now lower case.
* Renamed `Network` to `NetworkNode`. `NetworkNode` can be considered to be replaced in a later iterations as it is not really needed.
* Added functions for extracting the fields of `Node`s, `Resource`s, and `EnergyModel`s to allow for extensions.
* Added export of functions that are frequently used in other packages.
* Moved the emissions to a `Data` type on which we can dispatch, depending on the chosen approach for capture and process emissions.
* Redesigned storage as parametric type to dispatch on the level balance. This includes as well the introduction of a new variable.
* Included potential for different durations of operational periods.
* Included representative periods. These do only affect a `Storage` node as these are the only time dependent nodes.
* Added emission prices to `OperationalModel`.

## Version 0.5.2 (2023-11-06)

* Introduced method `create_model` that can take a `JuMP.Model` as input to simplify potential use of other type of models
* Fixed the documentation to avoid errors

## Version 0.5.1 (2023-06-16)

* Updated the documentation based on the new format

## Version 0.5.0 (2023-06-01)

### Switch to TimeStruct.jl

* Switched the time structure representation to [TimeStruct.jl](https://sintefore.github.io/TimeStruct.jl/)
* TimeStruct.jl is implemented with only the basis features that were available in TimesStructures.jl. This implies that neither operational nor strategic uncertainty is included in the model

## Version 0.4.0 (2023-05-30)

### Additional input data changes

* Changed the structure in which the extra field `Data` is included in the nodes
* It is changed from `Dict{String, Data}` to `Array{Data}`

## Version 0.3.3 (2023-04-26)

* Changed where storage variables are declared to avoid potential method ambiguity through new storage variables when using `EnergyModelsInvestments`

## Version 0.3.2 (2023-02-07)

* Generalized the function names for identifying and sorting the individual introduced types.

## Version 0.3.1 (2023-02-03)

* Take the examples out to the directory `examples`

## Version 0.3.0 (2023-02-02)

### Fields of reference types and new types

* Removal of all process emissions and CO₂ capture from reference types to avoid having to include them as well
in all subtypes defined later to keep the fallback option. This requires in the future to***remove*** CO₂ as output when using CO₂ capture as it was previously the case. The original types are retained so that they can still be used
* Introduction of a type `RefStorageEmissions` to account for a storage unit that can be used for storing `ResourceEmit`

### Introduction of functions for constraints generation

* Substitution of variable and fixed OPEX calculations as well as capacity and flow constraints through functions which utilize dispatching on `node` types

### Redefinition of introduction of global data

* Removal of the type `AbstractGlobalData` and all subtypes and substitution through `EnergyModel` and the corresponding subtypes
* Addition of the field `CO2_instance` in the type `OperationalModel`
* Addition of `ModelType` to the function `create_node` to be able to use different ids for the CO₂ resource

### Additional changes

* Redefining `CO2Int` in fields of type `Resource` to `CO2_int` to be consistent with the other types
* Minor changes in constraint description that do not break previous code
* Changed the input to the function `variables_node` to simplify the generation of variables for a specific `node` type

## Version 0.2.7 (2022-12-12)

### Internal release

* Renamed packages to use common prefix
* Updated README

## Version 0.2.4 (2022-09-07)

### Feature update and changes in export

* Inclusion of time dependent profiles for surplus and deficit of sinks
* Inclusion of parameter checks for surplus and deficit of sinks
* Export of all reference nodes for easier identification of the nodes
* Changes in the test structure with improved testing of variables
* Changes in doc strings for individual functions/types

## Version 0.2.3 (2021-09-07)

### Changes in naming

* Major changes in both variable and parameter naming, check the commit message for an overview

## Version 0.2.2 (2021-08-20)

### Feature updates

* Change of Availability to abstract type and introduction of GenAvailability
  as composite type to be able to use multiple dispatch on the availability nodes
* Inclusion of the entry fixed OPEX to the node composite types
* Inclusion of the entry data to the node composite types to provide input
  required for certain additional packages like investments
* New function for checks of node data so that we have an a priori check of all
  model data

### Changes in naming

* Introduce the optimization variables stor_level and stor_max for storages, and
  use these instead of cap_usage and cap_max for the constraints on Storage.
* Use the new variable cap_storage in Storage nodes for the installed storage capacity.

## Version 0.2.1 (2021-04-22)

### Feature updates

* Reduction in variables through introduction of input/output (#2)
dictionaries for all nodes that only include necessary components
* Improvement related to emissions to avoid wrong accounting when other emission carriers than CO₂ are present (#2)
* Link resources generated automatically from input (#2)

### Changes in naming

* Removal of prefix "create" before "constraints" and "variables"
* "create_module" switched to "create_node"

## Version 0.2.0 (2021-04-19)

* Inclusion of abstract type and structures for both resources and (#1)
differentiation in nodes
* Development of new functions for the given data structures to obtain (#1)
subsets of the system
* Development of the core structure in model.jl for allowing variations (#1)
in the different nodes
* Implementation of fallback solutions for source, network, storage,
and sink (#1)
* Inclusion of availability node for easier distribution of energy in a
single geographical node and transfer from one geographical node to the
next (#1)
* Providing a test case that can be used for playing around with the simple
system (#1)

## Version 0.1.0 (2021-03-19)

* Initial (skeleton) version
