# Introduction

Graders are plain old ruby class that returns a positive or negative `Integer` given a string representing a description candidate. The return value of each graders will be added together to generate a final score in order for LinkThumbnailer to sort the description candidates between each other.

Here is an example of a basic grader:

```ruby
module LinkThumbnailer
  module Graders
    class Foo < ::LinkThumbnailer::Graders::Base

      def call(current_score)
        text.length > config.description_min_length ? 1 : -1
      end

    end
  end
end
```

There are a couple things to notice here:

- Graders **should** live in `LinkThumbnailer::Graders` namespace
- Graders **must** inherit from `LinkThumbnailer::Graders::Base`
- Graders **must** respond to one public method called `call` that takes one argument which is the current score (the current sum from all previous graders)
- Graders **must** return an `Integer` or a `Float`, positive or negative
- Graders' `call` method **must** receive one argument which is the current computed score for given description
- Graders have access to global and runtime configurations using a private method called `config`
- Graders have access to the scored description using a private method called `text`

When instantiating a new grader, it should receive a `LinkThumbnailer::Models::Description` instance. The `LinkThumbnailer::Graders::Base` class from which all graders should inherit give you access to the description `string` with the `text` private method. You can also access the `Nokogiri` node using the private `node` method.