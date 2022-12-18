# Introduction

I personally found it a little difficult to find my whole setup, and so want to share it here for others getting started.
Usually i develop straight up rails apps, and then go to js, or nowadays vue, to make something dynamic. Not the normal crud stuff or forms, but small apps, usually on one page. Good examples of this have been

- adding a dynamic graph for report page
- multiple tabs that communicate between each other
- tables (or collections) that can be sorted and filtered with immediate response
- 3d models that change shape through sliders

I usually use haml, which makes the html so much smaller and nesting mistakes impossible (i encourage everyone to try) but will also describe how to do it not quite so easily in an erb project.

# Setup

The whole setup consists of a few pieces that work very well together. One could call it based on a component idea, a bit like the new tailwind philosophy, get everything in your page.
 
## Get Vue

I usually use vue, it is a great fit in that it has no opinions about your app. And with it's easy to learn reactive features, it makes even slightly more complicated apps a breeze. Because it keeps all the data in all the places you use it, consistent, and re-renders.

Off course a lot of below will work without, but that's what i use and i suggest it. Also i suggest going with the cdn script tag to get started quickly. It's usually only one ow two pages (for starters), not worth bothering the asset pipeline (or import maps)
```
    %script{:src => "https://cdn.jsdelivr.net/npm/vue@2/dist/vue.js"}
```

## use ruby2js filter

I use the haml `ruby2js` filter, usually at the bottom of the page. This is what i would call that component idea. And indeed you can code vue component like this. I usually have apps though, but tables or sliders i have made into components this way, see below.


```ruby

:ruby2js
  class Images < Vue
    options el: '.images'
    def initialize
      @this_will_end_up = "as vue data"
    end
    def filter_and_sort #this is a reactive method
    ....
```

The example targets the `.images` div, under which you can now build the app. Any ruby sinatnce valiables become part of the vue apps data. In above example i need to iterate over images, like so

```

  .grid.grid-cols-6.gap-4.m-8
    .flex.flex-col.border.border-gray-100.rounded.image_box{"v-for": "image in filter_and_sort"}
```

If the method relies on instance variables, Vue will re-render the loop (the `v-for` ) if you change any of the variables. Eg a sort link would look like this:
```

  %a{ "@click" => "sort_by = 'name';sort_dir = 1" , href: "#" ,
     ":class" => "{'bg-cyan-100': sort_dir == 1 && sort_by == 'name'}"}
   ...
```

The vue magic here is that just by changing the `sort_dir` variable, upon which the `filter_and_sort` method relies, vue will rerender correctly

## use ruby and vue together 

We have to remember the life cycle of the page here. The template is rendered by ruby/haml on the server **first**.
And then Vue renders the result on the client.

This means we can partially generate the code Vue sees. For the sorting link above, i actually loop over the sorting keys in ruby and the link then look like this:
```

    - ["name" , "created" , "size" , "ratio"].each do |ruby_sort_key|
        %a{ "@click" => "sort_by = '#{ruby_sort_key}';sort_dir = 1" , href: "#" ,
            ":class" => "{'bg-cyan-100': sort_dir == 1 && sort_by == '#{ruby_sort_key}'}"}

```
 This way four sorting keys are generated. (details omitted off course)

## Inject data through ruby

Now off course we will need some data for the Vue app to work with. And one could be tempted to make a rest endpoint to serve that.
But it is much easier to embed the data in the template when it is served.

Since the right controller is serving the page already, we can just prepare dat in the controller (usually basic data structures) and add the data as json straight into the app. So for a controller action like this:

```

    def index
      @image_data = @images.collect{|i|
        data = i.attributes.dup
        data[:url] = view_context.asset_path(i.asset_name)
        data[:link] = view_context.image_url(i.id)
       ...
``` 

We then have `image_data` available that we can pass to the app like this:

```

:ruby2js
  class Images < Vue
    def initialize
      @image_data = #{@image_data.to_json.html_safe}
```

Now the Vue app has the same data available as the rails template.
As shown above i usually massage the data a little to make it easier for the Vue app. Adding urls, formatting dates eg. Sometimes also folding data from several classes into one, for easier consumption by the Vue app.

### Rabl as icing

When this data transformation gets a little much, the controller becomes a little messy. In those cases the icing is a gem called rabl.
This let's you write rabl templates, eg like this:
```
collection @products
attributes :id , :name , :inventory, :stock_level, :cost ,
           :scode , :position , :pack_unit
node :stock_diff do |product|
  product.inventory - product.stock_level
end

```
where you pick and choose the data that gets sent. And the best part it is then really easy to pass to the app, eg like this:
```

  class ProductMethods < Vue
    def initialize
      @products = #{ render( partial: "products.json").html_safe }
```
Where the `products.json` is our rabl template (above) with filename `products.json.rabl`

## Components

It is possible to write Vue components with this approach. For larger apps, or when elements need reusing, that is off course the way to go.
To do this, the syntax changes slightly. The template needs to start like this: 
```

%script{'type'=>"text/x-template", id: 'table-component'}
  %table.table.table-striped.table-sm
  .. normal haml from here on
```

And also the code section is slightly different, if i remember correctly the class name needs to end in Component like so:

```
:ruby2js
  class TableComponent < Vue
    template "#table-component"
    props [:columns, :table_data ,:column_order]
    def initialize
      @sortOrders , @queries , @sortKey = {} , {} , ""

```
So there is no `el` on component but `template` instead. Also it declares the incoming data as `props`, but it's own in the initialize as before.

To use such a component you will need to render the partial where it lives into the main template, eg:
```

=render "components/table"

```
And then use the component like this:
```

    %table-component{ ":columns": "product_columns" ,
                      ":table_data": "products",
                      ":column_order": "product_order"}
      %template{ slot: "name" , "slot-scope" => "row"}
        %a{ ":href" => "'/products/' + row.object.id"}
          {{row.object.name}}
```

As you can see even slots work. Slots are spaces in the component that are filled by the instantiater of the component. Very handy.

## Erb alternatives

So as this is all for haml, i try to present some alternatives, though i must admit i have not tried them out.

Small apps you could probably write as js into the erb template.

Or you can use the sprockets integration to write rbs in your asset directory. For large apps (many files) i have done this.

I would still use the passing of data inside the template, just inside a script tag

# Summary

As a quick summary, to get highest code desity whle maintaining understandable code:
* Combine template and code in one file
* ideally use haml and ruby2js filter
* with vue and ruby2js vue filter (vue 2 only)
' pass data through the template, possibly with rabl partials

And there you have, i hope you enjoy as much as me.
 


