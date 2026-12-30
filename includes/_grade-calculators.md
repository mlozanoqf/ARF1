```{=html}
<script>
(function () {
  const number = new Intl.NumberFormat("en-US", { maximumFractionDigits: 2 }).format;

  function partialExam({ written, oral, ratings, deductions = 0, bonus = 0 }) {
    const start = (written + 4 * oral) / 5;
    if (!Number.isFinite(start)) return {};

    // A blank average skips this adjustment. Zero is a rating, not a blank.
    let adjustment = 0;
    let explanation = "No ratings received. Adjustment skipped.";
    if (ratings !== undefined) {
      if (ratings >= start) {
        explanation = number(ratings) + " ≥ " + number(start) + ". No deduction.";
      } else {
        const rate = 100 - ratings;
        adjustment = -(start - ratings) * (rate / 100);
        explanation = number(rate) + "% × (" + number(start) + " − " + number(ratings) + ")";
      }
    }
    const adjusted = start + adjustment;
    const mark = Math.max(0, adjusted + deductions + bonus);
    return {
      start, adjustment, adjusted, deductions, bonus, mark,
      details: {
        start: "20% × " + number(written) + " + 80% × " + number(oral),
        adjustment: explanation
      }
    };
  }

  function finalGrade({ first, second, activities, final }) {
    // These marks already include individual adjustments. Only the reported grade is capped.
    const high = Math.max(first, second);
    const low = Math.min(first, second);
    const average = (7 * high + 3 * low) / 10;
    const partials = average * 0.6;
    const details = {};
    if (Number.isFinite(average)) {
      details.higher = (first >= second ? "E₁" : "E₂") + ": " + number(high) + " × 70%";
      details.lower = (first >= second ? "E₂" : "E₁") + ": " + number(low) + " × 30%";
    }
    return {
      higher: high * 0.7, lower: low * 0.3, average, partials,
      activities: activities / 5, final: final / 5,
      mark: (3 * average + activities + final) / 5,
      details
    };
  }

  function setup(id, example, calculate) {
    const calculator = document.getElementById(id);
    const inputs = calculator.querySelectorAll('input[type="number"]');
    const error = calculator.querySelector(".exam-error");

    function update() {
      const marks = {};
      error.textContent = "";
      for (const input of inputs) {
        if (input.name === "deductions") {
          // Some mobile numeric keyboards have no minus key.
          if (input.valueAsNumber > 0) input.valueAsNumber = -input.valueAsNumber;
          input.classList.toggle("exam-negative", input.valueAsNumber < 0);
        }
        if (input.validity.badInput || input.validity.rangeUnderflow || input.validity.rangeOverflow) {
          error.textContent = input.validity.badInput ? "Enter a valid number." :
            input.max ? "Enter a mark between 0 and 100." : "Enter zero or a positive number.";
          break;
        }
        if (input.value !== "") marks[input.name] = input.valueAsNumber;
      }

      const values = error.textContent ? {} : calculate(marks);
      values.reported = Math.min(100, values.mark);
      for (const detail of calculator.querySelectorAll("[data-detail]")) {
        detail.textContent = values.details?.[detail.dataset.detail] ?? "";
      }
      for (const output of calculator.querySelectorAll("[data-mark]")) {
        const key = output.dataset.mark;
        const value = values[key];
        output.classList.toggle("exam-negative", value < 0);
        output.textContent = Number.isFinite(value) ?
          (key === "bonus" && value > 0 ? "+" : "") + number(value || 0) : "–";
      }
    }

    function fill(values) {
      for (const input of inputs) input.value = values[input.name] ?? "";
      update();
    }

    calculator.querySelector(".exam-example").addEventListener("click", () => fill(example));
    calculator.querySelector(".exam-clear").addEventListener("click", () => fill({}));
    calculator.addEventListener("input", update);
    update();
    calculator.hidden = false;
  }

  setup("exam-calculator", { written: 50, oral: 95, ratings: 60, bonus: 5 }, partialExam);
  setup("final-grade-calculator", { first: 80, second: 90, activities: 85, final: 95 }, finalGrade);
})();
</script>
```
