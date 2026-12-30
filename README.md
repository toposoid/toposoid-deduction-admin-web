# toposoid-deduction-admin-web
This is a WEB API that works as a microservice within the Toposoid project.
Toposoid is a knowledge base construction platform.(see [Toposoid　Root Project](https://github.com/toposoid/toposoid.git))
This microservice provides the ability to manage multiple deductive inference logic to register, update microservices.

[![Unit Test And Build Image Action](https://github.com/toposoid/toposoid-deduction-admin-web/actions/workflows/action.yml/badge.svg?branch=main)](https://github.com/toposoid/toposoid-deduction-admin-web/actions/workflows/action.yml)

The functions of this microservice are in the red frame below.
<img width="1136" alt="" src="https://user-images.githubusercontent.com/82787843/169642794-6cf4c50f-a7e5-4688-bf3e-9994dfbedbc8.png">


## Requirements
* Docker version 29.4.x, or later
* docker-compose version 5.1.x

### Recommended Environment For Standalone
* Required: at least 16GB of RAM
* Required: 50G or higher　of HDD
* Please understand that since we are dealing with large models such as LLM, the Dockerfile size is large and the required machine SPEC is high.

## Setup For Standalone
```bssh
docker compose up
```
* The first startup takes a long time until docker pull finishes.

## Usage
```bash
# Please refer to the following for information on registering data to try deduction.
# ref. https://github.com/toposoid/toposoid-knowledge-register-web
#for example
TOKEN=$(docker exec -i $(docker ps --format '{{.ID}}\t{{.Image}}' | awk '$2 ~ /toposoid-deduction-admin-web/ {print $1}') bash -c "cd /app/toposoid-deduction-admin-web && ./get_test_token.sh") && IMAGE_JSON=$(curl -X POST http://localhost:9024/upload   -H 'X_TOPOSOID_TRANSVERSAL_STATE: {"userId":"ossuser","username":"guest","roleId":0,"csrfToken":"'$TOKEN'"}' -F "featureType=1"   -F "url=http://images.cocodataset.org/val2017/000000039769.jpg") && URL=$(echo "$IMAGE_JSON" | grep -o '"url": *"[^"]*"' | sed 's/"url": *"\([^"]*\)"/\1/') && curl -X POST -H "Content-Type: application/json" -H 'X_TOPOSOID_TRANSVERSAL_STATE: {"userId":"ossuser", "username":"guest", "roleId":0, "csrfToken":"'$TOKEN'"}' -d '{
    "premiseList": [],
    "premiseLogicRelation": [],
    "claimList": [
        {
            "sentence": "猫が２匹います。",
            "lang": "ja_JP",
            "extentInfoJson": "{}",
            "isNegativeSentence": false,
            "knowledgeForImages":[{
                "id": "",
                "imageReference": {
                    "reference": {
                        "url": "'$URL'",
                        "surface": "猫が",
                        "surfaceIndex": 0,
                        "isWholeSentence": false,
                        "originalUrlOrReference": "http://images.cocodataset.org/val2017/000000039769.jpg",
                        "metaInformations": []
                      },
                    "x": 0,
                    "y": 0,
                    "width": -1,
                    "height": -1
                }
            }],
            "knowledgeForTables": [],
            "knowledgeForDocument": {
              "id": "",
              "filename": "",
              "url": "",
              "titleOfTopPage": ""
            },
            "documentPageReference": {
              "pageNo": -1,
              "references": [],
              "tableOfContents": [],
              "headlines": []                
            }
        }
    ],
    "claimLogicRelation": [
    ]
}' http://localhost:9002/registerForManual
```

```bash
# Preparation Of Deduction
cat <<'EOT' > template.sh
TARGET_JSON=$(cat <<EOF
 { "analyzedSentenceObjects": [
    {
      "nodeMap": {
        "4adf4814-455e-426c-a51a-92421559bc73-2": {
          "localContext": {
            "domains": {
              "": ""
            },
            "categories": {
              "": ""
            },
            "rangeExpressions": {
              "": {}
            },
            "namedEntities": {},
            "lang": "ja_JP",
            "properNouns": {},
            "knowledgeFeatureReferences": []
          },
          "predicateArgumentStructure": {
            "caseGroupType": 0,
            "surface": "います。",
            "casePhrase": "",
            "casePhraseId": "",
            "modalityType": "-",
            "dependType": "D",
            "surfaceYomi": "います。",
            "normalizedNameYomi": "いる?居る",
            "parentId": -1,
            "isDenialWord": false,
            "normalizedName": "射る",
            "currentId": 2,
            "morphemes": [
              "動詞,*,母音動詞,基本連用形",
              "接尾辞,動詞性接尾辞,動詞性接尾辞ます型,基本形",
              "特殊,句点,*,*"
            ],
            "isMainSection": true,
            "nodeType": 1,
            "parallelType": "-",
            "isConditionalConnection": false,
            "caseType": "文末"
          },
          "propositionId": "00844155-4f2c-40ae-8935-3c45ea2ad260",
          "nodeId": "4adf4814-455e-426c-a51a-92421559bc73-2",
          "sentenceId": "4adf4814-455e-426c-a51a-92421559bc73"
        },
        "4adf4814-455e-426c-a51a-92421559bc73-1": {
          "localContext": {
            "domains": {
              "": ""
            },
            "categories": {
              "２": "数量"
            },
            "rangeExpressions": {
              "２": {
                "prefix": "",
                "quantity": "2",
                "unit": "匹",
                "range": "2"
              }
            },
            "namedEntities": {},
            "lang": "ja_JP",
            "properNouns": {},
            "knowledgeFeatureReferences": []
          },
          "predicateArgumentStructure": {
            "caseGroupType": 0,
            "surface": "２匹",
            "casePhrase": "",
            "casePhraseId": "",
            "modalityType": "-",
            "dependType": "D",
            "surfaceYomi": "にひき",
            "normalizedNameYomi": "にひき",
            "parentId": 2,
            "isDenialWord": false,
            "normalizedName": "２",
            "currentId": 1,
            "morphemes": [
              "名詞,数詞,*,*",
              "接尾辞,名詞性名詞助数辞,*,*"
            ],
            "isMainSection": false,
            "nodeType": 1,
            "parallelType": "-",
            "isConditionalConnection": false,
            "caseType": "無格"
          },
          "propositionId": "00844155-4f2c-40ae-8935-3c45ea2ad260",
          "nodeId": "4adf4814-455e-426c-a51a-92421559bc73-1",
          "sentenceId": "4adf4814-455e-426c-a51a-92421559bc73"
        },
        "4adf4814-455e-426c-a51a-92421559bc73-0": {
          "localContext": {
            "domains": {
              "ペット": "家庭・暮らし"
            },
            "categories": {
              "ペット": "動物"
            },
            "rangeExpressions": {
              "": {}
            },
            "namedEntities": {},
            "lang": "ja_JP",
            "properNouns": {},
            "knowledgeFeatureReferences": [
              {
                "source": "http://images.cocodataset.org/val2017/000000039769.jpg",
                "url": "$URL",
                "featureInputType": 0,
                "propositionId": "00844155-4f2c-40ae-8935-3c45ea2ad260",
                "featureExtendedFields": {},
                "sentenceId": "4adf4814-455e-426c-a51a-92421559bc73",
                "featureId": "$FEATURE_ID",
                "featureType": 1
              }
            ]
          },
          "predicateArgumentStructure": {
            "caseGroupType": 0,
            "surface": "ペットが",
            "casePhrase": "",
            "casePhraseId": "",
            "modalityType": "-",
            "dependType": "D",
            "surfaceYomi": "ぺっとが",
            "normalizedNameYomi": "ぺっと",
            "parentId": 2,
            "isDenialWord": false,
            "normalizedName": "ペット",
            "currentId": 0,
            "morphemes": [
              "名詞,普通名詞,*,*",
              "助詞,格助詞,*,*"
            ],
            "isMainSection": false,
            "nodeType": 1,
            "parallelType": "-",
            "isConditionalConnection": false,
            "caseType": "ガ格"
          },
          "propositionId": "00844155-4f2c-40ae-8935-3c45ea2ad260",
          "nodeId": "4adf4814-455e-426c-a51a-92421559bc73-0",
          "sentenceId": "4adf4814-455e-426c-a51a-92421559bc73"
        }
      },
      "edgeList": [
        {
          "hasInclusion": false,
          "dependType": "D",
          "parallelType": "-",
          "destinationId": "4adf4814-455e-426c-a51a-92421559bc73-2",
          "sourceId": "4adf4814-455e-426c-a51a-92421559bc73-1",
          "logicType": "-",
          "caseStr": "無格"
        },
        {
          "hasInclusion": false,
          "dependType": "D",
          "parallelType": "-",
          "destinationId": "4adf4814-455e-426c-a51a-92421559bc73-2",
          "sourceId": "4adf4814-455e-426c-a51a-92421559bc73-0",
          "logicType": "-",
          "caseStr": "ガ格"
        }
      ],
      "knowledgeBaseSemiGlobalNode": {
        "propositionId": "00844155-4f2c-40ae-8935-3c45ea2ad260",
        "localContextForFeature": {
          "lang": "ja_JP",
          "knowledgeFeatureReferences": []
        },
        "sentenceType": 1,
        "documentId": "4adf4814-455e-426c-a51a-92421559bc73",
        "sentenceId": "4adf4814-455e-426c-a51a-92421559bc73",
        "sentence": "ペットが２匹います。"
      },
      "deductionResult": {
        "authenticityType": 0,
        "coveredPropositionEdges": [],
        "evidenceKnowledgeList": [],
        "deductionPhaseType": 3
      }
    }
  ],
  "deductionConfiguration": {
    "actionModeType": 2,
    "llmModel": "",
    "llmModelHyperParameters": {},
    "maxTargetKnowledgeCount": 10
  }
}
EOF
)
EOT
```

```bash
# Deduction
TOKEN=$(docker exec -i $(docker ps --format '{{.ID}}\t{{.Image}}' | awk '$2 ~ /toposoid-deduction-admin-web/ {print $1}') bash -c "cd /app/toposoid-deduction-admin-web && ./get_test_token.sh") && IMAGE_JSON=$(curl -X POST http://localhost:9024/upload  -H 'X_TOPOSOID_TRANSVERSAL_STATE: {"userId":"ossuser","username":"guest","roleId":0,"csrfToken":"'$TOKEN'"}' -F "featureType=1" -F "url=http://images.cocodataset.org/val2017/000000039769.jpg") && URL=$(echo "$IMAGE_JSON" | grep -o '"url": *"[^"]*"' | sed 's/"url": *"\([^"]*\)"/\1/') && FEATURE_ID=$(basename "$URL" .jpg) && source template.sh && curl -X POST -H "Content-Type: application/json" -H 'X_TOPOSOID_TRANSVERSAL_STATE: {"userId":"ossuser", "username":"guest", "roleId":0, "csrfToken":"'$TOKEN'"}' --data-binary @- <<< "$TARGET_JSON" http://localhost:9003/executeDeduction
```

## Output
```json
{
  "analyzedSentenceObjects": [
    {
      "nodeMap": {
        "4adf4814-455e-426c-a51a-92421559bc73-2": {
          "localContext": {
            "domains": {
              "": ""
            },
            "categories": {
              "": ""
            },
            "rangeExpressions": {
              "": {}
            },
            "namedEntities": {},
            "lang": "ja_JP",
            "properNouns": {},
            "knowledgeFeatureReferences": []
          },
          "predicateArgumentStructure": {
            "caseGroupType": 0,
            "surface": "います。",
            "casePhrase": "",
            "casePhraseId": "",
            "modalityType": "-",
            "dependType": "D",
            "surfaceYomi": "います。",
            "normalizedNameYomi": "いる?居る",
            "parentId": -1,
            "isDenialWord": false,
            "normalizedName": "射る",
            "currentId": 2,
            "morphemes": [
              "動詞,*,母音動詞,基本連用形",
              "接尾辞,動詞性接尾辞,動詞性接尾辞ます型,基本形",
              "特殊,句点,*,*"
            ],
            "isMainSection": true,
            "nodeType": 1,
            "parallelType": "-",
            "isConditionalConnection": false,
            "caseType": "文末"
          },
          "propositionId": "00844155-4f2c-40ae-8935-3c45ea2ad260",
          "nodeId": "4adf4814-455e-426c-a51a-92421559bc73-2",
          "sentenceId": "4adf4814-455e-426c-a51a-92421559bc73"
        },
        "4adf4814-455e-426c-a51a-92421559bc73-1": {
          "localContext": {
            "domains": {
              "": ""
            },
            "categories": {
              "２": "数量"
            },
            "rangeExpressions": {
              "２": {
                "prefix": "",
                "quantity": "2",
                "unit": "匹",
                "range": "2"
              }
            },
            "namedEntities": {},
            "lang": "ja_JP",
            "properNouns": {},
            "knowledgeFeatureReferences": []
          },
          "predicateArgumentStructure": {
            "caseGroupType": 0,
            "surface": "２匹",
            "casePhrase": "",
            "casePhraseId": "",
            "modalityType": "-",
            "dependType": "D",
            "surfaceYomi": "にひき",
            "normalizedNameYomi": "にひき",
            "parentId": 2,
            "isDenialWord": false,
            "normalizedName": "２",
            "currentId": 1,
            "morphemes": [
              "名詞,数詞,*,*",
              "接尾辞,名詞性名詞助数辞,*,*"
            ],
            "isMainSection": false,
            "nodeType": 1,
            "parallelType": "-",
            "isConditionalConnection": false,
            "caseType": "無格"
          },
          "propositionId": "00844155-4f2c-40ae-8935-3c45ea2ad260",
          "nodeId": "4adf4814-455e-426c-a51a-92421559bc73-1",
          "sentenceId": "4adf4814-455e-426c-a51a-92421559bc73"
        },
        "4adf4814-455e-426c-a51a-92421559bc73-0": {
          "localContext": {
            "domains": {
              "ペット": "家庭・暮らし"
            },
            "categories": {
              "ペット": "動物"
            },
            "rangeExpressions": {
              "": {}
            },
            "namedEntities": {},
            "lang": "ja_JP",
            "properNouns": {},
            "knowledgeFeatureReferences": [
              {
                "source": "http://images.cocodataset.org/val2017/000000039769.jpg",
                "url": "http://toposoid-contents-admin-web:9012/contents/temporaryUse/01a2bbf3-8634-7011-b7fa-48748aed7746.jpg",
                "featureInputType": 0,
                "propositionId": "00844155-4f2c-40ae-8935-3c45ea2ad260",
                "featureExtendedFields": {},
                "sentenceId": "4adf4814-455e-426c-a51a-92421559bc73",
                "featureId": "01a2bbf3-8634-7011-b7fa-48748aed7746",
                "featureType": 1
              }
            ]
          },
          "predicateArgumentStructure": {
            "caseGroupType": 0,
            "surface": "ペットが",
            "casePhrase": "",
            "casePhraseId": "",
            "modalityType": "-",
            "dependType": "D",
            "surfaceYomi": "ぺっとが",
            "normalizedNameYomi": "ぺっと",
            "parentId": 2,
            "isDenialWord": false,
            "normalizedName": "ペット",
            "currentId": 0,
            "morphemes": [
              "名詞,普通名詞,*,*",
              "助詞,格助詞,*,*"
            ],
            "isMainSection": false,
            "nodeType": 1,
            "parallelType": "-",
            "isConditionalConnection": false,
            "caseType": "ガ格"
          },
          "propositionId": "00844155-4f2c-40ae-8935-3c45ea2ad260",
          "nodeId": "4adf4814-455e-426c-a51a-92421559bc73-0",
          "sentenceId": "4adf4814-455e-426c-a51a-92421559bc73"
        }
      },
      "edgeList": [
        {
          "hasInclusion": false,
          "dependType": "D",
          "parallelType": "-",
          "destinationId": "4adf4814-455e-426c-a51a-92421559bc73-2",
          "sourceId": "4adf4814-455e-426c-a51a-92421559bc73-1",
          "logicType": "-",
          "caseStr": "無格"
        },
        {
          "hasInclusion": false,
          "dependType": "D",
          "parallelType": "-",
          "destinationId": "4adf4814-455e-426c-a51a-92421559bc73-2",
          "sourceId": "4adf4814-455e-426c-a51a-92421559bc73-0",
          "logicType": "-",
          "caseStr": "ガ格"
        }
      ],
      "knowledgeBaseSemiGlobalNode": {
        "propositionId": "00844155-4f2c-40ae-8935-3c45ea2ad260",
        "localContextForFeature": {
          "lang": "ja_JP",
          "knowledgeFeatureReferences": []
        },
        "sentenceType": 1,
        "documentId": "4adf4814-455e-426c-a51a-92421559bc73",
        "sentenceId": "4adf4814-455e-426c-a51a-92421559bc73",
        "sentence": "ペットが２匹います。"
      },
      "deductionResult": {
        "authenticityType": 1,
        "coveredPropositionEdges": [
          {
            "sourceNode": {
              "terminalSurface": "２匹",
              "terminalId": "4adf4814-455e-426c-a51a-92421559bc73-1",
              "isConfirmed": true,
              "terminalUrl": "",
              "matchedKnowledgeNodes": [
                {
                  "propositionId": "01a2bbf3-0ddc-7e77-93da-61f5b2e335c2",
                  "isNegativeMeaning": false,
                  "featureInfo": {
                    "featureId": "",
                    "featureType": 4,
                    "similarity": -1
                  },
                  "nodeType": 1,
                  "deductionUnit": "ClauseBaseMatch",
                  "nodeId": "01a2bbf3-0dde-762c-b650-fb392a826305-1",
                  "sentenceId": "01a2bbf3-0dde-762c-b650-fb392a826305",
                  "isDenialWord": false,
                  "caseNameOnEdge": "無格"
                }
              ]
            },
            "destinationNode": {
              "terminalSurface": "います。",
              "terminalId": "4adf4814-455e-426c-a51a-92421559bc73-2",
              "isConfirmed": true,
              "terminalUrl": "",
              "matchedKnowledgeNodes": [
                {
                  "propositionId": "01a2bbf3-0ddc-7e77-93da-61f5b2e335c2",
                  "isNegativeMeaning": false,
                  "featureInfo": {
                    "featureId": "",
                    "featureType": 4,
                    "similarity": -1
                  },
                  "nodeType": 1,
                  "deductionUnit": "ClauseBaseMatch",
                  "nodeId": "01a2bbf3-0dde-762c-b650-fb392a826305-2",
                  "sentenceId": "01a2bbf3-0dde-762c-b650-fb392a826305",
                  "isDenialWord": false,
                  "caseNameOnEdge": "無格"
                }
              ]
            }
          },
          {
            "sourceNode": {
              "terminalSurface": "ペットが",
              "terminalId": "4adf4814-455e-426c-a51a-92421559bc73-0",
              "isConfirmed": true,
              "terminalUrl": "",
              "matchedKnowledgeNodes": [
                {
                  "propositionId": "01a2bbf3-0ddc-7e77-93da-61f5b2e335c2",
                  "isNegativeMeaning": false,
                  "featureInfo": {
                    "featureId": "01a2bbf3-0de0-799e-838c-9ddd0569e21b",
                    "featureType": 1,
                    "similarity": 0.9506547
                  },
                  "nodeType": 1,
                  "deductionUnit": "ClauseImageMatch",
                  "nodeId": "01a2bbf3-0de0-799e-838c-9ddd0569e21b",
                  "sentenceId": "01a2bbf3-0dde-762c-b650-fb392a826305",
                  "isDenialWord": false,
                  "caseNameOnEdge": "ガ格"
                }
              ]
            },
            "destinationNode": {
              "terminalSurface": "います。",
              "terminalId": "4adf4814-455e-426c-a51a-92421559bc73-2",
              "isConfirmed": true,
              "terminalUrl": "",
              "matchedKnowledgeNodes": [
                {
                  "propositionId": "01a2bbf3-0ddc-7e77-93da-61f5b2e335c2",
                  "isNegativeMeaning": false,
                  "featureInfo": {
                    "featureId": "",
                    "featureType": -1,
                    "similarity": -1
                  },
                  "nodeType": 1,
                  "deductionUnit": "ClauseImageMatch",
                  "nodeId": "01a2bbf3-0dde-762c-b650-fb392a826305-2",
                  "sentenceId": "01a2bbf3-0dde-762c-b650-fb392a826305",
                  "isDenialWord": false,
                  "caseNameOnEdge": "ガ格"
                }
              ]
            }
          }
        ],
        "evidenceKnowledgeList": [
          {
            "propositionId": "01a2bbf3-0ddc-7e77-93da-61f5b2e335c2",
            "isNegativeMeaning": false,
            "sentenceId": "01a2bbf3-0dde-762c-b650-fb392a826305",
            "deductionUnits": [
              "EmbeddingSentenceMatch",
              "EmbeddingSentenceMatch"
            ],
            "featureInfoList": [
              {
                "featureId": "01a2bbf3-0dde-762c-b650-fb392a826305",
                "featureType": 0,
                "similarity": 0.7795893
              }
            ]
          },
          {
            "propositionId": "01a2bbf3-0ddc-7e77-93da-61f5b2e335c2",
            "isNegativeMeaning": false,
            "sentenceId": "01a2bbf3-0dde-762c-b650-fb392a826305",
            "deductionUnits": [
              "ClauseBaseMatch"
            ],
            "featureInfoList": [
              {
                "featureId": "",
                "featureType": 4,
                "similarity": -1
              }
            ]
          },
          {
            "propositionId": "01a2bbf3-0ddc-7e77-93da-61f5b2e335c2",
            "isNegativeMeaning": true,
            "sentenceId": "01a2bbf3-0dde-762c-b650-fb392a826305",
            "deductionUnits": [
              "ClauseImageMatch"
            ],
            "featureInfoList": [
              {
                "featureId": "01a2bbf3-0de0-799e-838c-9ddd0569e21b",
                "featureType": 1,
                "similarity": 0.9506547
              }
            ]
          },
          {
            "propositionId": "01a2bbf3-0ddc-7e77-93da-61f5b2e335c2",
            "isNegativeMeaning": true,
            "sentenceId": "01a2bbf3-0dde-762c-b650-fb392a826305",
            "deductionUnits": [
              "ClauseImageMatch"
            ],
            "featureInfoList": [
              {
                "featureId": "",
                "featureType": -1,
                "similarity": -1
              }
            ]
          }
        ],
        "deductionPhaseType": 1
      }
    }
  ],
  "deductionConfiguration": {
    "actionModeType": 2,
    "llmModel": "",
    "llmModelHyperParameters": {},
    "maxTargetKnowledgeCount": 10
  }
}
```

## Json details

* AnalyzedSentenceObjects

| name | type                         | explanation   |
| ------------- |------------------------------|---------------|
| analyzedSentenceObjects | List[AnalyzedSentenceObject] | see AnalyzedSentenceObject |


* AnalyzedSentenceObject

| name | type                           | explanation                                     |
| ----------- |--------------------------------|-------------------------------------------------|
| nodeMap | Map[String, KnowledgeBaseNode] | key:Node Identifier value:see KnowledgeBaseNode |
|edgeList| List[KnowledgeBaseEdge]        | see KnowledgeBaseEdge                           |
|knowledgeBaseSemiGlobalNode| KnowledgeBaseSemiGlobalNode| see KnowledgeBaseSemiGlobalNode                 |
|deductionResult|DeductionResult| see DeductionResult                             |

* KnowledgeBaseNode

| name | type                           | explanation            |
| ----------- |--------------------------------|------------------------|
|nodeId| String                         | Node Identifier        |
|propositionId| String                         | Proposition Identifier |
|sentenceId| Stirng                         | Sentence  Identifier   |
|predicateArgumentStructure| see PredicateArgumentStructure |
|localContext| LocalContext| see LocalContext       |

* PredicateArgumentStructure

| name | type    | explanation                                                                          |
| ----------- |---------|--------------------------------------------------------------------------------------|
|currentId| Int     | ID that identifies which clause of the sentence                                      |
|parentId| Int     | ID of the clause to which the relevant clause relates                                |
|isMainSection| Boolean | Flag indicating end of sentence true/false                                           |
|surface| String  | expression of clauses                                                                |
|normalizedName| String  | Normalized expression of clauses                                                     |
|dependType| String  | Relationship with parent clause Dependency relationship: D, Parallel relationship: P |
|caseType| String  | Clause case information                                                              |
|isDenialWord| Boolean | Flag representing negative expression true/false                                     |
|isConditionalConnection| Boolean | Flags representing conditional clauses and similar clauses                           |
|surfaceYomi| String  | Pronunciation of normalized expression of clauses                                    |
|modalityType| String  | Type of modality                                                                     |
|parallelType| String  | Type of  parallel                                                                            |
|nodeType| Int     |   com.ideal.linked.toposoid.common.SentenceType                                                                                   |
|morphemes|  List[String]       |  Morphological analysis results                                                                                    |

* localContext

| name | type    | explanation                                           |
| ----------- |---------|-------------------------------------------------------|
|lang|String| language locale                                       |
|namedEntity|String| named entity                                          |
|rangeExpressions| Map[String, Map[String, String]| uantity range representation                          |
|categories|Map[String, String]| Category (For Japanese, see the KNP feature category) |
|domains|Map[String, String]| Domain (For Japanese, refer to KNP's feature domain)  |
|knowledgeFeatureReferences|List[KnowledgeFeatureReference]| see  KnowledgeFeatureReference |


* KnowledgeFeatureReference

| name | type   | explanation                                  |
| ----------- |--------|----------------------------------------------|
|propositionId| String | Proposition Identifier                       |
|sentenceId| String | Sentence  Identifier                         |
|featureId| String | Feature  Identifier                          |
|featureType| Int    | com.ideal.linked.toposoid.common。FeatureType |
|url| String | Feature information URL                      |
|source| String | Feature informatio　Source                    |
|featureInputType| Int    | com.ideal.linked.toposoid.common.DataEntryType            |
|extentText| String | Default:{}                                   |


* KnowledgeBaseEdge

| name | type    | explanation                                                                    |
| ----------- |---------|--------------------------------------------------------------------------------|
|sourceId| String  | ID that identifies the child of the dependency in the relation between clauses |
|destinationId| String  | ID that identifies the dependent parent in the relation between clauses        |
|caseStr| String  | Relations between clauses (case structure, etc.)                               |
|dependType| String  | ref. KnowledgeBaseNode's dependType                                            |
|parallelType| String  | ref. KnowledgeBaseNode's　parallelType                                          |
|hasInclusion| Boolean | Presence of inclusion relationship                                             |
|logicType| String  | ref. KnowledgeBaseNode's logicType                                             |


* KnowledgeBaseSemiGlobalNode

| name | type   | explanation                |
| ----------- |--------|----------------------------|
|propositionId| String | Proposition Identifier     |
|sentenceId| String | Sentence  Identifier       |
|sentence| String | sentence                   |
|sentenceType| Int    | 0:Premise, 1:Claim         |
|localContextForFeature|LocalContextForFeature| see LocalContextForFeature |


* LocalContextForFeature

| name | type   | explanation |
| ----------- |--------|-------------|
|lang| String | language locale  |
|knowledgeFeatureReferences|    List[KnowledgeFeatureReference]    | see  KnowledgeFeatureReference       |

* DeductionResult

| name | type                           | explanation |
| ----------- |--------------------------------|-------------|
|status| Boolean                        |             |
|coveredPropositionResults| List[CoveredPropositionResult] | see CoveredPropositionResult |
|havePremiseInGivenProposition| Boolean                        |             |

* CoveredPropositionResult

| name | type    | explanation                 |
| ----------- |---------|-----------------------------|
|deductionUnit| String  |                             |
|sentenceId| String  | Sentence  Identifier        |
|coveredPropositionEdges|  List[CoveredPropositionEdge]       | see  CoveredPropositionEdge |
|knowledgeBaseSideInfoList| List[KnowledgeBaseSideInfo]        | see     KnowledgeBaseSideInfo  |

* CoveredPropositionEdge

| name | type    | explanation                |
| ----------- |---------|----------------------------|
|sourceNode|CoveredPropositionNode| see CoveredPropositionNode |
|destinationNode|CoveredPropositionNode| see CoveredPropositionNode|

* CoveredPropositionNode

| name | type   | explanation                |
| ----------- |--------|----------------------------|
|terminalId| String ||
|terminalSurface|String||
|terminalUrl|String||

* KnowledgeBaseSideInfo

| name | type   | explanation |
| ----------- |--------|-------------|
|propositionId| String |Proposition Identifier|
|sentenceId| String |   Sentence  Identifier          |
|featureInfoList|List[MatchedFeatureInfo]| see MatchedFeatureInfo        |

* MatchedFeatureInfo

| name | type   | explanation |
| ----------- |--------|-------------|
|featureId| String | Feature Identifier    |
|similarity| Float  |Similarity during matching|

# Note

## License
This program is offered under a commercial and under the AGPL license.
For commercial licensing, contact us at https://toposoid.com/contact.  For AGPL licensing, see below.

AGPL licensing:
This program is free software: you can redistribute it and/or modify
it under the terms of the GNU Affero General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU Affero General Public License for more details.

You should have received a copy of the GNU Affero General Public License
along with this program.  If not, see <https://www.gnu.org/licenses/>.

## Author
* Makoto Kubodera([Linked Ideal LLC.](https://linked-ideal.com/))

Thank you!
