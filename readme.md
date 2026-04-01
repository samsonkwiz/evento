````md
# Evento Events Widget

A lightweight, reusable events widget for websites, web apps, and WordPress.

It supports:

- Scoped containers for easy identification
- URL parameter appending for tracking and debugging
- Auto and manual initialization
- Multiple widgets on the same page
- Loading and error states
- Easy integration with plain HTML, frameworks, and WordPress

---

## Installation

Add the script to your page:

```html
<script src="https://evento.ug/apis/fetch-events.js"></script>
````

---

## Basic Usage

Add a container where the events should render:

```html
<div
  id="evento-events-home"
  class="evento-events-widget"
  data-endpoint="https://evento.ug/apis/myevents.php"
  data-organizerid="60083023"
  data-key="fcc62b56069c5cb41fe1e0b7c47745ce"
  data-page="1"
  data-limit="10"
  data-source="web"
  data-widget="events"
></div>
```

The script will detect the widget automatically and render the events inside that container.

---

## Manual Initialization

For web apps, frameworks, or when you want full control:

```html
<div
  id="my-events-widget"
  class="evento-events-widget"
  data-endpoint="https://evento.ug/apis/myevents.php"
  data-organizerid="60083023"
  data-key="fcc62b56069c5cb41fe1e0b7c47745ce"
  data-page="1"
  data-limit="10"
  data-source="app"
  data-widget="homepage-events"
></div>

<script src="https://evento.ug/apis/fetch-events.js"></script>
<script>
  window.EventoEvents.init("#my-events-widget");
</script>
```

---

## Multiple Widgets on One Page

You can place more than one widget on the same page:

```html
<div
  id="events-home"
  class="evento-events-widget"
  data-endpoint="https://evento.ug/apis/myevents.php"
  data-organizerid="60083023"
  data-key="fcc62b56069c5cb41fe1e0b7c47745ce"
  data-page="1"
  data-limit="6"
  data-source="website"
  data-widget="homepage"
></div>

<div
  id="events-sidebar"
  class="evento-events-widget"
  data-endpoint="https://evento.ug/apis/myevents.php"
  data-organizerid="60083023"
  data-key="fcc62b56069c5cb41fe1e0b7c47745ce"
  data-page="2"
  data-limit="3"
  data-source="website"
  data-widget="sidebar"
></div>
```

Each container is scoped by its own `id`, so there are no conflicts.

---

## Data Attributes

The widget reads its configuration from `data-*` attributes.

| Attribute          | Required | Description                                            |
| ------------------ | -------- | ------------------------------------------------------ |
| `data-endpoint`    | Yes      | API endpoint used to fetch events                      |
| `data-organizerid` | Yes      | Organizer ID for the request                           |
| `data-key`         | Yes      | API key                                                |
| `data-page`        | No       | Page number, default is `1`                            |
| `data-limit`       | No       | Number of events to fetch, default is `10`             |
| `data-source`      | No       | Source identifier such as `web`, `app`, or `wordpress` |
| `data-widget`      | No       | Widget name for identification                         |
| `data-extra`       | No       | Optional JSON string for extra query parameters        |

Example with extra parameters:

```html
<div
  id="events-extra"
  class="evento-events-widget"
  data-endpoint="https://evento.ug/apis/myevents.php"
  data-organizerid="60083023"
  data-key="fcc62b56069c5cb41fe1e0b7c47745ce"
  data-page="1"
  data-limit="10"
  data-source="wordpress"
  data-widget="events"
  data-extra='{"country":"UG","type":"featured"}'
></div>
```

---

## How the URL is Built

The plugin appends useful identification parameters to the API URL:

* `page`
* `limit`
* `organizerid`
* `key`
* `source`
* `widget`
* `container_id`

This makes it easier to identify which page, app, or widget instance triggered the request.

---

## WordPress Usage

You can use the widget inside a WordPress Custom HTML block:

```html
<div
  id="wordpress-events"
  class="evento-events-widget"
  data-endpoint="https://evento.ug/apis/myevents.php"
  data-organizerid="60083023"
  data-key="fcc62b56069c5cb41fe1e0b7c47745ce"
  data-page="1"
  data-limit="10"
  data-source="wordpress"
  data-widget="wp-events"
></div>

<script src="https://evento.ug/apis/fetch-events.js"></script>
```

For production use, it is better to enqueue the script properly in your theme or plugin.

---

## Framework Usage

For React, Vue, or other SPA frameworks, render the container normally and call:

```javascript
window.EventoEvents.init("#your-container-id");
```

Example:

```javascript
useEffect(() => {
  window.EventoEvents.init("#my-events-widget");
}, []);
```

---

## Styling

Basic styles can be added like this:

```css
.evento-events-widget {
  font-family: sans-serif;
}

.evento-events-list {
  display: grid;
  gap: 12px;
}

.evento-event-card {
  border: 1px solid #e5e5e5;
  border-radius: 10px;
  padding: 12px;
  background: #fff;
}

.evento-loader,
.evento-error {
  padding: 16px;
  text-align: center;
}
```

---

## Plugin API

The script exposes a global object:

```javascript
window.EventoEvents
```

Available methods:

| Method                    | Description                                                   |
| ------------------------- | ------------------------------------------------------------- |
| `init(selectorOrElement)` | Initializes a single widget                                   |
| `initAll()`               | Initializes all widgets with the `evento-events-widget` class |

---

## Example Full Page

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Evento Events Widget Demo</title>
</head>
<body>
  <div
    id="evento-events-home"
    class="evento-events-widget"
    data-endpoint="https://evento.ug/apis/myevents.php"
    data-organizerid="60083023"
    data-key="fcc62b56069c5cb41fe1e0b7c47745ce"
    data-page="1"
    data-limit="10"
    data-source="web"
    data-widget="homepage-events"
  ></div>

  <script src="https://evento.ug/apis/fetch-events.js"></script>
</body>
</html>
```

---

## Notes

* Each widget should have a unique `id`
* Keep the `data-endpoint`, `data-organizerid`, and `data-key` values correct
* You can use the same script across multiple projects
* The container is scoped so it is easy to identify in HTML, logs, and debugging tools

---
