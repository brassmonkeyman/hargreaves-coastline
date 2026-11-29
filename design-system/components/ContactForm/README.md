# ContactForm

The enquiry form on the About & Contact page: name, email, optional phone, a service dropdown and a message, with clear success and error messages above it.

- Labels in `label` style above each field; required fields carry a red `*` (required, 6.0:1); optional ones say "(optional)".
- Fields: `line-input` border, `radius-sm`; on focus a 3px aqua ring and a teal-dark border. `line-input` is only 1.5:1, below the 3:1 guideline for control borders: kept from the site, flagged; a darker border is the fix.
- After sending, a message appears above the form and takes focus: success (green) clears the form; error (red) keeps what the visitor typed and offers the phone number and email.
- The consumer provides the handler: the site posts to `contact.php`, which emails `info@coastlinesafetyservices.co.uk` with the visitor as Reply-To, plus a hidden spam-trap field, a minimum time on the page and five messages per hour per connection.
