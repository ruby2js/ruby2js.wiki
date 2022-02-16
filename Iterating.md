Rubyists make extensive use of the enumerable module. Without a runtime, ruby2js can only provide so much of that goodness, and there are some things to look out for. BTW if you do use a library, like rubyjs, much more functionality is available.

But maybe a short foreword about blocks. Ruby passes a block that follows a method call to the method implicitly. JS uses anonymous function for the same thing. In Ruby, a return from a block, actually returns from the function. In JS, there is no block, so the anonymous function returns to the caller. 

Ruby2js tries to make the writing of JS easier, and so transforms blocks into function arguments. For the most part, because there is that return issue. Partly because of this, some transformations are different for the es2015 option.

### Each

`.each` becomes `.forEach` , so be mindful of returns

unless **es2015** is enabled, then

`.each` becomes `for of` and returns work again

### Map

Map to map

### Inject , only es2015

`.inject(0) { |injected, item| code }` becomes `reduce( function(injected,item){code} , 0)` 

### Hashes

hash.keys() to Object.keys(hash)

hash.each_key to Object.keys().forEach

hash.each_entry becomes Object.entries(hash).forEach with es2017

### for loops

Ruby for loop (who knew!) maps to js for loop

This may be used in case return is needed from the block

### other loops

* .upto(lim) becomes for (var i=num; i<=lim; i+=1)
* .downto(lim) becomes for (var i=num; i>=lim; i-=1)
* .step(lim, n).each becomes for (var i=num; i<=lim; i+=n)
* .step(lim, -n).each becomes for (var i=num; i>=lim; i-=n)

