Here's the thing nobody tells you about working with AI on frontends: **the model knows how to build beautiful, complex UI components. You just don't know what they're called**.

When you say "dropdown menu," you get a dropdown menu. Generic. Functional. Boring.

When you say "combobox with typeahead filtering and grouped options," you get something that actually feels like a product.

Here's a translation table that will immediately change your results:

## What you say → What you should say

* "popup" → modal, dialog, drawer, sheet, popover, tooltip (these are all different things)
* "menu" → command palette, combobox, dropdown, select, context menu, navigation drawer, sidebar
* "list" → data table, virtualized list, kanban board, timeline, feed, accordion
* "box" → card, tile, callout, banner, badge, chip, tag
* "top bar" → app bar, toolbar, breadcrumb navigation, tab bar, ribbon
* "form" → stepper, wizard, inline edit, multi-select, date range picker, slider
* "notification" → toast, snackbar, alert banner, badge indicator, status dot \*"scroll thing" → carousel, infinite scroll, pagination, virtual scroll, parallax section
* "loading" → skeleton screen, shimmer, progress bar, spinner, optimistic UI
* "chart" → sparkline, heatmap, treemap, sankey diagram, funnel chart

Each of these words carries an entire design pattern with it. When you say "skeleton screen" instead of "loading," the AI doesn't just show a spinner, it generates placeholder shapes that match your layout. Because that's what "skeleton screen" means.

## The compound effect is wild. 

Watch the difference:

:x: "Make a page with a top bar, a list of items with buttons, and a popup when you click them"

:white_check_mark: "Create a dashboard with a toolbar containing breadcrumb navigation and a command palette trigger. Below, a data table with sortable columns, row selection, and inline actions. Clicking a row opens a slide-over drawer with a tabbed detail view."