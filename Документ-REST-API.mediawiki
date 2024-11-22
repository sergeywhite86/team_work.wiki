Документ доступен при запущенном приложении по ссылке http://localhost:8080/v3/api-docs

{
  "openapi": "3.0.1",
  "servers": [
    {
      "url": "http://localhost:8080",
      "description": "Generated server url"
    }
  ],
  "paths": {
    "/rule": {
      "get": {
        "tags": [
          "rule-controller"
        ],
        "operationId": "getRules",
        "responses": {
          "200": {
            "description": "OK",
            "content": {
              "*/*": {
                "schema": {
                  "type": "array",
                  "items": {
                    "$ref": "#/components/schemas/Rule"
                  }
                }
              }
            }
          }
        }
      },
      "post": {
        "tags": [
          "rule-controller"
        ],
        "operationId": "addRule",
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "$ref": "#/components/schemas/Rule"
              }
            }
          },
          "required": true
        },
        "responses": {
          "200": {
            "description": "OK",
            "content": {
              "*/*": {
                "schema": {
                  "$ref": "#/components/schemas/Rule"
                }
              }
            }
          }
        }
      }
    },
    "/rule/stats": {
      "get": {
        "tags": [
          "rule-controller"
        ],
        "operationId": "getRuleStatistics",
        "responses": {
          "200": {
            "description": "OK",
            "content": {
              "*/*": {
                "schema": {
                  "$ref": "#/components/schemas/StatisticResponse"
                }
              }
            }
          }
        }
      }
    },
    "/recommendation/{user_Id}": {
      "get": {
        "tags": [
          "recommendations-controller"
        ],
        "operationId": "getPersonalRecommendations",
        "parameters": [
          {
            "name": "user_Id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "OK",
            "content": {
              "*/*": {
                "schema": {
                  "$ref": "#/components/schemas/RecommendationDto"
                }
              }
            }
          }
        }
      }
    },
    "/rule/{id}": {
      "delete": {
        "tags": [
          "rule-controller"
        ],
        "operationId": "deleteRule",
        "parameters": [
          {
            "name": "id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "integer",
              "format": "int64"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "OK"
          }
        }
      }
    }
  },
  "components": {
    "schemas": {
      "Query": {
        "type": "object",
        "properties": {
          "query": {
            "type": "string",
            "enum": [
              "USER_OF",
              "TRANSACTION_SUM_COMPARE_DEPOSIT_WITHDRAW",
              "ACTIVE_USER_OF",
              "TRANSACTION_SUM_COMPARE",
              "PRODUCT_OR_PRODUCT_SUMS_DEPOSIT_MORE_VALUE"
            ]
          },
          "arguments": {
            "type": "array",
            "items": {
              "type": "string"
            }
          },
          "negate": {
            "type": "boolean"
          }
        }
      },
      "Rule": {
        "type": "object",
        "properties": {
          "id": {
            "type": "integer",
            "format": "int64"
          },
          "ruleStatistic": {
            "$ref": "#/components/schemas/RuleStatistic"
          },
          "product_name": {
            "type": "string"
          },
          "product_id": {
            "type": "string"
          },
          "product_text": {
            "type": "string"
          },
          "rule": {
            "type": "array",
            "items": {
              "$ref": "#/components/schemas/Query"
            }
          }
        }
      },
      "RuleStatistic": {
        "type": "object",
        "properties": {
          "id": {
            "type": "integer",
            "format": "int64"
          },
          "count": {
            "type": "integer",
            "format": "int32"
          },
          "rule": {
            "$ref": "#/components/schemas/Rule"
          }
        }
      },
      "RuleStatisticDto": {
        "type": "object",
        "properties": {
          "rule_id": {
            "type": "integer",
            "format": "int64"
          },
          "count": {
            "type": "integer",
            "format": "int32"
          }
        }
      },
      "StatisticResponse": {
        "type": "object",
        "properties": {
          "stats": {
            "type": "array",
            "items": {
              "$ref": "#/components/schemas/RuleStatisticDto"
            }
          }
        }
      },
      "Recommendation": {
        "type": "object",
        "properties": {
          "id": {
            "type": "string",
            "format": "uuid"
          },
          "name": {
            "type": "string"
          },
          "text": {
            "type": "string"
          }
        }
      },
      "RecommendationDto": {
        "type": "object",
        "properties": {
          "userId": {
            "type": "string",
            "format": "uuid"
          },
          "recommendations": {
            "type": "array",
            "items": {
              "$ref": "#/components/schemas/Recommendation"
            }
          }
        }
      }
    }
  }
}