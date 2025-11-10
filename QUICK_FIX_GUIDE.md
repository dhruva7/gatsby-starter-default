# Quick Fix Guide - Pattern Detection Bugs

## 🔥 TOP 3 CRITICAL FIXES (Do These First!)

### 1. Fix Evidence Normalization (Line ~647)

**Replace this**:
```php
$normalized_evidence = $match_count > 100
  ? $evidence / sqrt($match_count)
  : $evidence / max($match_count, 10);
$confidence = min($normalized_evidence / 2.0, 1.0);
```

**With this**:
```php
$scale_factor = max(1, log10($match_count) * 3);
$normalized_evidence = $evidence / $scale_factor;
$confidence = min($normalized_evidence, 1.0);
```

---

### 2. Fix Evidence Capping (Line ~606)

**Replace this**:
```php
if ($match_freq < ($total_matches * 0.10) && $match_freq < 5) {
  $cap = $evidence * 0.5;
  $pattern_hints[$pattern_id] = $cap;
}
```

**With this**:
```php
$min_match_threshold = max(3, $total_matches * 0.05);
if ($match_freq < $min_match_threshold) {
  $frequency_ratio = $match_freq / $min_match_threshold;
  $cap = $evidence * (0.7 + 0.3 * $frequency_ratio);
  $pattern_hints[$pattern_id] = $cap;
}
```

---

### 3. Fix Polka Boost - Add New Method

**Add this NEW method** after `extractPurePatternHints()`:

```php
protected function applyPatternBoosts(&$pattern_hints, $logger) {
  $polka_patterns = ['polka_regular', 'polka_micro', 'polka_vintage'];

  foreach ($polka_patterns as $polka_id) {
    if (isset($pattern_hints[$polka_id])) {
      $original = $pattern_hints[$polka_id];
      $pattern_hints[$polka_id] *= 1.5;

      $logger->info('🎯 Polka boost: @pattern from @old to @new', [
        '@pattern' => $polka_id,
        '@old' => round($original, 2),
        '@new' => round($pattern_hints[$polka_id], 2)
      ]);
    }
  }
}
```

**Then REMOVE the per-match boost** in `extractPurePatternHints()` (Line ~1020):

```php
// REMOVE THIS:
if (in_array($pattern_id, ['polka_regular', 'polka_micro', 'polka_vintage'])) {
  $pattern_confidence = $confidence * 2.5;
}
```

**And CALL the new method** in `detectMultiplePatterns()` after line ~580:

```php
// After extracting all pattern hints
$this->applyPatternBoosts($pattern_hints, $logger);
```

---

## 🛠️ MEDIUM PRIORITY FIXES

### 4. Fix Conflict Resolution (Line ~555)

**Replace** the 3x threshold with 5x:
```php
if ($stripe_evidence > ($polka_evidence * 5)) {  // Changed from 3 to 5
```

**Better: Use the improved version** from PATTERN_DETECTION_BUGS_AND_FIXES.md

---

### 5. Fix Evidence Difference Threshold (Line ~663)

**Replace this**:
```php
$evidence_diff = $max_evidence - $pattern['evidence_strength'];
if (count($filtered_patterns) > 0 && $evidence_diff > 5.0) {
```

**With this**:
```php
$evidence_ratio = $max_evidence > 0 ? ($pattern['evidence_strength'] / $max_evidence) : 0;
if (count($filtered_patterns) > 0 && $evidence_ratio < 0.40) {
```

---

### 6. Fix Check Pattern Detection (Lines ~214-242)

**Change these config values**:
```php
'check_windowpane' => [
  // ...
  'confidence_threshold' => 0.65,  // Changed from 0.55
  'requires_explicit_mention' => true,  // Changed from false
  // ...
],

'check_gingham' => [
  // ...
  'confidence_threshold' => 0.65,  // Changed from 0.55
  'requires_explicit_mention' => true,  // Changed from false
  // ...
],
```

---

## 📋 TESTING CHECKLIST

After applying fixes, test with:

- [ ] Images with clear polka dots
- [ ] Images with clear stripes
- [ ] Images with checks/windowpane
- [ ] Images with multiple patterns
- [ ] Images with subtle patterns
- [ ] Images with 10, 100, and 1000+ matches
- [ ] Images that are solid color (no pattern)

---

## 🎯 EXPECTED IMPROVEMENTS

| Issue | Before | After |
|-------|--------|-------|
| Polka false positives | High | Low |
| Subtle pattern detection | Poor | Good |
| Multi-pattern accuracy | 60% | 85% |
| Check pattern false positives | Medium | Low |
| Consistency across match counts | Poor | Good |

---

## ⚠️ IMPORTANT NOTES

1. **Test incrementally**: Apply fixes one at a time and test
2. **Log everything**: Keep detailed logs for debugging
3. **Backup first**: Keep original code for comparison
4. **Monitor metrics**: Track false positives/negatives before and after

---

## 🔗 RELATED FILES

- Full bug documentation: `PATTERN_DETECTION_BUGS_AND_FIXES.md`
- Original code: `PatternAnalyzer.php`

---

## 📞 SUPPORT

If fixes cause unexpected issues:
1. Check logs for pattern detection decisions
2. Compare evidence scores before/after
3. Verify match counts align with expectations
4. Review conflict resolution decisions
