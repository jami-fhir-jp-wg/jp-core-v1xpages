# JP Core ServiceRequest Order Medication Requesting Profile - HL7 FHIR JP Core ImplementationGuide v1.3.0-dev

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **JP Core ServiceRequest Order Medication Requesting Profile**

## Resource Profile: JP Core ServiceRequest Order Medication Requesting Profile 

* **項目**: *定義URL*
  * **内容**: http://jpfhir.jp/fhir/core/StructureDefinition/JP_ServiceRequest_Order_Medication_Requesting
* **項目**: *Version*
  * **内容**: 1.3.0-dev
* **項目**: *Name*
  * **内容**: JP_ServiceRequest_Order_Medication_Requesting
* **項目**: *Title*
  * **内容**: JP Core ServiceRequest Order Medication Requesting Profile
* **項目**: *Status*
  * **内容**: Active ( 2026-12-13 )
* **項目**: *Copyright*
  * **内容**: Copyright Japan FHIR Implementation Infrastructure Study Group in Japan Association of Medical Informatics (JAMI) 一般社団法人日本医療情報学会FHIR国内実装基盤研究会

 
このプロファイルはJP_ServiceRequest_OrderCommonプロファイルから派生したもので、処方オーダおよび注射オーダのヘッダー情報（オーダ単位の依頼情報）を表現するための制約を記述したものである。個々の薬剤の処方・注射指示はJP_MedicationRequestまたはJP_MedicationRequest_Injectionで表現する。 

本プロファイルは、[ServiceRequestリソース](StructureDefinition-jp-servicerequest-common.md)のうち、処方オーダおよび注射オーダの**ヘッダー情報**（オーダ単位の依頼情報）を表現するための定義である。ここでは、ServiceRequestリソースに対して本プロファイルに準拠する場合に必須となる要素や、用語、検索パラメータを定義する。

## 背景および想定シナリオ

本プロファイルは、以下のようなユースケースを想定する。

* オーダリングシステムで医師等が発行した処方オーダ・注射オーダを、薬剤部門システムなどへ送信する際に、オーダ単位の情報（オーダID、オーダ種別、処方区分／注射区分など）を表現する
* 処方オーダ・注射オーダの一覧を、オーダ種別や処方区分／注射区分によって検索・表示する

## スコープ

本プロファイルは[JP_ServiceRequest_OrderCommon](StructureDefinition-jp-servicerequest-ordercommon.md)プロファイルから派生した処方・注射分野のプロファイルであり、処方オーダおよび注射オーダのヘッダー情報を表現する。依頼科、入外区分、オーダID、優先度、依頼日時、依頼者などのオーダ共通の属性は、親プロファイルの定義をそのまま使用する。

オーダリングシステムで医師等が発行する処方オーダ・注射オーダは、一般に次の2階層で構成される。

* オーダ単位のヘッダー情報（オーダID、オーダ種別、処方区分／注射区分、依頼者、依頼日時、対象患者など）
* 個々の薬剤の処方・注射指示（薬剤、用法、用量、投与期間など）

本プロファイルは前者を表現する。後者は[JP_MedicationRequest](StructureDefinition-jp-medicationrequest.md)（内服・外用）または[JP_MedicationRequest_Injection](StructureDefinition-jp-medicationrequest-injection.md)（注射）で表現する。

[JP_ServiceRequest_OrderCommon](StructureDefinition-jp-servicerequest-ordercommon.md)では、分野固有のオーダ属性と記述の単位（オーダ単位か項目単位か）は派生プロファイルで定めるとしている。本プロファイルは処方オーダと注射オーダを対象とし、記述の単位をオーダ単位とする。`category`のオーダ種別で処方オーダか注射オーダかを区別する。

## 関連するリソースとの関係性

本プロファイルでは、配下の[JP_MedicationRequest](StructureDefinition-jp-medicationrequest.md)および[JP_MedicationRequest_Injection](StructureDefinition-jp-medicationrequest-injection.md)との関連を要素の制約として定義しない。関連付けの方法は、注意事項の「オーダの階層構造の記述方法について」を参照のこと。

## プロファイル定義

**Usages:**

