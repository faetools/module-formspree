Import the module in the site's configuration:

```yaml
module:
  imports:
    - path: github.com/faetools/module-formspree
```

Then give the shortcode the ID of a form, the last part of its address on Formspree. By itself, it asks for a name, an email address and a message. Mind the slash at the end:

```go-html-template
{{< formspree abcdefgh />}}
```

The labels and placeholders of these fields can be changed:

```go-html-template
{{< formspree id=abcdefgh email-label="Your Email" message-placeholder="What is your question?" />}}
```

For other fields, write them as HTML between the tags. A code fence around them is left out, so that an editor can highlight them:

````go-html-template
{{< formspree abcdefgh >}}

```html
<label>Your email: <input type="email" name="email" required></label>
<label>Your question: <textarea name="question" required></textarea></label>
<button type="submit">Send</button>
```

{{< /formspree >}}
````

The module has no styles for the form. [`example scss/main.scss`](example%20scss/main.scss) has some to start from.
