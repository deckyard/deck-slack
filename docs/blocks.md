# Block Kit messages

`message()` starts an empty `Message`; each builder returns a new one with a
[block](https://api.slack.com/reference/block-kit/blocks) appended, and
`sendMessage` posts it:

```jennifer
def m as slack.Message init slack.message();
$m = slack.text($m, "Deploy finished");
$m = slack.header($m, "Deploy");
$m = slack.section($m, "*build 1234* is live");
$m = slack.fieldsSection($m, ["*Env:*\nprod", "*Build:*\n1234"]);
$m = slack.actionsBlock($m, [slack.button("Logs", "https://ci.example.com/1234")]);
def r as http.Response init slack.sendMessage($url, $m);
```

| Builder | Block |
|---|---|
| `text(m, text)` | top-level fallback text, shown in notifications |
| `header(m, heading)` | `header`, plain text |
| `section(m, markdown)` | `section` with mrkdwn text |
| `fieldsSection(m, fields)` | `section` with mrkdwn fields in two columns |
| `contextBlock(m, text)` | `context`, small muted mrkdwn |
| `actionsBlock(m, buttons)` | `actions` with URL buttons made by `button(text, url)` |
| `divider(m)` | `divider` |

`render(m)` returns the JSON payload without posting it. Text and blocks are
left out when empty, so `render(message())` is `{}`.
