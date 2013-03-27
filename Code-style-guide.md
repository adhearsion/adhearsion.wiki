# Adhearsion Code Style Guide

Ruby is very flexible and will allow you to butcher all of the good things about its syntax in a large variety of ways. Here we'll present, by example, how to keep things nice.

## Parentheses
### Bad
  ```ruby
  foo.bar(a)
  ```
### Good
  ```ruby
  foo.bar a
  ```

### Bad
  ```ruby
  def bar a = {}
    ...
  end
  ```
### Good
  ```ruby
  def bar(a = {})
    ...
  end
  ```

## Statement modifiers
### Bad
  ```ruby
  if foo
    a = :bar
  end
  ```
### Good
  ```ruby
  a = :bar if foo
  ```

## Conditional assignment
### Bad
  ```ruby
  if foo
    a = :bar
  else
    a = :doo
  end
  ```
### Good
  ```ruby
  a = if foo
    :bar
  else
    :doo
  end
  ```
### Better
  ```ruby
  a = foo ? 10 : 100
  ```

## Whitespace
### Bad
  ```ruby
  foo.bar a,b,c
  ```
  ```ruby
  foo.bar( a,b,c )
  ```
  ```ruby
  foo.bar a ,b ,c
  ```
### Good
  ```ruby
  foo.bar a, b, c
  ```

***

### Bad
  ```ruby
  a=0
  ```
### Good
  ```ruby
  a = 0
  ```

***

### Bad
  ```ruby
  def foo(a=nil)
  end
  ```
### Good
  ```ruby
  def foo(a = nil)
  end
  ```

***

### Bad
  ```ruby
  {foo:'bar'}
  ```
  ```ruby
  {foo: 'bar'}
  ```
  ```ruby
  { foo:'bar' }
  ```
### Good
  ```ruby
  { foo: 'bar' }
  ```

## Boolean conditions
### Bad
  ```ruby
  puts "Hello" unless mary == nil
  ```
  ```ruby
  puts "Tiny" if foo == 0
  ```
### Good
  ```ruby
  puts "Hello" unless mary.nil?
  ```
  ```ruby
  puts "Tiny" if foo.zero?
  ```

## Double negatives
### Bad
  ```ruby
  foo = false
  if !foo
    ...do something...
  end
  ```
### Good
  ```ruby
  foo = false
  unless foo
    ...do something...
  end
  ```

***

### Bad
  ```ruby
  foo = false
  if !foo
    ...do something...
  else
    ...do something else...
  end
  ```
### Equally Bad
  ```ruby
  foo = false
  unless foo
    ...do something...
  else
    ...do something else...
  end
  ```
### Good
  ```ruby
  foo = false
  if foo
    ...do something else...
  else
    ...do something...
  end
  ```

***

### Bad
  ```ruby
  while !foo
    ...do something...
  end
  ```
### Good
  ```ruby
  until foo
    ...do something...
  end
  ```

## Many requires
### Bad
  ```ruby
  require 'foo'
  require 'bar'
  require 'doo'
  require 'dah'
  ```

### Good
  ```ruby
  %w{
    foo
    bar
    doo
    dah
  }.each { |f| require f }
  ```

## Empty classes
### Bad
  ```ruby
  class MyNewException < StandardError; end
  ```

### Good
  ```ruby
  MyNewException = Class.new StandardError
  ```

## Unnecessary Braces
### Bad
  ```ruby
  foo.bar 1, { foo: 'bar' }
  foo.bar({ foo: 'bar' })
  ```

### Good
  ```ruby
  foo.bar 1, foo: 'bar'
  foo.bar foo: 'bar'
  ```

## Unnecessary returns
### Bad
  ```ruby
  def blah(foo)
    if foo
      ...do something...
      return 1
    else
      return 2
    end
  end
  ```

### Good
  ```ruby
  def blah(foo)
    if foo
      ...do something...
      1
    else
      2
    end
  end
  ```

***

### Bad
  ```ruby
  def foo
    ...do something...
    return nil
  end
  ```

### Good
  ```ruby
  def foo
    ...do something...
    nil
  end
  ```

## Unnecessary conditionals
### Bad
  ```ruby
  def blah(foo)
    false if foo
  end
  ```

### Good
  ```ruby
  def blah(foo)
    !foo
  end
  ```

## Returning nil
### Bad
  ```ruby
  def foo
    return nil if something
    ...do something
  end
  ```

### Good
  ```ruby
  def foo
    return if something
    ...do something...
  end
  ```

## while true
### Bad
  ```ruby
  while true
    ...do something...
  end
  ```

### Good
  ```ruby
  loop do
    ...do something...
  end
  ```

## Consistent indenting
### Bad
  ```ruby
  a = :foo
  a1 = :bar
  doo = :dah
  ```

### Good
  ```ruby
  a   = :foo
  a1  = :bar
  doo = :dah
  ```

## Parallel assignment
### Bad
  ```ruby
  def initialize(a, b, c)
    @a = a
    @b = b
    @c = c
  end
  ```

### Good
  ```ruby
  def initialize(a, b, c)
    @a, @b, @c = a, b, c
  end
  ```

## JSON-style hash syntax

Preferred where it is readable. Don't mix syntax in a single hash.

### Good
  ```ruby
  foo bar: 'baz', doo: dah
  foo :bar => 'baz', 'doo' => dah
  ```

### Bad
  ```ruby
  foo bar: 'baz', 'doo' => dah
  ```