```
Multiple groups are used in a FHIR Measure when a single measure needs to compute and report on
several different rates or aspects of care. A common use case is when the measurement criteria, or
the population being measured, changes based on a specific characteristic, such as age or condition.
For example, consider a comprehensive quality measure for diabetes care. This measure might be
defined by two different rates:

The proportion of patients with diabetes who received an HbA1c test.

The proportion of patients with diabetes whose LDL-C levels were under control.
A single Measure resource can define both of these rates by using multiple group elements.
Example: Diabetes care measure
Here is how the groups and populations would be structured for a diabetes care measure.
Measure Name: Diabetes Management Performance
group 1: HbA1c Testing Rate
linkId: HbA1c-Testing-Rate
Scoring: proportion (calculating a percentage)
Population: This group contains the populations for calculating the HbA1c testing rate.
Initial Population: All patients in the reporting period diagnosed with diabetes.
Denominator: Patients from the initial population who were seen by the provider during the
reporting period.
Numerator: Patients from the denominator who received at least one HbA1c test during the
reporting period.
group 2: LDL-C Control Rate
linkId: LDL-C-Control-Rate
Scoring: proportion (calculating a percentage)
Population: This group contains the populations for calculating the LDL-C control rate.
Initial Population: All patients in the reporting period diagnosed with diabetes.
Denominator: Patients from the initial population who had an LDL-C level documented within the
reporting period.
Numerator: Patients from the denominator whose most recent LDL-C level was below a
specified threshold.
How this works in practice
When the measure is evaluated, the FHIR server performs the following actions for each group:
1. Evaluates each population expression (likely written in CQL) to find the relevant patient cohort
counts for that group.
2. Calculates the score for that group based on its scoring method and the population counts.
3. Packages the results into a single MeasureReport resource, which will have a separate entry for
each of the groups defined in the Measure .
This structure allows the same Measure resource to report on different, yet related, aspects of care
without having to create a separate measure for each rate. It provides a clear, machine-readable way
to define the multiple calculation methodologies required by many clinical quality measures.

----

Besides computing multiple rates, other use cases for multiple groups in a FHIR Measure include comparing different populations or measures, accommodating measures with different population bases, and building composite measures. 
Comparing similar measures across different populations
This use case is common for public health or population health reporting. An organization might want to track a measure for multiple, distinct cohorts simultaneously. 
Example: Pediatric vs. Adult immunizations
A public health agency could define a single Measure for immunization rates that includes two groups to report on pediatric and adult populations separately.
Group 1: Pediatric Immunization Rate
Scoring: proportion
Subject: Patient
Populations: Defines the criteria for children, such as age < 18.
Group 2: Adult Immunization Rate
Scoring: proportion
Subject: Patient
Populations: Defines the criteria for adults, such as age >= 18. 
Accommodating different population bases
Some measures need to count different "things" for different aspects of the calculation, such as patients for one part and hospital encounters for another. A group's basis element specifies what is being measured. 
Example: Surgical care improvement
A quality measure for surgical care improvement might define different aspects of patient care, with each group having a different population basis.
Group 1: Surgical Site Infection Rate
Scoring: proportion
Subject: Patient
Basis: Encounter (the population is based on surgical encounters).
Group 2: Timely Antibiotic Prophylaxis
Scoring: proportion
Subject: Patient
Basis: Procedure (the population is based on procedure events). 
Creating composite measures
A composite measure combines the results of other measures. While it is possible to reference existing measures for this, using multiple groups within a single measure can also achieve a similar outcome by tying together related calculations. This is useful for combining multiple quality metrics into a single reportable item. 
Example: Diabetes care composite measure
Instead of the simple multi-rate example, a composite measure might define one group for the overall measure score and other groups for its components.
Group 1: Overall Diabetes Composite Score
Scoring: continuous-variable
Subject: Patient
Populations: The logic for this group could perform a weighted average of the outcomes from the other groups.
Group 2: HbA1c Testing Rate Component
Scoring: proportion
Populations: The standard populations for calculating the HbA1c testing rate.
Group 3: LDL-C Control Rate Component
Scoring: proportion
Populations: The standard populations for calculating the LDL-C control rate. 
This structure defines a single, unified Measure that produces a single MeasureReport with the composite score and the component scores, providing both an overall view and the underlying details. 
What about stratifiers?
It is important to distinguish between using multiple groups and using stratifiers.
Multiple Groups: Used for fundamentally different measure calculations or different population cohorts, each with its own set of numerators and denominators.
Stratifiers: Used to break down the results of a single measure group by a characteristic such as age, gender, or race. The calculation method is the same, but the score is reported for each sub-segment. 



```
