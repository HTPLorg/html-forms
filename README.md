# html-forms

HTML form building and validation.

Official HTPL gadget. Version 0.1.1.

## Install

```sh
htpl pm install html-forms
htpl pm install html-forms@0.1.1
```

## Usage

```html
<import src="gadgets/html-forms/gadget.htpl" />
```

## API

- `escape_html(s: string) -> string`
- `input_field(name: string, label: string, type: string, value: string) -> string`
- `select_field(name: string, label: string, options: array) -> string`
- `textarea_field(name: string, label: string, value: string) -> string`
- `form_start(action: string, method: string) -> string`
- `form_end() -> string`
- `validate(values, rules) -> object`

## Notes from the source

html-forms gadget 0.1.1 - form building + validation, pure HTPL.
      Public API:
        escape_html(s: string) -> string
          Escape '&', '<', '>', '"', "'" to '&amp;', '&lt;', '&gt;',
          '&quot;', '&#39;' (ampersand first, so nothing is double-escaped).
        input_field(name: string, label: string, type: string, value: string) -> string
          '<label for="NAME">LABEL</label><input type="TYPE" name="NAME"
          id="NAME" value="VALUE">' - every part escaped.
        select_field(name: string, label: string, options: array) -> string
          '<label for="NAME">LABEL</label><select name="NAME" id="NAME">
          <option value="V">L</option>...</select>'. Each option is
          either an object {value, label} or a plain string (then value
          and label are both the string). Option values and labels are
          escaped; an object missing 'value' or 'label' uses ''.
        textarea_field(name: string, label: string, value: string) -> string
          '<label for="NAME">LABEL</label><textarea name="NAME"
          id="NAME">VALUE</textarea>' - value escaped, never raw.
        form_start(action: string, method: string) -> string
          '<form action="ACTION" method="METHOD">' (both escaped; the
          caller passes 'get' or 'post' as the method).
        form_end() -> string
          '</form>'.
        validate(values, rules) -> object
          Validate a values object against rules. Returns an object
          mapping field name -> error message, or {} when everything is
          valid. Rules per field: {required: true, min_length: n,
          max_length: n, email: true, pattern: "regex"}. Only the first
          failing check per field is reported, in the order required,
          min_length, max_length, email, pattern. Error messages:
          'required', 'too short (min N)', 'too long (max N)',
          'invalid email', 'does not match pattern'. A field is required
          when it is missing or a blank string. The length/email/pattern
          checks apply to string values only; non-string values skip
          them. Email uses the pattern '^[^@ ]+@[^@ ]+[.][^@ ]+$' (same
          as the stdlib is_email rule: one '@', no spaces, a dot in the
          domain). validate never throws on bad input: non-object values
          or rules give {}, a rule that is not an object is skipped, and
          an invalid pattern counts as 'does not match pattern' instead
          of raising. (params are untyped for exactly that reason.)
      Building the errors object: HTPL object literals have static keys,
      so the errors object is assembled as a JSON string and parsed with
      json_parse; json_escape below escapes field names and messages for
      that JSON string.
      Note: json_escape is a small local copy of the csv gadget's helper
      - gadgets cannot import each other, so it is duplicated here.

## License

MITNC-1.0. See [LICENSE](LICENSE).
