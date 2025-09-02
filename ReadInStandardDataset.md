# Read in Standard Datasets

## Data files

The data files are in the resources of the main directory of `ChemConnectCoreOntologyBase`:
> `ChemConnectCoreOntologyBase/src/main/java/resources`
Within resources, the files are under the directory `standard`
> `ChemConnectCoreOntologyBase/src/main/java/resources/standard`

With the data type directories are the json files that define a transaction. The actual data files are found in the data directory, 'data', under the type directory.

The set of directories are:
* bensonrules
* cycles
* disassociation
* hbi
* metaatoms
* symmetry/external
* symmetry/cycles
* symmetry/internal
* symmetry/optical
* symmetry/secondary
* symmetry/vibrational

## Example SmallTableA1CarbonBensonRules

This is a small test of reading in and interpreting Benson rules

### Read in from rescource file

    {
	"prov:activity": "dataset:InitialReadInLocalStorageSystem",
	"dataset:transreqobj": {},
	"dataset:activityinfo": {
		"dataset:descrfilestaging": {
			"dataset:purposefilestaging": {
				"dataset:purposekeyfilestaging": "dataset:PurposeFileStaging",
				"dataset:dataconceptstaging": "dataset:ConceptFileStaging"
			},
			"dataset:keywordfilestaging": [],
			"dataset:titlestaging": "Test: Read in standard Carbon-Hydrogen atom benson rules from table A.1 from Benson Thermochemical Kinetics",
			"dataset:abstractstaging": "A small test to read the standard Carbon-Hydrogen atom benson rules. This is Table A.1 from Benson Thermochemical Kinetics.",
			"dcterms:created": "today"
		},
		"dataset:uploadsrc": "dataset:ResourceFileSystem",
		"dataset:filesourceformat": "dataset:TherGasBensonRules",
		"dataset:filemediatype": "dataset:FileTypeText",
		"dcterms:title": "Test: Carbon-Hydrogen Benson Rules set",
		"dataset:filesourcesubtype": "",
		"dataset:fileidentifier": "/resources/standard/bensonrules/data/tableA1CarbonBensonSmallTest.txt",
		"dataset:collectionobjecttype": "dataset:ThermodynamicBensonRuleDefinitionDatabase",
		"dataset:catalogobjectmaintainer": "Administrator",
		"dataset:uniquegenericname": "SmallTableA1CarbonBensonRules",
		"dataset:datasetobjecttype": "dataset:ThermodynamicBensonRuleDefinitionDataSet",
		"dcterms:identifier": "initialrepositorylocal",
		"dcterms:BibliographicResource": [
			{
				"datacite:PrimaryResourceIdentifier": "ISBN-13: 9780471067818",
				"dataset:referencestring": "Benson, Sidney W. (1976). Thermochemical Kinetics: Methods for the Estimation of Thermochemical Data and Rate Parameters, 2nd Ed.",
				"dataset:referencetitle": "Thermochemical Kinetics: Methods for the Estimation of Thermochemical Data and Rate Parameters",
				"dc:creator": [
					{
						"dataset:authorfamilyname": "Benson",
						"dataset:authorgivenname": "Sidney W.",
						"dataset:authortitle": "dataset:Professor"
					}
				]
			}
		]
	}
    }

### Parse

    {
	"prov:activity": "dataset:PartiionSetWithinRepositoryFile",
	"dataset:activityinfo": {
		"dataset:catalogobjectmaintainer": "Administrator",
		"dataset:uniquegenericname": "SmallTableA1CarbonBensonRules",
		"dataset:datasetobjecttype": "dataset:ThermodynamicBensonRuleDefinitionDataSet",
		"dataset:collectionobjecttype": "dataset:ThermodynamicBensonRuleDefinitionDatabase",
		"dataset:filepartitionmethod": "dataset:PartitionTherGasThermodynamics",
		"dataset:filesourceformat": "dataset:TherGasBensonRules",
		"dcterms:title": "Test: Parse Carbon-Hydrogen Benson Rules set"
	}
    }

### Interpret

    {
	"prov:activity": "dataset:TransactionInterpretTextBlock",
	"dataset:activityinfo": {
		"dataset:catalogobjectmaintainer": "Administrator",
		"dataset:uniquegenericname": "SmallTableA1CarbonBensonRules",
		"dataset:datasetobjecttype": "dataset:ThermodynamicBensonRuleDefinitionDataSet",
		"dataset:filesourceformat": "dataset:TherGasBensonRules",
		"dataset:blockinterpretationmethod": "dataset:ParseLinesJThermodynamicsBensonRules",
		"dcterms:title": "Test: Carbon-Hydrogen Benson Rules set from Table A1 from Benson Thermochemical Kinetics",
		"dataset:dataobjstatus": "CatalogObjectStatusCurrent",
		"dataset:speciespectype": "NANCY",
		"dataset:bensontemperaturelist": [
			300,
			400,
			500,
			600,
			800,
			1000,
			1500
		],
		"dataset:paramspecenthalpy": {
			"qudt:Unit": {
				"qudt:SystemOfQuantities": "quantitykind:MolarEnergy",
				"qudt:QuantityKind": "unit:KiloCAL-PER-MOL"
			},
			"dataset:dynamicType": "dataset:FixedParameter",
			"skos:prefLabel": "Enthaply",
			"dataset:uncertainty": "dataset:ImpliedDigitsUncertainty"
		},
		"dataset:thermotemperature": {
			"qudt:Unit": {
				"qudt:SystemOfQuantities": "quantitykind:Temperature",
				"qudt:QuantityKind": "unit:K"
			},
			"dataset:dynamicType": "dataset:FixedParameter",
			"skos:prefLabel": "Temperature",
			"dataset:uncertainty": "dataset:ImpliedDigitsUncertainty"
		},
		"dataset:paramspecentropy": {
			"qudt:Unit": {
				"qudt:SystemOfQuantities": "quantitykind:MolarEntropy",
				"qudt:QuantityKind": "unit:CAL-PER-MOL-K"
			},
			"dataset:dynamicType": "dataset:FixedParameter",
			"skos:prefLabel": "Entropy",
			"dataset:uncertainty": "dataset:ImpliedDigitsUncertainty"
		},
		"dataset:paramspecheatcapacity": {
			"qudt:Unit": {
				"qudt:SystemOfQuantities": "quantitykind:MolarHeatCapacity",
				"qudt:QuantityKind": "unit:J-PER-MOL-K"
			},
			"dataset:dynamicType": "FixedParameter",
			"skos:prefLabel": "Heat Capacity",
			"dataset:uncertainty": "dataset:ImpliedDigitsUncertainty"
		}
	}
    }




