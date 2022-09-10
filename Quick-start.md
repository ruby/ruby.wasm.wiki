## Run CRuby on Web browser (Simple)

Just for scripting Ruby in HTML.

You can write Ruby code inside `<script type="text/ruby"></script>` and they will be executed after ruby.wasm is loaded.

```html
<html>
  <script src="https://cdn.jsdelivr.net/npm/ruby-head-wasm-wasi@0.3.0-2022-09-07-a/dist/browser.script.iife.js"></script>
  <script type="text/ruby">
    puts "Hello, world!"
  </script>
</html>
```


See [packages/npm-packages/ruby-wasm-wasi/example](https://github.com/ruby/ruby.wasm/tree/main/packages/npm-packages/ruby-wasm-wasi/example) for more detail.