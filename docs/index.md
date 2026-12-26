# @deckyard/slack

Posts messages to a Slack™ channel through an
[Incoming Webhook](https://api.slack.com/messaging/webhooks), using Jennifer's
`http` module. The full API is on the [cheatsheet](cheatsheet.md).

## Conventions

Snippets assume these imports:

```jennifer
import "@deckyard/slack/" as slack;
import "http.j" as http;
```

The trailing slash resolves to the entry module.

## Posting

```jennifer
def url as string init os.getEnv("SLACK_WEBHOOK_URL");
def r as http.Response init slack.send($url, "deploy *1234* finished");
if ($r.status != 200) {
    io.printf("slack: %d %s\n", $r.status, $r.body);
}
```

`send` POSTs `{"text": ...}` as JSON to the webhook URL. The text is Slack
[mrkdwn](https://api.slack.com/reference/surfaces/formatting). The webhook URL
is a secret that grants posting to one channel: read it from the environment
or a config file, never from source. A URL that does not start with `https://`
throws an error of kind `slack` before anything is sent, so a missing or
mistyped scheme cannot send the secret in the clear; `http://` is allowed only
to `127.0.0.1`, `localhost` and `[::1]`, for a local test server.

Text from elsewhere (a commit message, a user name) can carry mrkdwn control
sequences: `<!channel>` notifies the whole channel and `<url|label>` makes a
link. Pass it through `escape` first, which turns `&`, `<` and `>` into
`&amp;`, `&lt;` and `&gt;`:

```jennifer
slack.send($url, "deployed: " + slack.escape($commitMessage));
```

## Guides

| Page | What it covers |
|---|---|
| [Block Kit messages](blocks.md) | building a message from blocks |
| [Errors](errors.md) | reading Slack's answer, and the error kinds |

## Runtime

Needs `net`, so it runs on the default `jennifer` binary. The stock
`jennifer-tiny` has no network driver and every post throws; building and
rendering messages works on both.

## Trademarks

Slack™ is a trademark of Slack Technologies, LLC. Block Kit™ and other product
and company names may be trademarks of their respective owners. They are used
only to identify the products this deck works with. This deck is an
independent project, not affiliated with, sponsored or endorsed by Slack
Technologies, LLC.
