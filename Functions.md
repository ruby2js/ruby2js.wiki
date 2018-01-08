# Functions

* `.all?` becomes `.every`
* `.any?` becomes `.some`
* `.chr` becomes `fromCharCode`
* `.clear` becomes `.length = 0`
* `.delete` becomes `delete target[arg]`
* `.downcase` becomes `.toLowerCase`
* `.each` becomes `forEach`
* `.each_with_index` becomes `.forEach`
* `.end_with?` becomes `.slice(-arg.length) == arg`
* `.empty?` becomes `.length == 0`
* `.find_index` becomes `findIndex`
* `.first` becomes `[0]`
* `.first(n)` becomes `.slice(0, n)`
* `.gsub` becomes `replace //g`
* `.include?` becomes `.indexOf() != -1`
* `.inspect` becomes `JSON.stringify()`
* `.keys` becomes `Object.keys()`
* `.last` becomes `[*.length-1]`
* `.last(n)` becomes `.slice(*.length-1, *.length)`
* `.max` becomes `Math.max.apply(Math)`
* `.merge!` becomes `Object.assign()`
* `.min` becomes `Math.min.apply(Math)`
* `.nil?` becomes `== null`
* `.ord` becomes `charCodeAt(0)`
* `puts` becomes `console.log`
* `.replace` becomes `.length = 0; ...push.apply(*)`
* `.respond_to?` becomes `right in left`
* `.start_with?` becomes `.substring(0, arg.length) == arg`
* `.upto(lim)` becomes `for (var i=num; i<=lim; i+=1)`
* `.downto(lim)` becomes `for (var i=num; i>=lim; i-=1)`
* `.step(lim, n).each` becomes `for (var i=num; i<=lim; i+=n)`
* `.step(lim, -n).each` becomes `for (var i=num; i>=lim; i-=n)`
* `.strip` becomes `.trim`
* `.sub` becomes `.replace`
* `.to_f` becomes `parseFloat`
* `.to_i` becomes `parseInt`
* `.to_s` becomes `.to_String`
* `.upcase` becomes `.toUpperCase`
* `[-n]` becomes `[*.length-n]` for literal values of `n`
* `[n...m]` becomes `.slice(n,m)`
* `[n..m]` becomes `.slice(n,m+1)`
* `[/r/, n]` becomes `.match(/r/)[n]`
* `"string" * length` becomes `new Array(length + 1).join("string")`
* `.sub!` and `.gsub!` become equivalent `x = x.replace` statements
* `.map!`, `.reverse!`, and `.select` become equivalent
  `.splice(0, .length, *.method())` statements
* `@foo.call(args)` becomes `this._foo(args)`
* `@@foo.call(args)` becomes `this.constructor._foo(args)`
* `Array(x)` becomes `Array.prototype.slice.call(x)`
* `delete x` becomes `delete x` (note lack of parenthesis)
* `setInterval` and `setTimeout` allow block to be treated as the
   first parameter on the call
* for the following methods, if the block consists entirely of a simple
  expression (or ends with one), a `return` is added prior to the
  expression: `sub`, `gsub`, `any?`, `all?`, `map`, `find`, `find_index`.
* New classes subclassed off of `Exception` will become subclassed off
  of `Error` instead; and default constructors will be provided
* `loop do...end` will be replaced with `while (true) {...}`
