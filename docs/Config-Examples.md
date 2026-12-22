---
internal: true
---

# Playback Config Examples

The playback service and features available to clients are configured via the [Playback Configuration API](../reference/Playback-Configuration-API.yaml).

Client onboarding is managed through client configuration which is managed in the AWS DynamoDB table 'playback-api-production-clients-configs' and holds
information for a client specific for playback such as:

Here are some working examples of current LIVE Playback Configurations. Note that Playback is modular so you can add many additional optional settings to the mandatory setup.

Supported auth models:

- Fusion
- JWKS
- Fusion with JWT enrichment

Examples:
- Fusion - Mandatory
- JWKS Playback Auth - Mandatory
- Fusion with JWT enrichment

Additions:
- Playback - Tokenized
- Playback - Bitmovin Analytics
- Playback - Adaptive
- Playback - Ads

Feature Flags:

- GeoRestriction


## Fusion Playback - Mandatory
```json
{
    "description": "Fusion Mandatory",
    "tenantId": "{Unique-CloudMatrix}",
    "tags": [
        "A Tag"
    ],
    "domains": [
        "https://playback-sdk-demo.dev.streamamg.com",
        "https://playback-sdk-demo.qa.streamamg.com",
        "https://playback-sdk-demo.staging.streamamg.com",
        "https://playback-sdk-demo.streamamg.com"
    ],
    "player": {
        "bitmovin": {
            "license": "11111111-2222-3333-4444-555555555555",
            "integrations": {
                "mux": {
                    "player_name": "bitmovin-{name}",
                    "env_key": "1235aavjadwdw11111d1n"
                }
            }
        }
    },
    "defaults": {
        "auth": "jwtsso",
        "player": "bitmovin",
        "entitlements": "fusion"
    },
    "entitlements": {
        "defaultEntryEntitlement": [
            "{CloudMatrix-Configuration}"
        ]
    }
}
```
## JWKS Playback Auth - Mandatory

```json
{
    "description": "JWKS Mandatory",
    "tenantId": "{Unique-CloudMatrix}",
    "tags": [
        "A Tag"
    ],
    "auth": {
        "jwks": {
            "url": "https://auth-server/.well-known/jwks.json",
            "iss": "client.live.com",
            "aud": "playback.streamamg.com",
            "claims": {
                "customer": "sub",
                "session": "jti",
                "entry": "entry_id"
            }
        }
    },
    "domains": [
        "https://playback-sdk-demo.dev.streamamg.com",
        "https://playback-sdk-demo.qa.streamamg.com",
        "https://playback-sdk-demo.staging.streamamg.com",
        "https://playback-sdk-demo.streamamg.com"
    ],
    "player": {
        "bitmovin": {
            "license": "11111111-2222-3333-4444-555555555555",
            "integrations": {
                "mux": {
                    "player_name": "bitmovin-{name}",
                    "env_key": "1235aavjadwdw11111d1n"
                },
                "resume": {
                    "enabled": true,
                    "jwtSecretKey": "{random UUID}"
                }
            }
        }
    },
    "defaults": {
        "auth": "jwks",
        "player": "bitmovin"
    },
    "entitlements": {
        "defaultEntryEntitlement": [
            "{CloudMatrix-Configuration}"
        ]
    }
}
```

## Fusion with JWT enrichment

```json
{
    "description": "Fusion JWT Enrichment",
    "tenantId": "{Unique-CloudMatrix}",
    "tags": [
        "A Tag"
    ],
    "domains": [
        "https://playback-sdk-demo.dev.streamamg.com",
        "https://playback-sdk-demo.qa.streamamg.com",
        "https://playback-sdk-demo.staging.streamamg.com",
        "https://playback-sdk-demo.streamamg.com"
    ],
    "player": {
        "bitmovin": {
            "license": "11111111-2222-3333-4444-555555555555",
            "integrations": {
                "mux": {
                    "player_name": "bitmovin-{name}",
                    "env_key": "1235aavjadwdw11111d1n"
                }
            }
        }
    },
    "defaults": {
        "auth": "jwtsso",
        "player": "bitmovin",
        "entitlements": "fusion"
    },
    "entitlements": {
        "defaultEntryEntitlement": [
            "*"
        ],
        "jwtClaims": [
            "custom:roles",
            "custom:scope",
            "custom:permissions",
            "custom:entitlement"
        ]
    }
}
```

