# Pattern Detection Bugs and Accuracy Improvements

## Executive Summary
Found **10 critical bugs** affecting pattern detection accuracy in the Marqo Fashion SigLIP integration.

---

## 🔴 CRITICAL BUGS

### Bug #1: Evidence Normalization Discontinuity
**Location**: Line ~647 in `detectMultiplePatterns()`

**Current Code**:
```php
$normalized_evidence = $match_count > 100
  ? $evidence / sqrt($match_count)
  : $evidence / max($match_count, 10);

$confidence = min($normalized_evidence / 2.0, 1.0);
```

**Problem**:
- Sharp discontinuity at 100 matches causes unstable scoring
- Division by 2.0 is arbitrary
- At 99 matches: evidence/10/2 = evidence/20
- At 400 matches: evidence/20/2 = evidence/40
- Patterns can disappear when match count increases

**Fix**:
```php
// Use smooth logarithmic scaling across all match counts
$scale_factor = max(1, log10($match_count) * 3);
$normalized_evidence = $evidence / $scale_factor;
$confidence = min($normalized_evidence, 1.0);

// Results:
// 10 matches: evidence / 3.0
// 100 matches: evidence / 6.0
// 1000 matches: evidence / 9.0
```

**Impact**: 🔴 High - Causes inconsistent pattern detection

---

### Bug #2: Evidence Capping Too Aggressive
**Location**: Line ~606 in `detectMultiplePatterns()`

**Current Code**:
```php
if ($match_freq < ($total_matches * 0.10) && $match_freq < 5) {
  $cap = $evidence * 0.5; // Reduce by 50%
  $pattern_hints[$pattern_id] = $cap;
}
```

**Problem**:
- 50% reduction is arbitrary and too harsh
- Punishes legitimate subtle patterns (e.g., small embroidered details)
- Uses PRIMARY indicators only for counting but PRIMARY+SECONDARY for evidence
- Can cause real patterns to drop below detection threshold

**Fix**:
```php
// More nuanced capping based on match frequency
$min_match_threshold = max(3, $total_matches * 0.05); // At least 5% or 3 matches

if ($match_freq < $min_match_threshold) {
  // Gentle scaling instead of harsh cap
  $frequency_ratio = $match_freq / $min_match_threshold;
  $cap = $evidence * (0.7 + 0.3 * $frequency_ratio); // 70-100% of evidence

  $logger->info('📉 Scaling @pattern evidence: @matches matches (scaled to @new from @old)', [
    '@pattern' => $pattern_id,
    '@matches' => $match_freq,
    '@old' => round($evidence, 2),
    '@new' => round($cap, 2)
  ]);

  $pattern_hints[$pattern_id] = $cap;
}
```

**Impact**: 🔴 High - Causes false negatives for subtle patterns

---

### Bug #3: Polka Dot Boost Multiplication Error
**Location**: Line ~1020-1030 in `extractPurePatternHints()`

**Current Code**:
```php
if (in_array($pattern_id, ['polka_regular', 'polka_micro', 'polka_vintage'])) {
  // Boost ONLY if "polka" appears in this specific match
  $pattern_confidence = $confidence * 2.5; // Applied PER MATCH
}

// Later used in evidence calculation
$evidence_score += $pattern_confidence * $config['pattern_weight'];
```

**Problem**:
- Boost applied to EACH match individually
- With 10 polka matches: effectively 25x boost (not 2.5x)
- Causes polka patterns to dominate even with weak evidence
- Exponential growth instead of linear boost

