## Clinical documentations
Below are the mapped out FHIR resources required for exchanging emergency clinical data from EMT to a POC/HMIS through HIE.
1. Vitals - Obsevation
2. Allergies - AllergyIntollerance
3. Clinical notes - Composition/Observation
4. Conditions - Condition
5. Interventions - DignosticReport, Procedure, Observation


# Assessments

### 1. Glasgow Coma scale
The Glasgow Coma Scale is a composite clinical assessment that records three components (eye, verbal, motor responses) and optionally a total score.

<img width="1032" height="1546" alt="image" src="https://github.com/user-attachments/assets/2ee2b722-035f-40bd-847f-83355f58d777" />


### FHIR provides two ways of representing this data as below:

  ### 1. Use one parent Observation (the GCS total) and three child components (Eye, Verbal, Motor scores)
  FHIR itself includes a LOINC panel definition for this:
  
    LOINC 9269-2 – Glasgow coma score total
    
    Components:
    
      9267-6 – Eye opening
      
      9270-0 – Verbal response
      
      9268-4 – Motor response

### Sample gcs resource

```
{
  "resourceType": "Observation",
  "id": "gcs",
  "status": "final",
  "category": [
    {
      "coding": [
        { "system": "http://terminology.hl7.org/CodeSystem/observation-category", "code": "survey", "display": "Survey" }
      ]
    }
  ],
  "code": {
    "coding": [
      { "system": "http://loinc.org", "code": "9269-2", "display": "Glasgow coma score total" }
    ],
    "text": "Glasgow Coma Scale total"
  },
  "subject": { "reference": "Patient/123" },
  "effectiveDateTime": "2025-10-27T08:30:00+03:00",
  "performer": [{ "reference": "Practitioner/456" }],
  "valueQuantity": { "value": 13, "unit": "score", "system": "http://unitsofmeasure.org", "code": "{score}" },
  "component": [
    {
      "code": {
        "coding": [
          { "system": "http://loinc.org", "code": "9267-6", "display": "Eye opening" }
        ]
      },
      "valueCodeableConcept": {
        "coding": [
          { "system": "http://snomed.info/sct", "code": "248234009", "display": "Spontaneous" },
          { "system": "http://snomed.info/sct", "code": "248234009", "display": "To voice" }
        ]
      }
    },
    {
      "code": {
        "coding": [
          { "system": "http://loinc.org", "code": "9270-0", "display": "Verbal response" }
        ]
      },
      "valueCodeableConcept": {
        "coding": [
          { "system": "http://snomed.info/sct", "code": "249011002", "display": "Confused" }
        ]
      }
    },
    {
      "code": {
        "coding": [
          { "system": "http://loinc.org", "code": "9268-4", "display": "Motor response" }
        ]
      },
      "valueCodeableConcept": {
        "coding": [
          { "system": "http://snomed.info/sct", "code": "249104005", "display": "Localizes pain" }
        ]
      }
    }
  ]
}

```


### 2. Use observations linkage feature

  Create three child Observations (one per component)
  
  Link them to a parent “Glasgow coma scale total” Observation via hasMember


Decsion points
1. For gcs, which approach should we take?

Next steps
1. Share detailed defined profiles with bindings to the TS valuesets


# 

