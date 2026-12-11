# Workday form-filling techniques

Workday forms are React apps that ignore many ways of setting values. These techniques work reliably with Claude in Chrome.

## Getting to the form

- Open `<job URL>/apply/applyManually` to skip the resume-parsing step. Parsers often mangle titles, drop dates, uppercase names, or put the country code in the phone field, so manual entry is cleaner.
- The user must already be signed in. If the user's own tab isn't reachable, open the URL in a new agent tab; the sign-in carries over, but an uploaded resume does not.

## Text fields and textareas

Setting `.value` is not registered. Use focus, select, `execCommand`:

```js
function setT(id, v) {
  const e = document.getElementById(id);
  e.focus(); e.select();
  document.execCommand('delete');
  document.execCommand('insertText', false, v);
  e.blur();
  return e.value;
}
```

Field ids follow patterns such as `name--legalName--firstName`, `address--city`, `phoneNumber--phoneNumber`, `workExperience-<n>--jobTitle`, `workExperience-<n>--roleDescription`, `education-<n>--schoolName`.

Role descriptions must not contain `< > [ ] " { } \`.

## Dates (Month / Year)

**Never** set date fields with `execCommand` or the native setter: Workday keeps an invalid internal value ("Invalid Date") that can't be fixed without deleting the entry. Instead:

1. Focus the month input with JS: `document.getElementById('workExperience-<n>--startDate-dateSectionMonth-input').focus()`
2. Type `MMYYYY` with the real keyboard (e.g. `092024`); focus moves to the year automatically.

Education years: focus `education-<n>--firstYearAttended-dateSectionYear-input` and type `YYYY`.

## Adding repeated sections

Click the section's **Add** button once, then **Add Another** for each extra entry. Read back the generated ids (`workExperience-6`, `workExperience-15`, …); they are not sequential.

## Single-select dropdowns

Click the dropdown button, then either hover and click the option, or type the first letters (e.g. "Master") and press Enter. Options often need a hover before a click registers.

## Multiselect search boxes (skills, field of study, source)

1. Put the search text into the box: focus it and `insertText`.
2. Press **Enter with the real keyboard**. A synthetic `KeyboardEvent` does not trigger the search.
3. Click the matching option. Dispatching `mouseover`, `mousedown`, `mouseup`, `click` on the option's `[data-automation-id=promptLeafNode]` works:

```js
const o = [...document.querySelectorAll('[role=option]')]
  .find(o => o.innerText.trim() === 'Python (Programming Language)');
const t = o.querySelector('[data-automation-id=promptLeafNode]') || o;
['mouseover', 'mousedown', 'mouseup', 'click']
  .forEach(ev => t.dispatchEvent(new MouseEvent(ev, { bubbles: true })));
```

Wait 1–2 seconds after Enter before looking for options. Skill names differ by tenant (e.g. "Docker (Software)", "Microservices Architecture", "Large Language Models (LLMs)").

## Numeric-only fields

Some tenants strip text from salary fields; enter the plain annual number.

## Stop points

Stop at the resume upload (the user attaches the file), and before **Voluntary Disclosures** and **Review**. Post a summary of what was filled and what's left.