**Fix**:
```php
// Apply boost AFTER aggregation, not per-match
protected function extractPurePatternHints($text, &$pattern_hints, $confidence) {
  // ... existing code ...

  if ($evidence_score > 0) {
    $pattern_hints[$pattern_id] = ($pattern_hints[$pattern_id] ?? 0) + $evidence_score;
  }
}

// NEW: Apply polka boost once after all matches processed
protected function applyPatternBoosts(&$pattern_hints, $logger) {
  $polka_patterns = ['polka_regular', 'polka_micro', 'polka_vintage'];

  foreach ($polka_patterns as $polka_id) {
    if (isset($pattern_hints[$polka_id])) {
      $original = $pattern_hints[$polka_id];
      $pattern_hints[$polka_id] *= 1.5; // 50% boost applied once

      $logger->info('🎯 Polka boost: @pattern from @old to @new', [
        '@pattern' => $polka_id,
        '@old' => round($original, 2),
        '@new' => round($pattern_hints[$polka_id], 2)
      ]);
    }
  }
}

// Call in detectMultiplePatterns() after extracting all hints:
$this->applyPatternBoosts($pattern_hints, $logger);
```

**Impact**: 🔴 Critical - Causes false positives for polka dots

---

### Bug #4: Conflict Resolution Arbitrary Threshold
**Location**: Line ~555 in `resolvePatternConflicts()`

**Current Code**:
```php
// Only remove polka if stripes have 3x more evidence
if ($stripe_evidence > ($polka_evidence * 3)) {
  foreach ($polka_patterns as $polka_id) {
    unset($pattern_hints[$polka_id]);
  }
}
```

**Problem**:
- 3x multiplier is arbitrary with no statistical basis
- Doesn't consider that garments CAN have both patterns (polka dot with striped trim)
- Binary decision (remove all polka) is too aggressive
- Only checks stripes, ignores checks

**Fix**:
```php
protected function resolvePatternConflicts($pattern_hints, $matches, $logger) {
  if (empty($pattern_hints)) {
    return $pattern_hints;
  }

  // Define mutually exclusive patterns with confidence levels
  $conflicts = [
    'spotted_vs_linear' => [
      'spotted' => ['polka_regular', 'polka_micro', 'polka_vintage'],
      'linear' => [
        'stripe_horizontal', 'stripe_vertical', 'stripe_pinstripe', 'stripe_generic',
        'check_gingham', 'check_windowpane', 'check_tartan', 'check_buffalo'
      ]
    ]
  ];

  foreach ($conflicts as $conflict_name => $groups) {
    $spotted_evidence = 0;
    $linear_evidence = 0;

    foreach ($groups['spotted'] as $pattern) {
      $spotted_evidence += $pattern_hints[$pattern] ?? 0;
    }

    foreach ($groups['linear'] as $pattern) {
      $linear_evidence += $pattern_hints[$pattern] ?? 0;
    }

    // Only resolve if evidence difference is VERY large (5x)
    // AND check for explicit pattern mentions to prevent false conflicts
    if ($linear_evidence > ($spotted_evidence * 5)) {
      $has_explicit_spotted = $this->hasExplicitPatternMention($matches, $groups['spotted']);

      if (!$has_explicit_spotted) {
        $logger->info('🚫 Removing spotted patterns - linear evidence much stronger (@linear vs @spotted)', [
          '@linear' => round($linear_evidence, 2),
          '@spotted' => round($spotted_evidence, 2)
        ]);

        foreach ($groups['spotted'] as $pattern) {
          unset($pattern_hints[$pattern]);
        }
      }
    } elseif ($spotted_evidence > ($linear_evidence * 5)) {
      $has_explicit_linear = $this->hasExplicitPatternMention($matches, $groups['linear']);

      if (!$has_explicit_linear) {
        $logger->info('🚫 Removing linear patterns - spotted evidence much stronger (@spotted vs @linear)', [
          '@spotted' => round($spotted_evidence, 2),
          '@linear' => round($linear_evidence, 2)
        ]);

        foreach ($groups['linear'] as $pattern) {
          unset($pattern_hints[$pattern]);
        }
      }
    }
  }

  return $pattern_hints;
}

// NEW: Check if pattern is explicitly mentioned (not just inferred)
protected function hasExplicitPatternMention($matches, $pattern_ids) {
  foreach ($matches as $match) {
    $text = strtolower($match['description'] . ' ' . $match['product_name']);

    foreach ($pattern_ids as $pattern_id) {
      $config = $this->enhancedPatternConfig[$pattern_id] ?? null;
      if ($config) {
        foreach ($config['primary_indicators'] as $indicator) {
          if (strpos($text, $indicator) !== false) {
            return true;
          }
        }
      }
    }
  }

  return false;
}
```