## Playback - Tokenized
```json
{
    "description": "Fusion Tokenizer",
    "tenantId": "{Unique-CloudMatrix}",
    "tags": [
        "A Tag"
    ],
    "domains": [
        "https://playback-sdk-demo.dev.streamamg.com",
        "https://playback-sdk-demo.qa.streamamg.com",
        "https://playback-sdk-demo.staging.streamamg.com",
        "https://playback-sdk-demo.streamamg.com"
    ],
    "deliveryConfiguration": {
        "tokenizer": {
            "streamamg-test.akamaized.net": {
                "key": "{secure token by video team}",
                "tokenName": "hdnts",
                "type": "akamai",
                "windowSeconds": 60
            }
        }
    },
    "player": {
        "bitmovin": {
            "license": "11111111-2222-3333-4444-555555555555",
            "integrations": {
                "mux": {
                    "player_name": "bitmovin-{name}",
                    "env_key": "1235aavjadwdw11111d1n"
                },
                "resume": {
                    "enabled": true,
                    "jwtSecretKey": "{random UUID}"
                }
            }
        }
    },
    "defaults": {
        "auth": "jwtsso",
        "player": "bitmovin",
        "entitlements": "fusion"
    },
    "entitlements": {
        "defaultEntryEntitlement": [
            "{CloudMatrix-Configuration}"
        ]
    }
}
```

Note: to apply this to JWKS, use the exact same `deliveryConfiguration` object in the `JWKS Playback Auth - Mandatory` config.

## Playback - Bitmovin Analytics
```json
{
    "description": "Fusion Bitmovin-Analytics",
    "tenantId": "{Unique-CloudMatrix}",
    "tags": [
        "A Tag"
    ],
    "domains": [
        "https://playback-sdk-demo.dev.streamamg.com",
        "https://playback-sdk-demo.qa.streamamg.com",
        "https://playback-sdk-demo.staging.streamamg.com",
        "https://playback-sdk-demo.streamamg.com"
    ],
    "player": {
        "bitmovin": {
            "license": "11111111-2222-3333-4444-555555555555",
            "integrations": {
                "analytics": {
                    "key": "abc12iaaaccsid231a8qfp"
                },
                "resume": {
                    "enabled": true,
                    "jwtSecretKey": "{random UUID}"
                }
            }
        }
    },
    "defaults": {
        "auth": "jwtsso",
        "player": "bitmovin",
        "entitlements": "fusion"
    },
    "entitlements": {
        "defaultEntryEntitlement": [
            "{CloudMatrix-Configuration}"
        ]
    }
}
```
Note: you CANNOT have both bitmovin analytics and mux analytics in the same config due to how either is initialised


## Playback - Adaptive
```json
{
    "description": "Fusion Adaptive",
    "tenantId": "{Unique-CloudMatrix}",
    "tags": [
        "A Tag"
    ],
    "domains": [
        "https://playback-sdk-demo.dev.streamamg.com",
        "https://playback-sdk-demo.qa.streamamg.com",
        "https://playback-sdk-demo.staging.streamamg.com",
        "https://playback-sdk-demo.streamamg.com"
    ],
    "player": {
        "bitmovin": {
            "license": "11111111-2222-3333-4444-555555555555",
            "integrations": {
                "mux": {
                    "player_name": "bitmovin-{name}",
                    "env_key": "1235aavjadwdw11111d1n"
                },
                "resume": {
                    "enabled": true,
                    "jwtSecretKey": "{random UUID}"
                }
            },
            "adaptation": {
                "bitrates": {
                    "minSelectableAudioBitrate": "100bps",
                    "maxSelectableAudioBitrate": "1000bps",
                    "minSelectableVideoBitrate": "100bps",
                    "maxSelectableVideoBitrate": "100bps"
                },
                "limitToPlayerSize": false,
                "exclude": false,
                "desktop": {
                    "bitrates": {
                        "minSelectableAudioBitrate": "100bps",
                        "maxSelectableAudioBitrate": "100bps",
                        "minSelectableVideoBitrate": "100bps",
                        "maxSelectableVideoBitrate": "100bps"
                    },
                    "qualityStabilityBalance": 1,
                    "limitToPlayerSize": false,
                    "exclude": false
                },
                "mobile": {
                    "bitrates": {
                        "minSelectableAudioBitrate": "100bps",
                        "maxSelectableAudioBitrate": "100bps",
                        "minSelectableVideoBitrate": "100bps",
                        "maxSelectableVideoBitrate": "100bps"
                    },
                    "qualityStabilityBalance": 1,
                    "limitToPlayerSize": false,
                    "exclude": false
                }
            },
            "buffer": {
                "audio": {
                    "backwardduration": 10,
                    "forwardduration": 10
                },
                "video": {
                    "backwardduration": 10,
                    "forwardduration": 10
                }
            }
        }
    },
    "defaults": {
        "auth": "jwtsso",
        "player": "bitmovin",
        "entitlements": "fusion"
    },
    "entitlements": {
        "defaultEntryEntitlement": [
            "{CloudMatrix-Configuration}"
        ]
    }
}
```
Note: to apply this to JWKS, use the exact same `adaptation` object in the `JWKS Playback Auth - Mandatory` config.

