# JP Core Coverage InsuredPersonSubNumber Extension - HL7 FHIR JP Core ImplementationGuide v1.2.0-test

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **JP Core Coverage InsuredPersonSubNumber Extension**

## Extension: JP Core Coverage InsuredPersonSubNumber Extension 

* **項目**: *定義URL*
  * **内容**: http://jpfhir.jp/fhir/core/Extension/StructureDefinition/JP_Coverage_InsuredPersonSubNumber
* **項目**: *Version*
  * **内容**: 1.2.0-test
* **項目**: *Name*
  * **内容**: JP_Coverage_InsuredPersonSubNumber
* **項目**: *Title*
  * **内容**: JP Core Coverage InsuredPersonSubNumber Extension
* **項目**: *Status*
  * **内容**: Active ( 2023-10-31 )
* **項目**: *Copyright*
  * **内容**: Copyright Japan FHIR Implementation Infrastructure Study Group in Japan Association of Medical Informatics (JAMI) 一般社団法人日本医療情報学会FHIR国内実装基盤研究会

健康保険における被保険者証番号の枝番を示す拡張

**Context of Use**

This extension may be used on the following element(s):

* Element ID Coverage

**Usage info**

**Usages:**

* Use this Extension: [JP Core Coverage Profile](StructureDefinition-jp-coverage.md)
* Examples for this Extension: [Coverage/jp-coverage-example-1](Coverage-jp-coverage-example-1.md)
* Search Parameters using this Extension: [JP_Coverage_InsuredPersonSubNumber_SP](SearchParameter-jp-coverage-insuredpersonsubnumber-sp.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/jpfhir.jp.core|current/StructureDefinition/jp-coverage-insuredpersonsubnumber)

### Formal Views of Extension Content

 [Description of Profiles, Differentials, Snapshots, and how the XML and JSON presentations work](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

 

Other representations of profile: [CSV](StructureDefinition-jp-coverage-insuredpersonsubnumber.csv), [Excel](StructureDefinition-jp-coverage-insuredpersonsubnumber.xlsx), [Schematron](StructureDefinition-jp-coverage-insuredpersonsubnumber.sch) 

本実装ガイドへのご質問・ご指摘については、
[GitHub Issue](https://github.com/jami-fhir-jp-wg/jp-core-v1x/issues)および
[GitHub PullRequest](https://github.com/jami-fhir-jp-wg/jp-core-v1x/pulls)にて受け付けている。

## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "jp-coverage-insuredpersonsubnumber",
  "url" : "http://jpfhir.jp/fhir/core/Extension/StructureDefinition/JP_Coverage_InsuredPersonSubNumber",
  "version" : "1.2.0-test",
  "name" : "JP_Coverage_InsuredPersonSubNumber",
  "title" : "JP Core Coverage InsuredPersonSubNumber Extension",
  "status" : "active",
  "date" : "2023-10-31",
  "publisher" : "FHIR Japanese implementation research working group in Japan Association of Medical Informatics (JAMI)",
  "contact" : [
    {
      "name" : "FHIR Japanese implementation research working group in Japan Association of Medical Informatics (JAMI)",
      "telecom" : [
        {
          "system" : "url",
          "value" : "http://jpfhir.jp"
        },
        {
          "system" : "email",
          "value" : "office@hlfhir.jp"
        }
      ]
    }
  ],
  "description" : "健康保険における被保険者証番号の枝番を示す拡張",
  "jurisdiction" : [
    {
      "coding" : [
        {
          "system" : "urn:iso:std:iso:3166",
          "code" : "JP",
          "display" : "Japan"
        }
      ]
    }
  ],
  "copyright" : "Copyright Japan FHIR Implementation Infrastructure Study Group in Japan Association of Medical Informatics (JAMI) 一般社団法人日本医療情報学会FHIR国内実装基盤研究会",
  "fhirVersion" : "4.0.1",
  "mapping" : [
    {
      "identity" : "rim",
      "uri" : "http://hl7.org/v3",
      "name" : "RIM Mapping"
    }
  ],
  "kind" : "complex-type",
  "abstract" : false,
  "context" : [
    {
      "type" : "element",
      "expression" : "Coverage"
    }
  ],
  "type" : "Extension",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Extension",
  "derivation" : "constraint",
  "differential" : {
    "element" : [
      {
        "id" : "Extension",
        "path" : "Extension",
        "short" : "健康保険における被保険者証番号の枝番",
        "definition" : "健康保険における被保険者証番号の枝番を示す拡張",
        "comment" : "健康保険における被保険者証番号を示す拡張。2桁の半角数字文字列。一桁の場合には先頭に0をつけて2桁にする。"
      },
      {
        "id" : "Extension.extension",
        "path" : "Extension.extension",
        "max" : "0"
      },
      {
        "id" : "Extension.url",
        "path" : "Extension.url",
        "fixedUri" : "http://jpfhir.jp/fhir/core/Extension/StructureDefinition/JP_Coverage_InsuredPersonSubNumber"
      },
      {
        "id" : "Extension.value[x]",
        "path" : "Extension.value[x]",
        "comment" : "00～99の間の半角数字2桁、1桁の場合ゼロパディングを実施する。",
        "type" : [
          {
            "code" : "string"
          }
        ]
      }
    ]
  }
}

```
