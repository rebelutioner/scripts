# Universal OS Builder - Error Intelligence Knowledge Base

## Overview

The Error Intelligence System maintains a comprehensive database of common build failures, their root causes, and remediation strategies across multiple OS platforms and build systems.

## Error Patterns

### Category 1: Build System Failures

#### Pattern: Soong Bootstrap Failure

```json
{
  "id": "soong_bootstrap_001",
  "error_pattern": "blueprint bootstrap failure",
  "indicators": [
    "error: bootstrap.go.*: failed to",
    "*.blueprint.*: syntax error",
    "module.*: duplicate definition"
  ],
  "root_causes": [
    {
      "cause": "Duplicate module definition in Android.bp",
      "confidence": 0.85,
      "frequency": "HIGH",
      "fix": {
        "action": "Merge modules with identical names",
        "command": "grep -n 'cc_library {' Android.bp | sort | uniq -d",
        "reference": "https://android.googlesource.com/platform/build/soong"
      }
    },
    {
      "cause": "Syntax error in Android.bp",
      "confidence": 0.70,
      "frequency": "MEDIUM",
      "fix": {
        "action": "Validate Android.bp syntax",
        "command": "m --dry-run 2>&1 | head -50",
        "common_issues": [
          "Missing closing braces",
          "Incorrect property types",
          "Reserved keyword usage"
        ]
      }
    }
  ],
  "prevention": "Use bpfmt to format Android.bp files before commit"
}
```

#### Pattern: Missing Module Definition

```json
{
  "id": "missing_module_001",
  "error_pattern": "module .* not defined",
  "indicators": [
    "error: module not found",
    "unresolved dependency"
  ],
  "root_causes": [
    {
      "cause": "Required repository not synced",
      "confidence": 0.90,
      "frequency": "HIGH",
      "fix": {
        "action": "Add missing repository to local_manifest.xml",
        "template": "<project path=\"path/to/module\" name=\"owner/repo\" revision=\"branch\" />"
      }
    }
  ]
}
```

### Category 2: Kernel Compilation Failures

#### Pattern: Kernel Module Build Error

```json
{
  "id": "kernel_build_001",
  "error_pattern": "error: .*\.o: undefined reference",
  "indicators": [
    "undefined reference to",
    "kernel module compilation failed"
  ],
  "root_causes": [
    {
      "cause": "Kernel source mismatch with device tree",
      "confidence": 0.75,
      "frequency": "HIGH",
      "fix": {
        "action": "Verify kernel version matches ROM target",
        "verification_steps": [
          "grep -r 'KERNEL_VERSION' device/*/",
          "Check kernel/Makefile for VERSION and PATCHLEVEL"
        ]
      }
    },
    {
      "cause": "Missing kernel header files",
      "confidence": 0.65,
      "frequency": "MEDIUM",
      "fix": {
        "action": "Ensure kernel headers are properly exported",
        "command": "ls -la kernel/*/include/"
      }
    }
  ]
}
```

### Category 3: SELinux Policy Failures

#### Pattern: SELinux Policy Denial

```json
{
  "id": "selinux_denial_001",
  "error_pattern": "avc: denied",
  "indicators": [
    "type=AVC msg=audit",
    "denied { .* } for"
  ],
  "analysis": {
    "procedure": [
      "Extract denial from logcat: grep -i avc logcat.txt",
      "Use audit2allow to generate policy",
      "Review generated policy before application",
      "Apply policy with least privilege principle"
    ]
  },
  "root_causes": [
    {
      "cause": "Process lacks required SELinux permission",
      "confidence": 0.95,
      "frequency": "HIGH",
      "fix": {
        "action": "Add required allow rule to sepolicy",
        "template": "allow domain target_type:target_class permission;",
        "warning": "Never use permissive mode in production. Always add specific allow rules."
      }
    }
  ]
}
```

### Category 4: Dependency Resolution Failures

#### Pattern: Missing Proprietary Blobs

