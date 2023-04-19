# Closure 
- special function without name
> {
> print("Hello")
> }

* Takes parameters and can return values
> 
{(parameters) -> returnType in 
//statements
}

- in is optional and used to separate return type with body of closure

example:
let greetUser = {(name:String) in
print("Hello there, \(name).")
}
greetUser("Sahiti")