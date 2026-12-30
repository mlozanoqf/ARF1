```{=html}
<div id="exam-calculator" class="grade-calculator" role="region" aria-label="Partial exam calculator" hidden>
  <div class="exam-heading d-flex align-items-center flex-wrap gap-2">
    <strong class="me-auto"><i class="bi bi-calculator me-1" aria-hidden="true"></i> Partial exam calculator</strong>
    <button type="button" class="exam-example">Use example</button>
    <button type="button" class="exam-clear" title="Clear this exam" aria-label="Clear this exam">
      <i class="bi bi-arrow-counterclockwise" aria-hidden="true"></i>
    </button>
  </div>
  <div class="exam-body">
    <div class="exam-inputs">
      <div class="exam-fields">
        <label>Written component (20%)
          <input type="number" min="0" max="100" step="any" inputmode="decimal" autocomplete="off" placeholder="0–100" name="written" required>
        </label>
        <label>Oral component (80%)
          <input type="number" min="0" max="100" step="any" inputmode="decimal" autocomplete="off" placeholder="0–100" name="oral" required>
        </label>
      </div>
      <label class="exam-entry"><span>Coevaluation average (<i>C</i>)</span>
        <input type="number" min="0" max="100" step="any" inputmode="decimal" autocomplete="off" placeholder="No ratings" name="ratings">
      </label>
      <label class="exam-entry"><span>Individual deductions</span>
        <input type="number" max="0" step="any" inputmode="decimal" autocomplete="off" placeholder="0" name="deductions">
      </label>
      <label class="exam-entry"><span>Total bonus points</span>
        <input type="number" min="0" step="any" inputmode="decimal" autocomplete="off" placeholder="0" name="bonus">
      </label>
      <div class="exam-error" role="alert"></div>
    </div>
    <dl class="exam-results mb-0" aria-live="polite" aria-atomic="true">
      <dt>Starting mark (<i>G</i>)<small data-detail="start"></small></dt><dd data-mark="start"></dd>
      <dt>Coevaluation adjustment<small data-detail="adjustment"></small></dt><dd data-mark="adjustment"></dd>
      <dt>After coevaluation (<i>I</i>)</dt><dd data-mark="adjusted"></dd>
      <dt>Individual deductions</dt><dd data-mark="deductions"></dd>
      <dt>Total bonus points</dt><dd data-mark="bonus"></dd>
      <dt class="exam-total">Exam mark</dt><dd class="exam-total" data-mark="mark"></dd>
      <dt>Reported to Registrar</dt><dd data-mark="reported"></dd>
    </dl>
  </div>
</div>
```
