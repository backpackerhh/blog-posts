---
title: "The one about server-rendered flash alerts"
seoDescription: "Building flash alerts with Ruby, htmx and CSS: out-of-band swaps, auto-dismiss without JavaScript timers and alerts that survive redirects."
datePublished: 2026-12-08T10:26:14.975Z
cuid: cmxek0meq000008js8e2q2n5p
slug: the-one-about-server-rendered-flash-alerts
cover: https://cdn.hashnode.com/uploads/covers/642d433eeaad3d174f737099/401ce33c-0beb-4956-a3cf-5947666c9c03.png
tags: css, http, ruby, javascript, html, ui, hypermedia, htmx, hyperscript, ui-components, sinatrarb

---

The flash alert is one more component of the internal design system I have been working on, made of [server-rendered UI components](/the-one-with-the-ruby-dsl-for-ui-components) using Ruby and [ERB](https://ruby-doc.org/stdlib/libdoc/erb/rdoc/ERB.html) templates. These are the features the flash alert provides:

- It appears at the top right of the viewport, above the page content.
- It slides in and, after a few seconds, slides out on its own. By default, errors stay on screen longer than the rest.
- It can be closed by the user at any time.
- Several alerts can be on screen at the same time, stacked one below the other.
- Once an alert is gone, it is removed from the DOM, and the alerts below it move up smoothly.
- It works on a full page load, alongside any htmx partial response, as the only content of a response, and after a client-side redirect.

To show it in action, I built a small expense tracker application with [Sinatra](https://sinatrarb.com/), [htmx](https://htmx.org/), [\_hyperscript](https://hyperscript.org/) and [TailwindCSS](https://tailwindcss.com/), which is available in [this GitHub repository](https://github.com/backpackerhh/flash-alert-blog-post-demo).

## The component

The component is made of two helpers: `flash_alert`, which renders a single alert, and `flash_alert_container`, which renders the element where every alert ends up.

```ruby
module Components
  module FlashAlert
    CONTAINER_ID = "flash-alert-container"
    DEFAULT_DURATION_IN_SECONDS = 5
    DURATION_BY_TYPE_IN_SECONDS = {
      error: 10
    }.freeze

    def flash_alert(
      type:,
      message:,
      duration_in_seconds: DURATION_BY_TYPE_IN_SECONDS[type.to_s.to_sym] || DEFAULT_DURATION_IN_SECONDS,
      oob_swap: false
    )
      type = type.to_s.to_sym

      if !Alert::VARIANTS.key?(type)
        raise ArgumentError, "Invalid flash alert type: #{type}"
      end
      
      if message.to_s.strip.empty?
        return "" 
      end

      container_id = CONTAINER_ID
      content = Components.load_template("flash_alert/_alert_content.erb", binding)

      if oob_swap
        content = Components.load_template("flash_alert/_swap_oob_container.erb", binding)
      end

      content
    end

    def flash_alert_container(
      type: nil,
      message: nil,
      duration_in_seconds: DURATION_BY_TYPE_IN_SECONDS[type.to_s.to_sym] || DEFAULT_DURATION_IN_SECONDS
    )
      container_id = CONTAINER_ID
      content = if type.nil? || message.nil?
        ""
      else
        flash_alert(type:, message:, duration_in_seconds:)
      end

      Components.load_template("flash_alert/_default_container.erb", binding)
    end
  end
end
```

Things to highlight in this code:

- The `type` must be one of the variants of the [alert component](/the-one-with-the-ruby-dsl-for-ui-components#the-third-block-dsl-component-alert): `success`, `info`, `warning` or `error`. Anything else raises an error. It accepts both strings and symbols, since the type may come from a JSON payload, as we will see later.
- A blank message renders nothing, so callers can pass whatever flash data they have without checking it first.
- The duration depends on the type: errors stay on screen for 10 seconds, everything else for 5. Callers can still override it with `duration_in_seconds`.
- With `oob_swap: true`, the alert is wrapped in a container marked for an htmx [out-of-band swap](https://htmx.org/attributes/hx-swap-oob/), so it can be sent alongside any other response.
- The alert is always rendered first, and only then wrapped. Both templates receive the method's `binding`, so the out-of-band container prints the alert through the same `content` local variable. Rendering the wrapper directly in an `if/else` would not work: while the template is being rendered, `content` is still `nil`, because it has not been assigned yet, and the container would be empty.
- `flash_alert_container` is meant to be placed once in the layout. It optionally receives the data for an alert to show on page load.

## The templates

The alert itself reuses the alert component, wrapped in a `div` that holds all the flash alert behavior:

```html
<!-- flash_alert/_alert_content.erb -->
<div
  class="flash-alert-wrapper min-w-96 max-w-[33vw]"
  style="--flash-duration: <%= duration_in_seconds %>s"
  _="on animationend[animationName is 'flash-alert-exit']
     or mousedown
       from <[role='alert'] [aria-label='Close'], [role='alert'] .cursor-pointer/> in me
     or keydown[key is 'Enter' or key is ' ']
       from <[role='alert'] [aria-label='Close'], [role='alert'] .cursor-pointer/> in me
     set my.style.height to `${my.offsetHeight}px`
     set my.style.maxHeight to `${my.offsetHeight}px`
     wait 20ms
     add .is-collapsing to me
     wait for transitionend
     remove me"
>
  <%=
    alert(
      variant: type,
      dismissible: true,
      extra_classes: "flash-alert pointer-events-auto"
    ) do
      alert_icon
      alert_title { message }
    end
  %>
</div>
```

There are two containers. The default one is rendered by the layout and fixes its position on the viewport:

```html
<!-- flash_alert/_default_container.erb -->
<div
  id="<%= container_id %>"
  class="fixed z-[60] top-4 right-4 flex flex-col gap-2 items-end pointer-events-none"
>
  <%= content %>
</div>
```

The other one is only used to deliver alerts through out-of-band swaps:

```html
<!-- flash_alert/_swap_oob_container.erb -->
<div id="<%= container_id %>" hx-swap-oob="beforeend"><%= content %></div>
```

Things to highlight in this code:

- Both containers share the same ID. When htmx receives the out-of-band one, it finds the container already on the page, and `beforeend` appends the alerts to it. This is what allows alerts to stack instead of replacing each other.
- The container is a column on top of the page content, so it uses `pointer-events-none` to let clicks go through the gaps between alerts, and each alert restores them with `pointer-events-auto`.
- The container needs a `z-index` higher than any other layer of the page, such as modals, so an alert is never hidden behind them.
- Each alert is at least 24rem (384px) wide, so short messages do not end up in a tiny box, and at most a third of the viewport, so long messages wrap instead of covering the page.
- `--flash-duration` is a [CSS custom property](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Cascading_variables/Using_custom_properties) set inline, so each alert carries its own duration.

This is how an alert looks when it is triggered from a modal:

![An error alert shown above an open modal and its overlay](https://github.com/user-attachments/assets/580055f0-eb55-4f23-8013-bae28ee90ec2 align="center")

## Auto-dismiss without JavaScript timers

The slide in, the wait and the slide out are all handled by CSS:

```css
@keyframes flash-alert-enter {
  from {
    transform: translateX(120%);
  }
  to {
    transform: translateX(0);
  }
}

@keyframes flash-alert-exit {
  0% {
    pointer-events: none;
  }
  100% {
    transform: translateX(120%);
    pointer-events: none;
  }
}

.flash-alert {
  animation: flash-alert-enter 0.5s ease-out forwards, flash-alert-exit 0.5s ease-in forwards var(--flash-duration, 5s);
}
```

Things to highlight in this code:

- Keyframe names are global to the whole page, so they are prefixed with `flash-alert-` to avoid clashing with any animation defined by the application or a third-party library.
- The [animation](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/animation) property accepts a comma-separated list, so a single rule runs both animations.
- The second value of each animation is its duration. The exit animation also has a delay, its last value, set to `--flash-duration`, which is the amount of time the alert stays on screen.
- `forwards` keeps the final state of each animation, so the alert stays in place after sliding in, and off-screen after sliding out.
- `pointer-events: none` at the start of the exit animation prevents the user from clicking an alert that is already leaving.

No JavaScript decides how long an alert stays on screen. The server decides the duration, the template writes it in a custom property, and the browser does the rest.

In the following example, four alerts are shown at once, each one with a different duration: 3 seconds for info, 5 for success (default), 7 for warning and 10 for error (default).

![Four stacked alerts leaving one by one, each after its own duration](https://github.com/user-attachments/assets/5def5fab-3ee2-4816-ae93-5e3a2372556d align="center")

## Removing it from the DOM

Sliding an alert out of the viewport does not remove it from the page. It is still there, invisible and taking up space in the container column, so the next alert would appear below an empty gap. That is the job of the \_hyperscript code in the wrapper, which listens to three events, joined with `or`:

- `animationend`, filtered by the name of the exit animation, because the enter animation fires the same event when it finishes.
- `mousedown` on the close button of the alert.
- `keydown` on the close button, filtered by the Enter and Space keys, which are the ones that activate a button from the keyboard.

All of them run the same steps:

1. Set the current height of the wrapper explicitly in pixels. CSS cannot transition from `height: auto`, so it needs a fixed starting point.
2. Wait 20ms, so the browser applies that height before the next step.
3. Add the `is-collapsing` class, which transitions the height and the opacity to zero.
4. Wait for the transition to finish and remove the wrapper from the DOM. The CSS for the collapse is as follows:

```css
.flash-alert-wrapper {
  overflow: hidden;
}

.flash-alert-wrapper.is-collapsing {
  transition: height 0.3s ease-in, max-height 0.3s ease-in, padding-bottom 0.3s ease-in, opacity 0.3s ease-in;
  height: 0 !important;
  max-height: 0 !important;
  padding-bottom: 0 !important;
  opacity: 0;
}
```

The reason to use `mousedown` and `keydown` instead of `click` is that the close button of the alert component removes the alert on `click`:

```html
<!-- alert/_alert.erb -->
<button
  type="button"
  aria-label="Close"
  class="absolute top-3 right-3 cursor-pointer"
  _="on click remove closest <div[role='alert']/>"
>
  <%= icon("close", color: "#64748B", size: 16) %>
</button>
```

Both `mousedown` and `keydown` fire before `click`, so the wrapper can measure its height while the alert is still inside it. Otherwise, it would measure an empty `div`.

Things to highlight in this code:

- The close button is a `<button>`, so it can be reached and activated with the keyboard, and `aria-label` gives it an accessible name for screen readers, since it only contains an icon.
- Activating a button with the keyboard fires `click`, but not `mousedown`. Without the `keydown` handler, closing an alert with the keyboard would remove the alert but leave its empty wrapper behind, taking up space in the container.

The result is that, either when an alert expires or when the user closes it, the alerts below move up smoothly instead of jumping.

![One alert closed with the mouse and another one with the keyboard](https://github.com/user-attachments/assets/8b31247c-b15b-418e-a590-c3a5d765ac92 align="center")

## Client application

### Layout

The container is rendered once in the layout:

```html
<!-- layouts/default.erb -->
<body>
  <%= flash_alert_container(**flash_alert_data_from_header) %>

  <main>
    <%= yield %>
  </main>
</body>
```

I will explain later where `flash_alert_data_from_header` gets its data from. For now, it is enough to know that it returns a hash with the type and the message of the alert, or an empty hash.

### Rendering helpers

Every view and partial in the application is rendered through these two helpers:

```ruby
module ViewHelpers
  def render_view(view, layout: "default", locals: {}, flash: {})
    set_flash_alert_data_in_header(flash) if flash.any?

    erb :"layouts/#{layout}" do
      render_partial(view, locals:, flash: htmx_request? ? flash : {})
    end
  end

  def render_partial(partial, locals: {}, flash: {})
    content = erb(partial.to_sym, locals:, layout: false)
    content += flash_alert(**flash, oob_swap: true) if flash.any?
    content
  end
end
```

Things to highlight in this code:

- `render_view` renders a whole page, layout included, so the alert goes into the container rendered by the layout. To reuse the same path that reads the alert data, it stores the flash as if it came in a request header.
- `render_partial` appends the flash alert as an out-of-band swap to whatever partial is rendered. From an endpoint, showing an alert is just one more argument.
- When a whole page is requested by htmx, the flash is also sent as an out-of-band swap. That covers the case where the target of the request does not include the layout's container.

### Partial responses

When an expense is added, the new row is added to the top of the list and a success alert is shown.

```ruby
post "/expenses" do
  expense = Expense.create(description: params[:description], amount: params[:amount])

  if expense
    status 201
    render_partial :_expense,
                   locals: { expense: },
                   flash: { type: :success, message: "Expense added" }
  else
    status 422
    htmx_reswap("none")
    flash_alert(type: :error, message: "Unable to add the expense", oob_swap: true)
  end
end
```

> `Expense` is a simple in-memory model, whose `create` returns `nil` when the expense is not valid.

```html
<!-- index.erb -->
<form
  hx-post="/expenses"
  hx-target="#expenses"
  hx-swap="afterbegin"
  hx-on::after-request="if (event.detail.successful) this.reset()"
>
  <!-- ... -->
</form>

<ul id="expenses">
  <% expenses.each do |expense| %>
    <%= erb :_expense, locals: { expense: }, layout: false %>
  <% end %>
</ul>
```

The response contains the new row, which htmx adds to the target, and the out-of-band container, whose alert htmx appends to the container already on the page.

![Adding and approving an expense, each one with its success alert](https://github.com/user-attachments/assets/6cd09188-2f67-4496-81d8-c2afc54506b6 align="center")

### Alert-only responses

When the expense is not valid, there is nothing to add to the list. The response only contains the alert, and the [HX-Reswap](https://htmx.org/reference/#response_headers) header set to `none` tells htmx not to touch the target. Out-of-band swaps are still processed.

As I explained in the [post about overriding htmx's default behavior on failure](/the-one-about-overriding-htmx-s-default-behavior-on-failure#a-new-approach), htmx does not swap the content of `4xx` responses by default, so the application allows it:

```js
document.addEventListener("DOMContentLoaded", function () {
  htmx.config.responseHandling = [
    { code: "204", swap: false },
    { code: "[23]..", swap: true },
    { code: "4..", swap: true, error: true },
    { code: "500", swap: true, error: true },
    { code: "5..", swap: false, error: true },
  ];
});
```

The same idea applies to error handling across the application:

```ruby
def render_error(status_code:, message:)
  if htmx_request?
    htmx_reswap("none")
    htmx_push_url(false)

    body_content = flash_alert(type: :error, message:, oob_swap: true)
  else
    body_content = render_view(:error, locals: { message: })
  end

  halt status_code, body_content
end
```

For an htmx request, the page stays as it is and an error alert is shown. Otherwise, an error page is rendered. The `htmx_*` helpers only set the corresponding htmx response headers, as I explained in the [post about choosing where htmx logic belongs](/the-one-about-choosing-where-htmx-logic-belongs).

In the following example, adding an empty expense and archiving when there is nothing approved only show an alert, while the rest of the page stays as it is:

![Alerts shown without changing the page](https://github.com/user-attachments/assets/e1b763ef-fe59-4e1e-a3ad-39e78059383b align="center")

## Surviving redirects

Archiving the approved expenses takes the user to the archive page, through a client-side redirect using the [HX-Location](https://htmx.org/headers/hx-location/) response header.

The problem is that the response of the archive request has an empty body, so there is nowhere to put the alert. The alert has to be rendered by the page the user lands on, which is a different request.

The solution is to send the alert data along with the redirect. `HX-Location` accepts a JSON object with the headers htmx must send in the next request, so the flash travels in a custom `HX-Flash-Message` header:

```ruby
post "/expenses/archive" do
  if Expense.archive_approved
    htmx_location("/archive", flash: { type: :success, message: "Expenses archived" })
    status 201
    body ""
  else
    htmx_reswap("none")
    flash_alert(type: :warning, message: "There are no approved expenses to archive", oob_swap: true)
  end
end
```

```ruby
module RequestHelpers
  HTMX_LOCATION_HEADER_NAME = "HX-Location"
  HTMX_FLASH_ALERT_HEADER_NAME = "HX-Flash-Message"

  def htmx_location(path, headers: {}, target: "body", flash: {})
    if flash.any?
      headers = headers.merge(HTMX_FLASH_ALERT_HEADER_NAME => flash.to_json)
    end
 
    response.set_header(HTMX_LOCATION_HEADER_NAME, { path:, headers:, target: }.to_json)
  end

  def flash_alert_data_from_header
    JSON.parse(request.env[rack_header_name_from(HTMX_FLASH_ALERT_HEADER_NAME)] || "{}", symbolize_names: true)
  rescue JSON::ParserError
    {}
  end

  def set_flash_alert_data_in_header(flash = {})
    request.env[rack_header_name_from(HTMX_FLASH_ALERT_HEADER_NAME)] = flash.to_json
  end

  private

  def rack_header_name_from(header_name)
    "HTTP_#{header_name.to_s.upcase.tr('-', '_')}"
  end
end
```

Things to highlight in this code:

- The response header looks like this:

  ```plaintext
  HX-Location: {"path":"/archive","headers":{"HX-Flash-Message":"{\"type\":\"success\",\"message\":\"Expenses archived\"}"},"target":"body"}
  ```
- htmx requests `/archive` with the `HX-Flash-Message` header, and the layout reads it through `flash_alert_data_from_header` to render the alert in the container on page load.
- Rack exposes request headers in `request.env` as `HTTP_` plus the header name in uppercase, with dashes replaced by underscores. `rack_header_name_from` does that conversion.
- Invalid JSON returns an empty hash, so the page renders without an alert instead of failing.
- `set_flash_alert_data_in_header` is the other side of it. It is what `render_view` uses to make a flash passed from an endpoint look like one that came in the header, so the layout only has one place to read from.
- The archive endpoint needs no knowledge of flash alerts. It renders the page and the layout takes care of the rest.

  ![Archiving the approved expenses redirects to the archive page, where the alert is shown](https://github.com/user-attachments/assets/0405bf6d-f37b-4100-8abc-579cd1ca8f88 align="center")

## Possible improvements

The component covers every use case the application has needed so far, but there are some rough edges worth calling out, although it is not meant to be a thorough list:

1. **Escaping the message**: The component renders the message without escaping it. That is fine for the static messages used in this post, but once a message includes user input, every caller has to remember to escape it. On top of that, the alert shown on page load is built from a request header, and any client can put whatever it wants in a header. Escaping the content inside the component would remove both risks ([OWASP A03: Injection](https://owasp.org/Top10/A03_2021-Injection/)).
2. **Announcing alerts politely**: Every alert uses `role="alert"`, which makes screen readers interrupt whatever they are reading to announce it. That makes sense for errors, but `role="status"`, which waits until the screen reader is idle, would be a better fit for success and info alerts.
3. **Pausing on hover**: The alert disappears even when the user is still reading it, which is especially annoying with long messages. Pausing an animation also pauses its delay, so a single rule like `.flash-alert:hover { animation-play-state: paused; }` would stop the countdown while the mouse is over the alert.
4. **Reduced motion**: The animations ignore the user's [prefers-reduced-motion](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-reduced-motion) setting. The catch is that the animations cannot simply be disabled with `animation: none`, because the exit animation is the timer: without it, the alert would never leave, and `animationend` would never fire to remove it from the DOM. The motion should be replaced instead, for instance, with an opacity-only animation.
5. **Handling unsupported types**: An unsupported type makes `flash_alert` raise an `ArgumentError`. That is useful while developing, but in production a typo in a type, or a header with an unexpected value, turns a secondary message into an error page. Logging the problem and either skipping the alert or falling back to a default type would keep the page working.

## Conclusion

A flash alert looks like a small component, but it touches every layer of the application: the server decides the type and duration, the template turns them into a custom property and an out-of-band swap, CSS handles the timing, \_hyperscript cleans up the DOM, and a custom header carries the alert across redirects.

The interesting part is how little JavaScript is involved. No JavaScript timers deciding when an alert leaves, no client-side state and no event bus, just htmx out-of-band swaps, a couple of CSS animations and a few lines of \_hyperscript.

There is still room for improvement, but the core is simple enough to be extended without rewriting it.

If you have an alternative approach to this problem, feel free to share it with me.

Thank you for reading and see you in the next one!