# O-RAN NETCONF 2013 Revision Port to netconf 10.0.x

This document summarizes the changes ported from `netconf-6.0.6-ios-mcn` to `netconf-10.0.x` to enable
IETF NETCONF 2013-09-29 revision support for O-RAN compatibility.

**This version is compatible with Lighty 23.x (ODL Vanadium).**

## Version Compatibility

| Component | Lighty 23.x | netconf-10.0.x |
|-----------|-------------|----------------|
| binding-parent | 15.0.x | 15.0.7 |
| yangtools | 14.0.20 | 14.x |
| netconf | 10.0.2 | **10.0.4-SNAPSHOT** |

## Overview

Two key changes were made:

1. **Added `ietf-netconf@2013-09-29` YANG model** - The 2013 revision adds NACM (RFC 6536) attributes 
   to `delete-config` and `kill-session` RPCs, required for O-RAN SMO compatibility.

2. **Fixed `NetconfMessageTransformer` RPC result parsing** - Ensures the correct schema context is used 
   when parsing base NETCONF RPC responses.

## Changed Files

### 1. New Model Module: `model/rfc6241/`

**New files:**
- `model/rfc6241/pom.xml` - Maven module definition
- `model/rfc6241/src/main/yang/ietf-netconf@2013-09-29.yang` - YANG model with 2013-09-29 revision

The model module:
- Uses `netconf-parent` as parent (inherits yangtools 14.x bindings)
- Depends on `rfc6991-ietf-inet-types` for inet:uri type
- Depends on `rfc8341` (NACM) for nacm:default-deny-all extension

### 2. Updated `model/pom.xml`

Added `rfc6241` to the modules list.

### 3. Fixed `NetconfMessageTransformer.java`

**File:** `plugins/netconf-client-mdsal/src/main/java/org/opendaylight/netconf/client/mdsal/impl/NetconfMessageTransformer.java`

**Changes to `toRpcResult()` method:**
- Added `needToUseBaseCtxForResult` boolean to track when base NETCONF context is needed
- When parsing RPC results, uses `baseSchema.databind()` for base NETCONF operations
- This ensures the correct schema context is used when the device doesn't advertise base netconf models

**Changes to `parseResult()` method:**
- Added `DatabindContext effectiveDatabind` parameter
- Uses the provided databind context instead of the class field

**Updated `toActionResult()` method:**
- Updated call to `parseResult()` to pass `databind` explicitly

## Build Instructions

### Build from Root (Full)

```bash
cd netconf-10.0.x
mvn clean install -DskipTests
```

### Build Only Required Modules (Faster)

```bash
cd netconf-10.0.x
mvn clean install -DskipTests -pl parent,model/rfc6241,plugins/netconf-client-mdsal -am
```

### Build Only Model

```bash
cd netconf-10.0.x/model/rfc6241
mvn clean install
```

## Integration with Lighty 23.x

After building, update your `lighty-sdnr-lite-app/pom.xml`:

```xml
<!-- Replace old 6.0.6-SNAPSHOT model with 10.0.4-SNAPSHOT -->
<dependency>
    <groupId>org.opendaylight.netconf.model</groupId>
    <artifactId>rfc6241</artifactId>
    <version>10.0.4-SNAPSHOT</version>
    <exclusions>
        <exclusion>
            <groupId>org.opendaylight.ietf.model</groupId>
            <artifactId>rfc6241</artifactId>
        </exclusion>
    </exclusions>
</dependency>
```

**IMPORTANT:** With netconf 10.0.4-SNAPSHOT containing the transformer fix, you may be able to 
**remove the `netconf-transformer-patch` module** from your Lighty app - the fix is now built 
into the netconf JAR itself!

## Expected Artifacts After Build

| Artifact | Version |
|----------|---------|
| `org.opendaylight.netconf.model:rfc6241` | `10.0.4-SNAPSHOT` |
| `org.opendaylight.netconf:netconf-client-mdsal` | `10.0.4-SNAPSHOT` |

## Upstream Contribution Notes

For upstream contribution to OpenDaylight:

1. **ietf-netconf@2013-09-29 model** - Should be contributed to the `ietf-yang-models` repository
2. **NetconfMessageTransformer fix** - Should be contributed to the `netconf` repository

## Compatibility

- ODL netconf: 10.0.x (Vanadium compatible)
- Yangtools: 14.x (via binding-parent 15.0.7)
- Lighty: 23.x
- IETF NETCONF revision: 2013-09-29 (RFC 6241 + RFC 6536 NACM extensions)