* Examples for this Profile: [ServiceRequest/jp-servicerequest-order-medication-requesting-example-1](ServiceRequest-jp-servicerequest-order-medication-requesting-example-1.md) and [ServiceRequest/jp-servicerequest-order-medication-requesting-example-2](ServiceRequest-jp-servicerequest-order-medication-requesting-example-2.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/jpfhir.jp.core|current/StructureDefinition/jp-servicerequest-order-medication-requesting)

### プロファイル詳細

 [Description of Profiles, Differentials, Snapshots and how the different presentations work](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

 

Other representations of profile: [CSV](StructureDefinition-jp-servicerequest-order-medication-requesting.csv), [Excel](StructureDefinition-jp-servicerequest-order-medication-requesting.xlsx), [Schematron](StructureDefinition-jp-servicerequest-order-medication-requesting.sch) 

### 必須要素

本プロファイルでは、次の要素を持たなければならない。

* status : ステータスは必須である
* intent : 意図は必須であり、親プロファイルで"order"に固定される
* subject : 患者の参照情報は必須であり、subject.referenceないしsubject.identifierが必ず存在しなければならない
* category[first] : オーダ種別は必須であり、[JP_ServiceRequest_OrderCategory_VS](ValueSet-jp-servicerequest-ordercategory-vs.md)から、処方オーダは"prescription"、注射オーダは"injection"を指定する

### Extensions定義

本プロファイルでは、追加の拡張は定義されていない。親プロファイルで定義されている次の拡張をそのまま使用する。

| | | | |
| :--- | :--- | :--- | :--- |
| 依頼科 | オーダを依頼した診療科を格納する拡張 | [JP_Common_Department](StructureDefinition-jp-common-department.md) | CodeableConcept |
| 入外区分 | オーダの入外区分を格納する拡張 | [JP_ServiceRequest_OrderType](StructureDefinition-jp-servicerequest-ordertype.md) | CodeableConcept |

入外区分（入院／外来）と、処方区分における院内／院外の区別（`category[second]`の OHI、OHO など）は別の観点であり、必要に応じて両方を記述する。

### 用語定義

本プロファイルで追加定義した用語はない。本プロファイルで使用する主なコードシステムは次の通りである。

| | | |
| :--- | :--- | :--- |
| オーダ種別 | [JP_ServiceRequest_OrderCategory_CS](CodeSystem-jp-servicerequest-ordercategory-cs.md) | http://jpfhir.jp/fhir/core/CodeSystem/JP_ServiceRequest_OrderCategory_CS |
| 処方区分 | MERIT-9(処方区分) | http://jpfhir.jp/fhir/core/CodeSystem/JP_MedicationCategoryMERIT9_CS |
| 処方区分 | JAHIS処方データ交換規約Ver.3.0C(JHSP表0007) | http://jpfhir.jp/fhir/core/CodeSystem/JHSP0007 |
| 注射区分 | JAHIS注射データ交換規約Ver.2.1C(JHSI表0001) | http://jpfhir.jp/fhir/core/CodeSystem/JHSI0001 |
| 入外区分 | HL7 V2(HL7表0482) | http://terminology.hl7.org/CodeSystem/v2-0482 |

### 制約一覧

本プロファイルでは、親プロファイルの制約に加えて、以下の制約を満たさなければならない。

| | | | |
| :--- | :--- | :--- | :--- |
| jp-servicerequest-medication-ordercategory | error | オーダ種別（JP_ServiceRequest_OrderCategory_CS）には、prescription（処方）またはinjection（注射）を指定しなければならない。 | `category.coding.where(system = 'http://jpfhir.jp/fhir/core/CodeSystem/JP_ServiceRequest_OrderCategory_CS').all(code = 'prescription' or code = 'injection')` |

### 項目の追加

本プロファイルでは、処方オーダ・注射オーダのヘッダー情報として、親プロファイルで定義されている項目に加えて、以下の項目の記述方法を定義する。

* オーダ種別（category要素のfirstスライスを使用）：処方または注射に限定する。
* 処方区分／注射区分（category要素のsecondスライスを使用）
* 処方箋コメント（note要素を使用）

## 利用方法

#### Search Parameter一覧

本プロファイルでは、リソースに対する固有の検索パラメータは定義されていない。検索パラメータのサポートは、親プロファイル（[JP_ServiceRequest_OrderCommon](StructureDefinition-jp-servicerequest-ordercommon.md)）の「Search Parameter一覧」に従う。本プロファイルでの利用例を以下に示す（コンフォーマンスは親プロファイルの定義による）。

| | | | |
| :--- | :--- | :--- | :--- |
| SHALL | identifier | token | GET [base]/ServiceRequest?identifier=http://jpfhir.jp/fhir/core/IdSystem/resourceInstance-identifier|1234567890 |
| SHOULD | patient,category | reference,token | GET [base]/ServiceRequest?patient=123456&category=http://jpfhir.jp/fhir/core/CodeSystem/JP_ServiceRequest_OrderCategory_CS|prescription |
| MAY | category | token | GET [base]/ServiceRequest?category=http://jpfhir.jp/fhir/core/CodeSystem/JP_MedicationCategoryMERIT9_CS|OHO |

なお、オーダ番号（requisition要素）による検索には、基底仕様の検索パラメータ requisition を使用できる。

```
GET [base]/ServiceRequest?requisition=http://jpfhir.jp/fhir/core/IdSystem/resourceInstance-identifier|1234567890

```

#### Operation一覧

本プロファイルでは、リソースに対する固有の操作は定義されていない。

### サンプル

* [**処方オーダ**](ServiceRequest-jp-servicerequest-order-medication-requesting-example-1.md)
* [**注射オーダ**](ServiceRequest-jp-servicerequest-order-medication-requesting-example-2.md)

## 注意事項

### 記述の単位について

本プロファイルでは、ServiceRequestリソースの記述はオーダ単位とする。基底のServiceRequestは「1つのリソースで1つの処置を要求する」ことを前提としており、本プロファイルでは、1つのServiceRequestで1件の処方オーダまたは注射オーダを表す。オーダ内の個々の薬剤指示は、[JP_MedicationRequest](StructureDefinition-jp-medicationrequest.md)または[JP_MedicationRequest_Injection](StructureDefinition-jp-medicationrequest-injection.md)で表す。

### オーダ種別、処方区分・注射区分の記述方法について

`category`のスライシングと`first`スライスは親プロファイル（[JP_ServiceRequest_OrderCommon](StructureDefinition-jp-servicerequest-ordercommon.md)）で定義されている。本プロファイルでは、`first`スライスの定義（値セットとバインディング強度）をそのまま使用し、処方区分／注射区分を格納する`second`スライスを追加する。

| | | | | |
| :--- | :--- | :--- | :--- | :--- |
| first | 1..1 | オーダ種別（処方／注射） | [JP_ServiceRequest_OrderCategory_VS](ValueSet-jp-servicerequest-ordercategory-vs.md)（required） | 親プロファイル |
| second | 0..* | 処方区分または注射区分 | `JP_MedicationCategory_VS`（jpfhir-terminology、required） | 本プロファイル |

#### オーダ種別（first）

[JP_ServiceRequest_OrderCategory_VS](ValueSet-jp-servicerequest-ordercategory-vs.md)には処方・注射以外のオーダ種別も含まれるが、本プロファイルでは次のいずれかのコードを指定する。いずれも[JP_ServiceRequest_OrderCategory_CS](CodeSystem-jp-servicerequest-ordercategory-cs.md)の「drug」（薬剤）の下位コードである。値セットの範囲は親プロファイルと同じであるが、これ以外のコードはインバリアント（jp-servicerequest-medication-ordercategory）によりエラーとなる。

| | | |
| :--- | :--- | :--- |
| prescription | 処方 | 処方オーダ（内服・外用など） |
| injection | 注射 | 注射オーダ（注射・点滴・注入など） |

#### 処方区分・注射区分（second）

[JP_MedicationRequest](StructureDefinition-jp-medicationrequest.md)および[JP_MedicationRequest_Injection](StructureDefinition-jp-medicationrequest-injection.md)の`category`と同じコード体系を使用する。オーダ種別が「処方」の場合は処方区分を、「注射」の場合は注射区分を指定する。複数の観点（例：入院処方かつ定期処方）を表す場合は繰り返して指定する。

| | | |
| :--- | :--- | :--- |
| 処方 | MERIT-9処方オーダ表7（`http://jpfhir.jp/fhir/core/CodeSystem/JP_MedicationCategoryMERIT9_CS`）、JHSP0007表（`http://jpfhir.jp/fhir/core/CodeSystem/JHSP0007`） | OHP 外来処方、OHO 院外処方、IHP 入院処方、ORD 定期処方、XTR 臨時処方、DCG 退院処方、BDP 持参薬処方 |
| 注射 | JHSI0001表（`http://jpfhir.jp/fhir/core/CodeSystem/JHSI0001`）、MERIT-9処方オーダ表7 | FTP 定時処方、EMP 至急処方、PFP 事後処方、OTP 頓用処方、IHP 入院処方 |

処方区分と注射区分は同じ値セットに含まれるため、スライスは1つ（second）とし、どちらを指定するかはオーダ種別で判断する。本プロファイルでは、オーダ種別と区分コードの組み合わせを制約しない。

#### バインディング強度

`first`スライスは親プロファイルの定義（required）をそのまま使用する。`second`スライスは固定値を持たず、バインドする値セットによってスライスを判別するため、required とした。なお、[JP_MedicationRequest](StructureDefinition-jp-medicationrequest.md)および[JP_MedicationRequest_Injection](StructureDefinition-jp-medicationrequest-injection.md)の`category`は preferred であり、MedicationRequest側で値セット外のコードを使用している場合でも、本プロファイルの`second`スライスには値セット内のコードを指定する必要がある。

オーダ種別が「処方」、処方区分が「外来処方」かつ「院外処方」のインスタンス例を示す。

```
{
  "resourceType": "ServiceRequest",
  ...
  "category": [
    {
      "coding": [ {
        "system": "http://jpfhir.jp/fhir/core/CodeSystem/JP_ServiceRequest_OrderCategory_CS",
        "code": "prescription",
        "display": "処方"
      } ]
    },
    {
      "coding": [ {
        "system": "http://jpfhir.jp/fhir/core/CodeSystem/JP_MedicationCategoryMERIT9_CS",
        "code": "OHP",
        "display": "外来処方"
      } ]
    },
    {
      "coding": [ {
        "system": "http://jpfhir.jp/fhir/core/CodeSystem/JP_MedicationCategoryMERIT9_CS",
        "code": "OHO",
        "display": "院外処方"
      } ]
    }
  ]
}

```

### オーダIDの記述方法について

オーダIDは、親プロファイルの`identifier[orderID]`スライス（`type`にv2-0203の`PLAC`を指定）に記述する。配下のMedicationRequestとオーダ番号で対応付ける場合は、`requisition`にも同じオーダ番号を設定する。

オーダIDが「1234567890」のインスタンス例を示す。

```
{
  "resourceType": "ServiceRequest",
  ...
  "identifier": [
    {
      "type": {
        "coding": [ {
          "system": "http://terminology.hl7.org/CodeSystem/v2-0203",
          "code": "PLAC",
          "display": "Placer Identifier"
        } ]
      },
      "system": "http://jpfhir.jp/fhir/core/IdSystem/resourceInstance-identifier",
      "value": "1234567890"
    }
  ],
  "requisition": {
    "system": "http://jpfhir.jp/fhir/core/IdSystem/resourceInstance-identifier",
    "value": "1234567890"
  }
}

```

### 処方箋コメントの記述方法について

処方オーダ・注射オーダ全体に係るコメント（処方箋コメント）は、`note`要素を使用してAnnotation型で記述する。親プロファイル（[JP_ServiceRequest_OrderCommon](StructureDefinition-jp-servicerequest-ordercommon.md)）で「依頼コメント」として定義されている`note`を、本プロファイルでは処方箋コメントとして使用する。

個々の薬剤に係るコメントは、本プロファイルではなく、[JP_MedicationRequest](StructureDefinition-jp-medicationrequest.md)または[JP_MedicationRequest_Injection](StructureDefinition-jp-medicationrequest-injection.md)の`note`に記述する。

| | |
| :--- | :--- |
| 処方オーダ・注射オーダ全体（処方箋コメント） | 本プロファイルの`note` |
| 個々の薬剤 | JP_MedicationRequest／JP_MedicationRequest_Injectionの`note` |

処方箋コメントが「腎機能低下のため、用量調整済み」のインスタンス例を示す。

```
{
  "resourceType": "ServiceRequest",
  ...
  "note": [
    {
      "text": "腎機能低下のため、用量調整済み"
    }
  ]
}

```

### オーダの階層構造の記述方法について

親プロファイル（[JP_ServiceRequest_OrderCommon](StructureDefinition-jp-servicerequest-ordercommon.md)）では、オーダ単位と項目単位のリソースを`basedOn`で関連付ける使い方はFHIR基底仕様の本来の意図とは異なるとして採用せず、オーダの階層構造の具体的な記述方法を定めていない。ただし、ユースケースレベルのプロファイルでそのような使い方をすることは妨げないとしている。

本プロファイルもこの方針に従い、配下のMedicationRequestとの関連を要素の制約として定義しない。本節で示す関連付けの方法は参考情報であり、本プロファイルへの準拠を判断する要件ではない。関連付けが必要な場合は、次のいずれかの方法で表現することができる。

#### MedicationRequest.basedOnによる参照

個々の[JP_MedicationRequest](StructureDefinition-jp-medicationrequest.md)／[JP_MedicationRequest_Injection](StructureDefinition-jp-medicationrequest-injection.md)（子）から、本プロファイルに準拠したServiceRequest（親）を関連付ける。関連付けの表現として、次の2つの例を示す。**どちらか一方を採用すればよく**、両方を設定する必要はない（両方を設定してもよい）。

* 例1：`basedOn`による参照（リソースの参照で関連付ける）
* 例2：`requisition`と`groupIdentifier`によるオーダ番号の一致（識別子で関連付ける）

いずれの例も、参照や識別子の向きは子（MedicationRequest）から親（ServiceRequest）になるため、親のServiceRequestを取得しただけでは配下のMedicationRequestを辿ることができない。

##### 例1：basedOnによる参照

MedicationRequestの`basedOn`から、本プロファイルに準拠したServiceRequestを参照する。両プロファイルの`basedOn`は`JP_ServiceRequest_Common`への参照を許容しており、本プロファイルはその派生であるため、追加の制約なしに利用できる。

MedicationRequestの`basedOn`から、ServiceRequest「jp-servicerequest-order-medication-requesting-example-1」を参照するインスタンス例を示す。

```
{
  "resourceType": "MedicationRequest",
  ...
  "basedOn": [
    {
      "reference": "ServiceRequest/jp-servicerequest-order-medication-requesting-example-1"
    }
  ]
}

```

親と子をまとめて取得する場合は、`_revinclude`を用いて検索する必要がある（サーバーが`_revinclude`に対応している場合に限る）。

```
GET [base]/ServiceRequest?_id=jp-servicerequest-order-medication-requesting-example-1&_revinclude=MedicationRequest:based-on

```

##### 例2：requisitionとgroupIdentifierによるオーダ番号の一致

ServiceRequestの`requisition`とMedicationRequestの`groupIdentifier`に同じオーダ番号（system：`http://jpfhir.jp/fhir/core/IdSystem/resourceInstance-identifier`）を設定する。リソースの参照を用いないため、参照を解決しなくても同じオーダに属するリソースを特定できる。

MedicationRequestの`groupIdentifier`にオーダ番号「1234567890」を設定したインスタンス例を示す。

```
{
  "resourceType": "MedicationRequest",
  ...
  "groupIdentifier": {
    "system": "http://jpfhir.jp/fhir/core/IdSystem/resourceInstance-identifier",
    "value": "1234567890"
  }
}

```

いずれの例を採用する場合も、MedicationRequestの`identifier[requestIdentifier]`には、オーダ番号を接頭部に持つ薬剤ごとの識別子（例：オーダ番号`1234567890`に対して`1234567890.1.1`）を設定する。

#### orderDetailの拡張による参照

ServiceRequest側から配下のMedicationRequestを参照する必要がある場合は、`orderDetail`に拡張を追加し、MedicationRequestへの参照を格納する方法が考えられる。この方法では、親のServiceRequestを取得するだけで配下のMedicationRequestへの参照が得られる。なお、`_include`で配下のMedicationRequestをまとめて取得する場合は、この拡張の参照を対象とするSearchParameterもあわせて定義する必要がある。

この拡張はJP Coreでは定義していないため、利用する場合は派生プロファイルで定義すること。なお、`orderDetail`を使用する場合は、基底仕様の制約（prr-1）により`code`も設定する必要がある。

以下は、拡張URLを`http://example.org/fhir/StructureDefinition/servicerequest-orderdetail-medicationrequest`（例示用）とし、1つのMedicationRequestにつき1つの`orderDetail`を設定した記述例である。

```
{
  "resourceType": "ServiceRequest",
  "id": "example-orderdetail",
  "meta": {
    "profile": [
      "http://jpfhir.jp/fhir/core/StructureDefinition/JP_ServiceRequest_Order_Medication_Requesting"
    ]
  },
  "identifier": [
    {
      "type": {
        "coding": [ {
          "system": "http://terminology.hl7.org/CodeSystem/v2-0203",
          "code": "PLAC"
        } ]
      },
      "system": "http://jpfhir.jp/fhir/core/IdSystem/resourceInstance-identifier",
      "value": "1234567890"
    }
  ],
  "requisition": {
    "system": "http://jpfhir.jp/fhir/core/IdSystem/resourceInstance-identifier",
    "value": "1234567890"
  },
  "status": "active",
  "intent": "order",
  "category": [
    {
      "coding": [ {
        "system": "http://jpfhir.jp/fhir/core/CodeSystem/JP_ServiceRequest_OrderCategory_CS",
        "code": "prescription",
        "display": "処方"
      } ]
    }
  ],
  "code": {
    "text": "処方オーダ"
  },
  "orderDetail": [
    {
      "extension": [ {
        "url": "http://example.org/fhir/StructureDefinition/servicerequest-orderdetail-medicationrequest",
        "valueReference": {
          "reference": "MedicationRequest/jp-medicationrequest-example-1"
        }
      } ],
      "text": "RP1 ムコダイン錠２５０ｍｇ"
    },
    {
      "extension": [ {
        "url": "http://example.org/fhir/StructureDefinition/servicerequest-orderdetail-medicationrequest",
        "valueReference": {
          "reference": "MedicationRequest/jp-medicationrequest-example-2"
        }
      } ],
      "text": "RP2 パンスポリンＴ錠１００　１００ｍｇ"
    }
  ],
  "subject": {
    "reference": "Patient/jp-patient-example-1"
  },
  "authoredOn": "2026-04-01T10:00:00+09:00"
}

```

### 親プロファイルで定義されている属性について

親プロファイルである「[JP_ServiceRequest_OrderCommon](StructureDefinition-jp-servicerequest-ordercommon.md)」で定義されている属性（依頼科、入外区分、優先度、実施予定日時、依頼日時、依頼者、依頼病名、適用保険など）については、本プロファイルにおいてもそのまま使用する。ただし、`note`は依頼コメントではなく処方箋コメントとして使用する（「処方箋コメントの記述方法について」を参照）。

`code`は本プロファイルでは制約しない。オーダ名称などを表す場合は`code.text`を使用してよい。

本実装ガイドへのご質問・ご指摘については、
[GitHub Issue](https://github.com/jami-fhir-jp-wg/jp-core-v1x/issues)および
[GitHub PullRequest](https://github.com/jami-fhir-jp-wg/jp-core-v1x/pulls)にて受け付けている。

## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "jp-servicerequest-order-medication-requesting",
  "url" : "http://jpfhir.jp/fhir/core/StructureDefinition/JP_ServiceRequest_Order_Medication_Requesting",
  "version" : "1.3.0-dev",
  "name" : "JP_ServiceRequest_Order_Medication_Requesting",
  "title" : "JP Core ServiceRequest Order Medication Requesting Profile",
  "status" : "active",
  "date" : "2026-12-13",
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
  "description" : "このプロファイルはJP_ServiceRequest_OrderCommonプロファイルから派生したもので、処方オーダおよび注射オーダのヘッダー情報（オーダ単位の依頼情報）を表現するための制約を記述したものである。個々の薬剤の処方・注射指示はJP_MedicationRequestまたはJP_MedicationRequest_Injectionで表現する。",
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
      "identity" : "workflow",
      "uri" : "http://hl7.org/fhir/workflow",
      "name" : "Workflow Pattern"
    },
    {
      "identity" : "v2",
      "uri" : "http://hl7.org/v2",
      "name" : "HL7 v2 Mapping"
    },
    {
      "identity" : "rim",
      "uri" : "http://hl7.org/v3",
      "name" : "RIM Mapping"
    },
    {
      "identity" : "w5",
      "uri" : "http://hl7.org/fhir/fivews",
      "name" : "FiveWs Pattern Mapping"
    },
    {
      "identity" : "quick",
      "uri" : "http://siframework.org/cqf",
      "name" : "Quality Improvement and Clinical Knowledge (QUICK)"
    }
  ],
  "kind" : "resource",
  "abstract" : false,
  "type" : "ServiceRequest",
  "baseDefinition" : "http://jpfhir.jp/fhir/core/StructureDefinition/JP_ServiceRequest_OrderCommon",
  "derivation" : "constraint",
  "differential" : {
    "element" : [
      {
        "id" : "ServiceRequest",
        "path" : "ServiceRequest",
        "short" : "処方・注射オーダのヘッダー情報",
        "definition" : "処方オーダおよび注射オーダのヘッダー情報（オーダ単位の依頼情報）を表現するServiceRequestリソース。",
        "constraint" : [
          {
            "key" : "jp-servicerequest-medication-ordercategory",
            "severity" : "error",
            "human" : "オーダ種別（JP_ServiceRequest_OrderCategory_CS）には、prescription（処方）またはinjection（注射）を指定しなければならない。",
            "expression" : "category.coding.where(system = 'http://jpfhir.jp/fhir/core/CodeSystem/JP_ServiceRequest_OrderCategory_CS').all(code = 'prescription' or code = 'injection')",
            "source" : "http://jpfhir.jp/fhir/core/StructureDefinition/JP_ServiceRequest_Order_Medication_Requesting"
          }
        ]
      },
      {
        "id" : "ServiceRequest.category",
        "path" : "ServiceRequest.category",
        "short" : "サービスリクエストの分類（【JP Core】オーダ種別、処方区分／注射区分）【詳細参照】",
        "definition" : "検索、分類、表示の目的でサービスを分類するコード。\n\n【JP Core仕様】オーダ種別（処方／注射）を必須とし、処方区分または注射区分を任意で指定する。"
      },
      {
        "id" : "ServiceRequest.category:first",
        "path" : "ServiceRequest.category",
        "sliceName" : "first",
        "short" : "オーダ種別（処方／注射）【詳細参照】",
        "definition" : "オーダ種別を示すコード。\n\n【JP Core仕様】親プロファイルでバインドされているJP_ServiceRequest_OrderCategory_VSから、処方オーダの場合は「prescription」（処方）、注射オーダの場合は「injection」（注射）を指定する（インバリアント jp-servicerequest-medication-ordercategory）。"
      },
      {
        "id" : "ServiceRequest.category:second",
        "path" : "ServiceRequest.category",
        "sliceName" : "second",
        "short" : "処方区分／注射区分【詳細参照】",
        "definition" : "処方区分または注射区分を示すコード。\n\n【JP Core仕様】オーダ種別が「prescription」（処方）の場合は処方区分を、「injection」（注射）の場合は注射区分を指定する。",
        "comment" : "【JP Core仕様】JP_MedicationRequestおよびJP_MedicationRequest_Injectionのcategoryと同じコード体系（MERIT-9処方オーダ表7、JAHIS処方データ交換規約JHSP0007表、JAHIS注射データ交換規約JHSI0001表）を使用する。処方区分の例：外来処方（OHP）、院外処方（OHO）、入院処方（IHP）、定期処方（ORD）、臨時処方（XTR）、退院処方（DCG）、持参薬処方（BDP）。注射区分の例：定時処方（FTP）、至急処方（EMP）、事後処方（PFP）、頓用処方（OTP）。複数の観点（例：入院処方かつ定期処方）を表す場合は繰り返して指定する。処方区分と注射区分のどちらを指定するかはオーダ種別に従い、本プロファイルでは制約しない。",
        "min" : 0,
        "max" : "*",
        "binding" : {
          "strength" : "required",
          "valueSet" : "http://jpfhir.jp/fhir/core/ValueSet/JP_MedicationCategory_VS"
        }
      },
      {
        "id" : "ServiceRequest.note",
        "path" : "ServiceRequest.note",
        "short" : "コメント（【JP Core】処方箋コメント）【詳細参照】",
        "definition" : "サービス要求について作成された、その他のメモやコメント。\n\n【JP Core仕様】本プロファイルでは、処方オーダ・注射オーダ全体に係るコメント（処方箋コメント）を記述する。",
        "comment" : "【JP Core仕様】個々の薬剤に係るコメントは、本プロファイルではなくJP_MedicationRequestまたはJP_MedicationRequest_Injectionのnoteに記述する。"
      }
    ]
  }
}

```