**Impact**: 🟠 Medium - Can cause incorrect pattern removal

---

### Bug #5: Evidence Difference Hard-Coded Threshold
**Location**: Line ~663 in `detectMultiplePatterns()`

**Current Code**:
```php
$evidence_diff = $max_evidence - $pattern['evidence_strength'];
if (count($filtered_patterns) > 0 && $evidence_diff > 5.0) {
  continue; // Skip pattern
}
```

**Problem**:
- Hard-coded "5.0" doesn't scale with evidence magnitude
- If max_evidence is 50, a 5-point difference is only 10%
- If max_evidence is 8, a 5-point difference is 62.5%
- Should use percentage-based threshold

**Fix**:
```php
$evidence_diff = $max_evidence - $pattern['evidence_strength'];
$evidence_ratio = $max_evidence > 0 ? ($pattern['evidence_strength'] / $max_evidence) : 0;

// Use percentage-based threshold: pattern must have at least 40% of top pattern's evidence
if (count($filtered_patterns) > 0 && $evidence_ratio < 0.40) {
  $logger->info('🚫 Skipping @pattern - only @pct% of top pattern evidence (@evidence vs @top)', [
    '@pattern' => $pattern['subcategory'],
    '@pct' => round($evidence_ratio * 100, 1),
    '@evidence' => round($pattern['evidence_strength'], 2),
    '@top' => round($max_evidence, 2)
  ]);
  continue;
}
```

**Impact**: 🟠 Medium - Affects multi-pattern detection

---

### Bug #6: Check Pattern Detection Too Permissive
**Location**: Lines ~214-242 (check_windowpane and check_gingham configs)

**Current Code**:
```php
'check_windowpane' => [
  'primary_indicators' => ['windowpane check', 'window pane pattern', ...],
  'secondary_indicators' => ['large grid', 'open check', 'box check', 'square grid'],
  'requires_explicit_mention' => false,  // ❌ Allows secondary-only matches
  'confidence_threshold' => 0.55,  // ❌ Very low threshold
```

**Problem**:
- Can match on vague terms like "square grid" or "box pattern"
- False positives for geometric patterns that aren't checks
- Windowpane is a specific pattern type requiring explicit mention

**Fix**:
```php
'check_windowpane' => [
  'primary_indicators' => [
    'windowpane check',
    'windowpane',
    'window pane pattern',
    'window pane check',
    'windowpane pattern'
  ],
  'secondary_indicators' => [
    'large grid check',  // Added "check" qualifier
    'open check pattern',
    'large square check',
    'oversized check'
  ],
  'negative_indicators' => [
    'solid only', 'plain only', 'no texture', 'textureless',
    'polka', 'dot', 'floral', 'geometric', 'abstract'
  ],
  'confidence_threshold' => 0.65,  // ✅ Raised from 0.55
  'pattern_weight' => 1.3,
  'requires_explicit_mention' => true,  // ✅ Changed to true
  'category' => 'Check',
  'subcategory' => 'Windowpane'
],

'check_gingham' => [
  'primary_indicators' => [
    'gingham',
    'gingham check',
    'gingham pattern',
    'gingham print'
  ],
  'secondary_indicators' => [
    'small check pattern',  // More specific
    'tiny check pattern',
    'micro check pattern',
    'bistro check'  // Classic gingham style
  ],
  'negative_indicators' => [
    'solid only', 'plain only', 'no texture', 'textureless',
    'polka', 'dot', 'floral', 'large check', 'windowpane'
  ],
  'confidence_threshold' => 0.65,  // ✅ Raised from 0.55
  'pattern_weight' => 1.3,
  'requires_explicit_mention' => true,  // ✅ Changed to true
  'category' => 'Check',
  'subcategory' => 'Gingham'
],
```

