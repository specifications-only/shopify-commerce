# liquid — Template rendering contexts

[lib/liquid/template.rb](https://github.com/Shopify/liquid/blob/7e1eba28cd217cb92b4024b8b2e715775a88997a/lib/liquid/template.rb)

Template rendering builds a context from supplied variables, registers and an environment with resource limits. Parse and render responsibilities differ.

**Design consequence.** Bind only allowlisted data for each view and enforce resource limits so an unpublished field cannot leak through a custom block.
