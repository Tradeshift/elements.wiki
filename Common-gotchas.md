* ### Configuring boolean properties
   For a `Boolean` property to be configurable from markup, it must `default` to `false`. If it defaults to true, you cannot set it to false from markup, since the presence of the attribute, with or without a value, equates to true. This is the standard behavior for attributes in the web platform.

  If this behavior doesn't fit your use case, you can use a string-valued or number-valued attribute instead.