```{=html}
<div id="final-grade-calculator" class="grade-calculator" role="region" aria-label="Final grade calculator" hidden>
  <div class="exam-heading d-flex align-items-center flex-wrap gap-2">
    <strong class="me-auto"><i class="bi bi-calculator me-1" aria-hidden="true"></i> Final grade calculator</strong>
    <button type="button" class="exam-example">Use example</button>
    <button type="button" class="exam-clear" title="Clear all marks" aria-label="Clear all marks">
      <i class="bi bi-arrow-counterclockwise" aria-hidden="true"></i>
    </button>
  </div>
  <div class="exam-body">
    <div class="exam-inputs">
      <div class="exam-fields">
        <label><span>Partial exam 1 (E<sub>1</sub>)</span>
          <input type="number" min="0" step="any" inputmode="decimal" autocomplete="off" name="first" required>
        </label>
        <label><span>Partial exam 2 (E<sub>2</sub>)</span>
          <input type="number" min="0" step="any" inputmode="decimal" autocomplete="off" name="second" required>
        </label>
      </div>
      <label class="exam-entry">Individual activities average
        <input type="number" min="0" max="100" step="any" inputmode="decimal" autocomplete="off" placeholder="0–100" name="activities" required>
      </label>
      <label class="exam-entry"><span>Final exam (E<sub>F</sub>)</span>
        <input type="number" min="0" step="any" inputmode="decimal" autocomplete="off" name="final" required>
      </label>
      <div class="exam-error" role="alert"></div>
    </div>
    <dl class="exam-results mb-0" aria-live="polite" aria-atomic="true">
      <dt>Higher mark (70%)<small data-detail="higher"></small></dt><dd data-mark="higher"></dd>
      <dt>Lower mark (30%)<small data-detail="lower"></small></dt><dd data-mark="lower"></dd>
      <dt class="exam-subtotal">Weighted partial-exam average</dt><dd class="exam-subtotal" data-mark="average"></dd>
      <dt>Partial exams (60%)</dt><dd data-mark="partials"></dd>
      <dt>Individual activities (20%)</dt><dd data-mark="activities"></dd>
      <dt>Final exam (20%)</dt><dd data-mark="final"></dd>
      <dt class="exam-total">Final grade</dt><dd class="exam-total" data-mark="mark"></dd>
      <dt>Reported to Registrar</dt><dd data-mark="reported"></dd>
    </dl>
  </div>
</div>
```