**Impact**: 🟠 Medium - Reduces false positives for check patterns

---

### Bug #7: Pattern Match Count Mismatch
**Location**: Line ~591-604 in `detectMultiplePatterns()`

**Current Code**:
```php
// Counts only PRIMARY indicators
$pattern_match_counts = [];
foreach ($matches as $match) {
  $combined_text = strtolower($match['description'] . ' ' . $match['product_name']);
  foreach ($this->enhancedPatternConfig as $pattern_id => $config) {
    foreach ($config['primary_indicators'] as $indicator) {  // ❌ Only primary
      if (strpos($combined_text, $indicator) !== false) {
        $pattern_match_counts[$pattern_id] = ($pattern_match_counts[$pattern_id] ?? 0) + 1;
      }
    }
  }
}

// But evidence uses PRIMARY + SECONDARY
// in extractPurePatternHints()
```

**Problem**:
- Match frequency count uses only primary indicators
- Evidence calculation uses primary + secondary indicators
- Creates mismatch: pattern might have high evidence from secondary indicators but low match count
- Causes improper evidence capping

**Fix**:
```php
// Count both primary AND secondary matches to align with evidence calculation
$pattern_match_counts = [];
foreach ($matches as $match) {
  $combined_text = strtolower($match['description'] . ' ' . $match['product_name']);

  foreach ($this->enhancedPatternConfig as $pattern_id => $config) {
    $found_in_match = false;

    // Check primary indicators
    foreach ($config['primary_indicators'] as $indicator) {
      if ($this->hasKeywordWithBoundaries($combined_text, $indicator)) {
        $found_in_match = true;
        break;
      }
    }

    // Also check secondary indicators if not requiring explicit mention
    if (!$found_in_match && !$config['requires_explicit_mention']) {
      foreach ($config['secondary_indicators'] as $indicator) {
        if ($this->hasKeywordWithBoundaries($combined_text, $indicator)) {
          $found_in_match = true;
          break;
        }
      }
    }

    if ($found_in_match) {
      $pattern_match_counts[$pattern_id] = ($pattern_match_counts[$pattern_id] ?? 0) + 1;
    }
  }
}
```

**Impact**: 🟡 Low - But improves consistency

---

### Bug #8: Polka Secondary Weight Contradiction
**Location**: Line ~1042-1045 in `extractPurePatternHints()`

**Current Code**:
```php
// Polka gets 2.5x boost per match (Bug #3)
$pattern_confidence = $confidence * 2.5;

// But secondary indicators are heavily penalized
$secondary_weight = 0.5;
if (strpos($pattern_id, 'polka') !== false) {
  $secondary_weight = 0.15; // ❌ Only 15% weight
}
```

**Problem**:
- Contradictory logic: boost primary but kill secondary
- Makes polka detection via secondary indicators nearly impossible
- Even with 10 secondary mentions: 10 * 0.15 = 1.5 evidence (very low)
- Conflicts with the "boost" strategy

**Fix**:
```php
// After applying the Fix from Bug #3 (boost after aggregation),
// restore reasonable secondary weight
$secondary_weight = 0.5;

// Remove polka-specific penalty since we're fixing the boost logic
// if (strpos($pattern_id, 'polka') !== false) {
//   $secondary_weight = 0.15; // ❌ REMOVED
// }

// All patterns use standard secondary weight
foreach ($config['secondary_indicators'] as $indicator) {
  if ($this->hasKeywordWithBoundaries($text, $indicator)) {
    $evidence_score += $confidence * $config['pattern_weight'] * $secondary_weight;
    $matched_indicators[] = $indicator . '(secondary)';
  }
}
```

**Impact**: 🟡 Low - But improves polka detection from secondary indicators

---

### Bug #9: Same-Group Mutual Exclusion Logic Error
**Location**: Line ~716-727 in `detectMultiplePatterns()`