## Playback - Ads
```json
{
    "description": "Fusion Ads",
    "tenantId": "{Unique-CloudMatrix}",
    "tags": [
        "A Tag"
    ],
    "domains": [
        "https://playback-sdk-demo.dev.streamamg.com",
        "https://playback-sdk-demo.qa.streamamg.com",
        "https://playback-sdk-demo.staging.streamamg.com",
        "https://playback-sdk-demo.streamamg.com"
    ],
    "deliveryConfiguration": {
        "tokenizer": {
            "streamamg-test.akamaized.net": {
                "key": "{secure token by video team}",
                "tokenName": "hdnts",
                "type": "akamai",
                "windowSeconds": 60
            }
        }
    },
    "player": {
        "bitmovin": {
            "license": "11111111-2222-3333-4444-555555555555",
            "integrations": {
                "mux": {
                    "player_name": "bitmovin-{name}",
                    "env_key": "1235aavjadwdw11111d1n"
                },
                "resume": {
                    "enabled": true,
                    "jwtSecretKey": "{random UUID}"
                }
            }
        }
    },
    "globalAdverts": [
        {
            "adType": "vast",
            "discardAfterPlayback": true,
            "id": "some-id",
            "persistent": true,
            "position": "50%",
            "preloadOffset": 0,
            "skippableAfter": 0,
            "url": "url"
        }
    ],
    "defaults": {
        "auth": "jwtsso",
        "player": "bitmovin",
        "entitlements": "fusion"
    },
    "entitlements": {
        "defaultEntryEntitlement": [
            "{CloudMatrix-Configuration}"
        ]
    }
}
```
Note: to apply this to JWKS, use the exact same `globalAdverts` object in the `JWKS Playback Auth - Mandatory` config.


## Playback - FeatureFlags : GeoRestriction

```json
{
    "description": "Fusion GeoRestriction",
    "tenantId": "{Unique-CloudMatrix}",
    "tags": [
        "A Tag"
    ],
    "domains": [
        "https://playback-sdk-demo.dev.streamamg.com",
        "https://playback-sdk-demo.qa.streamamg.com",
        "https://playback-sdk-demo.staging.streamamg.com",
        "https://playback-sdk-demo.streamamg.com"
    ],
    "featureFlags": {
        "geoRestriction": false,
        "geoLocationOverride": false
    },
    "player": {
        "bitmovin": {
            "license": "11111111-2222-3333-4444-555555555555",
            "integrations": {
                "mux": {
                    "player_name": "bitmovin-{name}",
                    "env_key": "1235aavjadwdw11111d1n"
                },
                "resume": {
                    "enabled": true,
                    "jwtSecretKey": "{random UUID}"
                }
            }
        }
    },
    "defaults": {
        "auth": "jwtsso",
        "player": "bitmovin",
        "entitlements": "fusion"
    },
    "entitlements": {
        "defaultEntryEntitlement": [
            "{CloudMatrix-Configuration}"
        ]
    }
}
```

Note: to apply this to JWKS, use the exact same `featureFlags` object in the `JWKS Playback Auth - Mandatory` config.
