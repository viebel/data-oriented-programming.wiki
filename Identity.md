## Identity
### Definition

**Identity** is a **stable** logical entity that humans or programs associate with a series of different **values** over **time**.

An identity is not the same as a name.

### Example

~~~clojure
(def john (atom nil))

(def john-state-on-march-2021
     {:age 42  
      :firstName "John"
      :lastName "Doe"})
  
(reset! john john-state-on-march-2021)
~~~

Let's describe exactly what happens in this code snippet in terms of name, identity, state and value:

1. `john` is a name that refers to an identity
1. The identity is represented as an [atom](https://clojuredocs.org/clojure.core/atom)
1. The map with the fields `age=42`, `firstName="John"` and `lastName="Doe"` is a value
1. After calling `(reset! john ...)`, the state of the identity referred by the name `john` is the map with the fields `age=42`, `firstName="John"` and `lastName="Doe"`.

### See also
[[State]], [[Value]]