**Current Code**:
```php
// Check if BOTH patterns are in the same group - then allow
$same_group = false;
foreach ($mutually_exclusive as $group_name => $groups) {
  foreach ($groups as $group_name_inner => $group_patterns) {
    if (in_array($pattern_id, $group_patterns) &&
        in_array($selected['pattern_id'], $group_patterns)) {
      $same_group = true;
      break 2;
    }
  }
}

if ($same_group) {
  continue; // Skip conflict check
}
```

**Problem**:
- Logic allows multiple patterns from SAME sub-group (e.g., polka_regular + polka_micro)
- Should prevent this: you can't have both regular AND micro polka dots
- The intent was to allow patterns from DIFFERENT category groups

**Fix**:
```php
// Check if patterns are in mutually exclusive groups
$is_conflicting = false;

foreach ($mutually_exclusive as $conflict_rule => $groups) {
  $pattern_group = null;
  $selected_group = null;

  // Find which group each pattern belongs to
  foreach ($groups as $group_name => $group_patterns) {
    if (in_array($pattern_id, $group_patterns)) {
      $pattern_group = $group_name;
    }
    if (in_array($selected['pattern_id'], $group_patterns)) {
      $selected_group = $group_name;
    }
  }

  // Conflict if:
  // 1. Both in same sub-group (e.g., both are polka) - shouldn't both appear
  // 2. Both in different sub-groups of same conflict (e.g., polka vs stripe)
  if ($pattern_group && $selected_group) {
    if ($pattern_group === $selected_group) {
      // Same sub-group: keep only the one with higher evidence
      if ($pattern['evidence_strength'] < $selected['evidence_strength']) {
        $is_conflicting = true;
        $logger->info('🚫 Excluding @pattern - same group as @selected with lower evidence', [
          '@pattern' => $pattern['subcategory'],
          '@selected' => $selected['subcategory']
        ]);
      }
    } elseif ($pattern_group !== $selected_group) {
      // Different sub-groups in same conflict (e.g., spotted vs linear)
      $is_conflicting = true;
      $logger->info('🚫 Excluding @pattern - conflicts with @selected (@p_group vs @s_group)', [
        '@pattern' => $pattern['subcategory'],
        '@selected' => $selected['subcategory'],
        '@p_group' => $pattern_group,
        '@s_group' => $selected_group
      ]);
    }

    break;
  }
}

if ($is_conflicting) {
  continue;
}
```

**Impact**: 🟡 Low - But prevents duplicate pattern types

---

### Bug #10: Scale/Density Indicator Ambiguity
**Location**: Line ~872 in `analyzePatternScaleAndDensity()`

**Current Code**:
```php
$scale_indicators = ['micro', 'tiny', 'small', 'medium-sized', 'large', 'oversized', 'big'];
$density_indicators = ['sparse', 'scattered', 'moderately dense', 'dense', 'busy', 'packed'];
```

**Problem**:
- Comment says "removed 'medium' overlap" but "medium-sized" vs "moderately dense" still share "medium" keyword
- Text like "medium pattern" could match both
- The `hasKeywordWithBoundaries()` would match "medium" in both

**Fix**:
```php
// Use more distinct terms
$scale_indicators = [
  'micro-scale',
  'tiny',
  'small-scale',
  'medium-sized',  // Kept specific
  'large-scale',
  'oversized',
  'large print',
  'small print'
];

$density_indicators = [
  'sparse',
  'scattered',
  'loosely spaced',
  'moderately dense',  // Kept specific
  'densely packed',
  'tightly spaced',
  'busy',
  'crowded pattern'
];

// Better matching logic
foreach ($scale_indicators as $indicator) {
  // For compound terms like "medium-sized", match the full term
  if ($this->hasKeywordWithBoundaries($text, $indicator)) {
    $scale_hints[$indicator] = ($scale_hints[$indicator] ?? 0) + 1;
  }
}
```

**Impact**: 🟢 Low - Minor improvement in scale/density classification

---

## 🎯 RECOMMENDED IMPROVEMENTS (Beyond Bug Fixes)