```json
{
  "id": "missing_blobs_001",
  "error_pattern": "error: required blob .* not found",
  "indicators": [
    "missing *.so library",
    "undefined reference from proprietary binary"
  ],
  "root_causes": [
    {
      "cause": "Vendor directory not synced",
      "confidence": 0.88,
      "frequency": "HIGH",
      "fix": {
        "action": "Verify vendor tree is included in manifest",
        "check": "grep -n 'vendor' .repo/manifests/default.xml"
      }
    },
    {
      "cause": "Device-specific blobs need extraction",
      "confidence": 0.70,
      "frequency": "MEDIUM",
      "fix": {
        "action": "Extract blobs from device using extract-files.sh",
        "warning": "Requires physical device or ROM dump"
      }
    }
  ]
}
```

### Category 5: VINTF (Vendor Interface) Failures

#### Pattern: VINTF Incompatibility

```json
{
  "id": "vintf_mismatch_001",
  "error_pattern": "VINTF mismatch",
  "indicators": [
    "HAL version mismatch",
    "interface not found in manifest"
  ],
  "root_causes": [
    {
      "cause": "Device manifest.xml outdated",
      "confidence": 0.80,
      "frequency": "HIGH",
      "fix": {
        "action": "Update device manifest.xml to match ROM",
        "location": "device/*/manifest.xml",
        "reference": "Compare with ROM base manifest"
      }
    }
  ]
}
```

### Category 6: Dynamic Partition Failures

#### Pattern: Dynamic Partition Configuration Error

```json
{
  "id": "dyn_partition_001",
  "error_pattern": "dynamic partition error",
  "indicators": [
    "super partition too small",
    "partition size mismatch"
  ],
  "root_causes": [
    {
      "cause": "Partition size definition mismatch",
      "confidence": 0.85,
      "frequency": "MEDIUM",
      "fix": {
        "action": "Verify partition sizes in BoardConfig.mk",
        "variables": [
          "BOARD_SUPER_PARTITION_SIZE",
          "BOARD_DYNAMIC_PARTITION_PARTITION_LIST"
        ]
      }
    }
  ]
}
```

### Category 7: APEX Conflicts

#### Pattern: APEX Module Conflict

```json
{
  "id": "apex_conflict_001",
  "error_pattern": "APEX conflict",
  "indicators": [
    "duplicate APEX module",
    "APEX version mismatch"
  ],
  "root_causes": [
    {
      "cause": "Multiple APEX modules with same name",
      "confidence": 0.90,
      "frequency": "MEDIUM",
      "fix": {
        "action": "Remove duplicate APEX from device tree",
        "verification": "find . -name '*.apex' | sort | uniq -d"
      }
    }
  ]
}
```

## Intelligent Diagnostics

### Error Correlation Algorithm

```python
def correlate_error(error_log: str, build_context: BuildContext) -> List[ErrorMatch]:
    """
    Correlates build errors against known patterns using:
    1. Regex pattern matching
    2. Semantic similarity (TF-IDF)
    3. Context analysis (build system, platform, version)
    """
    matches = []
    
    for pattern in error_database:
        # Exact pattern match
        if re.search(pattern['indicators'], error_log):
            matches.append({
                'pattern_id': pattern['id'],
                'confidence': 0.95,
                'root_causes': pattern['root_causes']
            })
        
        # Semantic match
        similarity = semantic_similarity(error_log, pattern['description'])
        if similarity > 0.75:
            matches.append({
                'pattern_id': pattern['id'],
                'confidence': similarity,
                'root_causes': pattern['root_causes']
            })
    
    return sorted(matches, key=lambda x: x['confidence'], reverse=True)
```

## Community Knowledge Integration

### Error Reporting

```json
{
  "error_report": {
    "id": "uuid",
    "build_log_hash": "sha256",
    "error_pattern": "...",
    "resolved": true,
    "resolution": "...",
    "timestamp": "2026-06-14T...",
    "platform": "android",
    "rom_base": "lineage",
    "device": "raphael",
    "voting": {
      "helpful_count": 42,
      "unhelpful_count": 2
    }
  }
}
```

## AI Assistant Integration

The Error Intelligence System integrates with GPT-4 for:

1. **Explanation Generation**: "Why did this build fail?"
2. **Fix Recommendation**: "How do I fix this?"
3. **Alternative Suggestions**: "Are there other approaches?"
4. **Learning from Community**: "How did others solve this?"

### Confidence Scoring

```
Final Confidence = Σ(source_confidence × source_weight)

Sources:
- Known pattern match (weight: 0.40)
- Community reports (weight: 0.30)
- AI analysis (weight: 0.20)
- User feedback (weight: 0.10)
```
