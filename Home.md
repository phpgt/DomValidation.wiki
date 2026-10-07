`phpgt/domvalidation` lets us reuse the validation rules that are already present in our browser's HTML forms and enforce them on the server.

Built on top of [PHP.GT/Dom](https://php.gt/dom), this library provides server side HTML form validation of user input. It automatically enforces validation rules defined by web standards, such as required inputs, allowed input ranges, and valid select options, but can be extended to validate custom rules such as password complexity.

Many form validation rules are enforced by the browser on the client side, providing a rich user experience across devices, but these rules can be maliciously bypassed and have to be duplicated on the server - but having a DOM document available on the server means the validation rules you've already added to your HTML forms can be enforced automatically without having to replicate any validation logic.

If an `<input>` is marked `required`, or has `type="email"`, or a `<select>` only contains certain options, the browser can already use that information on the client side. DomValidation brings the same idea to PHP by checking submitted data against the actual form element in a server-side `HTMLDocument`.

That means we do not need to maintain one set of validation rules in HTML and another hand-written version somewhere else in our PHP.

> [!NOTE]
> DomValidation is automatically included in WebEngine applications. The framework already works with server-side HTML documents, and the validation object is available to you pre-constructed via the ServiceLoader.

## A small example

```html
<form id="signup" method="post">
	<label>
		<span>Email address</span>
		<input name="email" type="email" required />
	</label>

	<label>
		<span>Password</span>
		<input name="password" type="password" minlength="12" required />
	</label>

	<button name="do" value="register">Create account</button>
</form>
```

```php
use GT\Dom\HTMLDocument;
use GT\DomValidation\ValidationException;
use GT\DomValidation\Validator;

$document = new HTMLDocument($html);
$form = $document->querySelector("#signup");
$validator = new Validator();

try {
	$validator->validate($form, $_POST);
}
catch(ValidationException) {
	foreach($validator->getLastErrorList() as $name => $message) {
		$input = $form->querySelector("[name='$name']");
		$input?->parentElement?->dataset->validationError = $message;
	}
}
```

In that example, the validator reads the rules from the HTML itself. If the email address is malformed, or the password is too short, or either field is empty, the error list contains the matching messages for us.

---

To see the simplest end-to-end flow first, start with the [[Quick start guide]].

To check forms without refreshing the page, see [[Ajax validation]], including automatic background checks with PHP.GT/Flux.