### Improvement #1: Add Pattern Compatibility Matrix
```php
protected $patternCompatibility = [
  'stripe_*' => ['floral_*' => 0.8, 'polka_*' => 0.3, 'check_*' => 0.2],
  'floral_*' => ['stripe_*' => 0.8, 'polka_*' => 0.6, 'check_*' => 0.5],
  'polka_*' => ['floral_*' => 0.6, 'stripe_*' => 0.3, 'check_*' => 0.1],
  'check_*' => ['floral_*' => 0.5, 'stripe_*' => 0.2, 'polka_*' => 0.1],
];

// Use in multi-pattern validation
protected function getPatternsCompatibilityScore($pattern1, $pattern2) {
  // Implementation to check if patterns can coexist
}
```

### Improvement #2: Add Confidence Calibration
```php
// Calibrate confidence scores based on historical accuracy
protected function calibrateConfidence($raw_confidence, $pattern_id) {
  $calibration_factors = [
    'stripe_pinstripe' => 0.95,  // High precision pattern
    'polka_regular' => 0.85,     // More false positives historically
    'check_windowpane' => 0.90,
    // ... other patterns
  ];

  $factor = $calibration_factors[$pattern_id] ?? 1.0;
  return $raw_confidence * $factor;
}
```

### Improvement #3: Add Pattern Validation
```php
protected function validatePattern($pattern_id, $matches, $logger) {
  // Check if pattern makes sense given other attributes
  // E.g., "silk pinstripe" is common, "denim pinstripe" is rare

  $fabric = $this->detectFabric($matches);
  $color_count = $this->countColors($matches);

  // Validation rules
  if ($pattern_id === 'stripe_pinstripe' && $fabric === 'denim') {
    return 0.6; // Lower confidence
  }

  if (strpos($pattern_id, 'polka') !== false && $color_count < 2) {
    return 0.7; // Polka dots usually have 2+ colors
  }

  return 1.0; // No issues
}
```

---

## 📊 SUMMARY

| Bug | Severity | Impact on Accuracy | Fix Complexity |
|-----|----------|-------------------|----------------|
| #1: Normalization Discontinuity | 🔴 Critical | High false negatives | Easy |
| #2: Evidence Capping | 🔴 Critical | High false negatives | Easy |
| #3: Polka Boost Multiplication | 🔴 Critical | High false positives | Medium |
| #4: Conflict Resolution | 🟠 Medium | Medium false removals | Medium |
| #5: Evidence Difference Threshold | 🟠 Medium | Medium multi-pattern issues | Easy |
| #6: Check Pattern Detection | 🟠 Medium | Medium false positives | Easy |
| #7: Match Count Mismatch | 🟡 Low | Low inconsistency | Easy |
| #8: Polka Secondary Weight | 🟡 Low | Low detection issues | Easy |
| #9: Same-Group Logic | 🟡 Low | Low duplicate patterns | Medium |
| #10: Scale/Density Overlap | 🟢 Low | Minimal | Easy |

**Total Issues**: 10 bugs identified
**Estimated Accuracy Improvement**: 15-25% reduction in false positives/negatives

---

## 🚀 IMPLEMENTATION PRIORITY

1. **Phase 1 (Critical)**: Fix bugs #1, #2, #3
2. **Phase 2 (Important)**: Fix bugs #4, #5, #6
3. **Phase 3 (Nice-to-have)**: Fix bugs #7, #8, #9, #10
4. **Phase 4 (Enhancement)**: Implement suggested improvements

---

## 🧪 TESTING RECOMMENDATIONS

1. **Unit Tests**: Test each pattern detection independently
2. **Integration Tests**: Test multi-pattern combinations
3. **Regression Tests**: Use known good/bad examples
4. **A/B Testing**: Compare old vs new detection on sample dataset
5. **Performance Tests**: Ensure fixes don't slow down processing

---

## 📝 NOTES

- All line numbers are approximate based on the provided code
- Some bugs interact with each other (e.g., Bug #3 and #8)
- Fix priorities are based on impact to accuracy
- Consider adding logging for pattern detection decisions to aid debugging

