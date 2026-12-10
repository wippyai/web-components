# wippy-swiss/chartjs — `<wippy-chartjs>`

Renders any [Chart.js v4](https://www.chartjs.org/) chart type from a single tag. All built-in registerables are pre-loaded. Dataset colors are auto-filled from the host's CSS palette (`--p-primary-500`, `--p-danger-500`, `--p-warn-500`, `--p-secondary-500`, `--p-accent-500`) when not specified.

**Supported types:** `line`, `bar`, `doughnut`, `pie`, `radar`, `polarArea`, `scatter`, `bubble`

## Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `type` | enum | `"doughnut"` | Chart type (see list above). |
| `data` | string | `""` | JSON-stringified [Chart.js Data object](https://www.chartjs.org/docs/latest/general/data-structures.html): `{ labels?, datasets: [{label?, data, ...}] }` |
| `options` | string | `""` | JSON-stringified [Chart.js Options object](https://www.chartjs.org/docs/latest/general/options.html) (optional). |
| `plugins` | string | `""` | JSON-stringified array of Chart.js plugin definitions (optional). |

**Notes:**
- `data` must be valid JSON. Parse errors render as an inline error banner.
- The element is a block. Give it a height (e.g. `style="height:300px"`) and the chart fills it; the canvas is responsive by default. An element with no height keeps the container's minimum height.
- Escape inner quotes carefully when embedding JSON in HTML attributes.

## Events

| Event | Detail | When |
|-------|--------|------|
| `chart-click` | `{ label, datasetLabel, datasetIndex, dataIndex, value }` | The user clicks a data element (a bar, point or slice). A click outside any data element emits nothing. |

The event bubbles and crosses the shadow root. `label` is the x label of the clicked element (the category label, or the x value for `scatter` and `bubble`). `value` is the raw data point: a number, or the point object for `scatter` and `bubble`.

The event comes from pointer clicks only: the canvas has no keyboard path to its data elements. A page that acts on `chart-click` should offer the same choice through a keyboard control, such as a select.

```js
el.addEventListener('chart-click', (e) => {
  const { label, datasetLabel, value } = e.detail
})
```

## Example

```html
<wippy-chartjs
  type="bar"
  data='{"labels":["Q1","Q2","Q3","Q4"],"datasets":[{"label":"Revenue","data":[12,19,7,22]}]}'
  options='{"plugins":{"title":{"display":true,"text":"2026 Revenue"}}}' />

<wippy-chartjs
  type="line"
  data='{"labels":["Jan","Feb","Mar","Apr"],"datasets":[{"label":"Users","data":[100,150,180,210]}]}' />

<wippy-chartjs
  type="doughnut"
  data='{"labels":["Chrome","Safari","Firefox","Edge"],"datasets":[{"data":[63,18,4,15]}]}' />

<wippy-chartjs
  type="radar"
  data='{"labels":["Speed","Reliability","Comfort","Safety"],"datasets":[
    {"label":"Model A","data":[8,9,7,8]},
    {"label":"Model B","data":[7,8,9,7]}]}' />
```

## Dependency declaration

```yaml
- name: wc-chartjs
  kind: ns.dependency
  component: wippy-swiss/chartjs
  version: ">=v0.1.0"
  parameters:
    - name: server
      value: app:gateway
```

`server` defaults to `app:gateway`. Pass it only when your app's `http.service` entry has a different id.
