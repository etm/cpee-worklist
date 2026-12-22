All code in this package is provided under the GPL-3 license.
Please read the file LICENSE.

Tested for MRI > 2.7

# Installation

Clone. Install dependencies:

```bash
gem install --user cpee cpee-worklist
```

# Run

* Link the directory "ui" into your webserver.
* Goto server directory and run

```bash
./server -v restart
```

# Create Forms

A form is an HTML fragment (no `<html>`, `<head>` or `<body>`) that is available
under a URL. When a user opens a task, the worklist loads the fragment and shows
it. If the form is on a different server than the worklist, this server has to
allow access (CORS header `Access-Control-Allow-Origin`).

## Use a Form in a Process

In the process model, a call to the worklist has (among others) these arguments:

```xml
<form>https://example.org/forms/damage.html</form>
<data>
  <costs>10000</costs>
  <state>destroyed</state>
</data>
```

Everything in `data` is available in the form, e.g. as `cpee.data.costs`.

## Example Form

`damage.html` shows the data from the process, and asks for a decision and a
comment:

```html
<worklist-form-load>
  $('p.costs span').text(cpee.data.costs);
  $('p.state span').text(cpee.data.state);
</worklist-form-load>

<p class="costs">The repair costs are estimated at <span></span> Euro.</p>
<p class="state">The current state of the car is: <span></span>.</p>

<p>
  <label><input type="radio" name="decision" value="ok" form="worklist-form" required/> OK</label>
  <label><input type="radio" name="decision" value="nok" form="worklist-form"/> Not OK</label>
</p>
<p>
  <input type="text" name="comment" placeholder="Comment" form="worklist-form"/>
</p>
<p>
  <input type="submit" value="Submit" form="worklist-form"/>
</p>
```

* The JavaScript in `<worklist-form-load>` runs when the form is shown and the
  data is available. jQuery is already loaded. Do not access `cpee.data`
  directly in a `<script>`, there it is not available yet.
* The worklist provides the `<form>` element. All inputs, and the submit button,
  need the attribute `form="worklist-form"`, otherwise they are ignored.
* Only inputs with a `name` are sent. Unchecked checkboxes are not sent.

## Result

After submit the task is finished, and the process receives:

```json
{
  "user": "mangler",
  "raw": [
    { "name": "decision", "value": "ok" },
    { "name": "comment", "value": "looks good" }
  ],
  "data": { "decision": "ok", "comment": "looks good" }
}
```

In the finalize code of the call this is `result`, e.g.:

```ruby
data.decision = result['data']['decision']
```

If several inputs have the same name (e.g. checkboxes), `data` only has the last
value, `raw` has all of them.

## Send Custom Data

To finish the task without a submit button, or to send something else than the
values of the inputs, use `cpee_callback`. The second parameter becomes `data` in
the result:

```html
<button type="button" onclick="cpee_callback(cpee.callback,{ decision: 'ok' })">OK</button>
```

## Includes

Fragments used in several forms can be included. They can have their own
`<worklist-form-load>`.

```html
<worklist-relative-include href="header.html"/>
<worklist-include href="https://example.org/forms/header.html"/>
```

`worklist-relative-include` is relative to the directory of the form, also when
it is used in an included fragment.
