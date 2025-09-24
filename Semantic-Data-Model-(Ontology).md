Depending on the use case and related KIT, Catena-X provides different semantic models that help to structure and make use of data via semantic information. These models help to provide a basic meaning to the data and their relationship, thereby enabling interoperability between data sets. Catena-X data models rely on principles as understandability, standardization, accuracy, differentiation, audibility, comprehensiveness, and provision of insights to drive improvement actions.

# PCF
## Introduction PCF Data Model
In an era defined by growing environmental consciousness and sustainability imperatives, the concept of measuring and reducing carbon footprints has become paramount across industries. A pivotal key in this pursuit is an aligned and standardized PCF data model. This data model not only facilitates the systematic calculation and comparison of carbon footprints but also offers a structured approach to managing environmental impact data.

As the global community grapples with the impacts of climate change, consumers, businesses, and governments are seeking actionable ways to mitigate their carbon emissions. The need for a consistent and universally accepted method of quantifying these emissions from diverse products has given rise to the significance of a standardized PCF data model. This model acts as a lingua franca, enabling stakeholders to communicate and analyze carbon footprint information transparently and comprehensively.

For this KIT only the PCF data model is used. The PCF data model follows the [CX-0136](https://catenax-ev.github.io/docs/next/standards/CX-0136-UseCasePCF) Use Case PCF standard and is implemented in compliance with the [CX-0003](https://catenax-ev.github.io/docs/next/standards/CX-0003-SAMMSemanticAspectMetaModel) SAMM Aspect Meta Model standard.

## Data Model Overview
The Catena-X PCF data model has been developed in accordance with the "Technical Specifications for PCF Data Exchange" from the WBCSD (World Business Council for Sustainable Development)/ PACT initiative. The basis for the specification of the Catena-X PCF data model is the [PCF Rulebook v3.0.0](https://catenax-ev.github.io/assets/files/CX-NFR-PCF-Rulebook_v.3.0-04874a80a6d27511df06e07ae3049278.pdf).

The following illustration describes the logical structure of the Catena-X PCF data model:

![PCF_Semantic_DataModel](https://github.com/user-attachments/assets/588b8d3f-a1fb-4c1f-be9d-a0b69d48d841)

The table below shows the details of each data field in the Catena-X PCF data model:

## Example for a PCF Payload (JSON)

{
  "specVersion" : "urn:io.catenax.pcf:datamodel:version:7.0.0",
  "companyIds" : [ "urn:bpn:id:BPNL000000000DWF", "urn:vat:id:DE123456789"],
  "extWBCSD_productCodeCpc" : "011-99000",
  "created" : "2022-05-22T21:47:32Z",
  "companyName" : "My Corp",
  "extWBCSD_pfStatus" : "Active",
  "version" : 0,
  "productName" : "My Product Name",
  "pcf" : {
    "biogenicCarbonEmissionsOtherThanCO2" : 1.0,
    "distributionStagePcfExcludingBiogenic" : 1.5,
    "biogenicCarbonWithdrawal" : 0.0,
    "distributionStageBiogenicCarbonEmissionsOtherThanCO2" : 1.0,
    "extWBCSD_allocationRulesDescription" : "In accordance with Catena-X PCF Rulebook",
    "exemptedEmissionsDescription" : "No exemption",
    "distributionStageFossilGhgEmissions" : 0.5,
    "exemptedEmissionsPercent" : 0.0,
    "geographyCountrySubdivision" : "US-NY",
    "extTFS_luGhgEmissions" : 0.3,
    "distributionStageBiogenicCarbonWithdrawal" : 0.0,
    "pcfIncludingBiogenic" : 1.0,
    "aircraftGhgEmissions" : 0.0,
    "productMassPerDeclaredUnit" : 0.456,
    "productOrSectorSpecificRules" : [ {
      "extWBCSD_operator" : "PEF",
      "productOrSectorSpecificRules" : [ {
        "ruleName" : "urn:tfs-initiative.com:PCR:The Product Carbon Footprint Guideline for the Chemical Industry:version:v2.0"
      } ],
      "extWBCSD_otherOperatorName" : "NSF"
    } ],
    "extTFS_allocationWasteIncineration" : "cut-off",
    "pcfExcludingBiogenic" : 2.0,
    "referencePeriodEnd" : "2022-12-31T23:59:59Z",
    "extWBCSD_characterizationFactors" : "AR5",
    "secondaryEmissionFactorSources" : [ {
      "secondaryEmissionFactorSource" : "ecoinvent 3.8"
    } ],
    "unitaryProductAmount" : 1000.0,
    "declaredUnit" : "liter",
    "referencePeriodStart" : "2022-01-01T00:00:01Z",
    "geographyRegionOrSubregion" : "Africa",
    "fossilGhgEmissions" : 0.5,
    "distributionStageAircraftGhgEmissions" : 0.0,
    "boundaryProcessesDescription" : "Electricity consumption included as an input in the production phase",
    "geographyCountry" : "DE",
    "extWBCSD_packagingGhgEmissions" : 0,
    "dlucGhgEmissions" : 0.4,
    "carbonContentTotal" : 2.5,
    "extTFS_distributionStageLuGhgEmissions" : 1.1,
    "primaryDataShare" : 56.12,
    "dataQualityRating" : {
      "completenessDQR" : 2.0,
      "technologicalDQR" : 2.0,
      "geographicalDQR" : 2.0,
      "temporalDQR" : 2.0,
      "reliabilityDQR" : 2.0,
      "coveragePercent" : 100
    },
    "extWBCSD_packagingEmissionsIncluded" : true,
    "extWBCSD_fossilCarbonContent" : 0.1,
    "crossSectoralStandardsUsed" : [ {
      "crossSectoralStandard" : "ISO Standard 14067"
    } ],
    "extTFS_distributionStageDlucGhgEmissions" : 1.0,
    "distributionStagePcfIncludingBiogenic" : 0.0,
    "carbonContentBiogenic" : 0.0
  },
  "partialFullPcf" : "Cradle-to-gate",
  "productIds" : [ "urn:gtin:4712345060507", "urn:id:9587654", "urn:uuid4:id:9885a472-2cbf-4f89-9650-e83a44e7bdf1" ],
  "validityPeriodStart" : "2022-01-01T00:00:01Z",
  "comment" : "Additional explanatory information not reflected by other attributes",
  "id" : "3893bb5d-da16-4dc1-9185-11d97476c254",
  "validityPeriodEnd" : "2022-12-31T23:59:59Z",
  "pcfLegalStatement" : "This PCF (Product Carbon Footprint) is for information purposes only. It is based upon the standards mentioned above.",
  "productDescription" : "Ethanol, 95% solution",
  "precedingPfIds" : [ {
    "id" : "3893bb5d-da16-4dc1-9185-11d97476c254"
  } ]
}

***
[Use Case Overview](https://github.com/mitsf09/sscf/wiki/PCF-Use-Case-(Catena%E2%80%90X))
