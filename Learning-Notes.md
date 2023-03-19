Welcome to the jetpack-compose-learning wiki!

Error:

```
[Type 'State<List<User>?>' has no method 'getValue(Nothing?, KProperty<*>)' and thus it cannot serve as a delegate](https://stackoverflow.com/questions/63875411/type-statelistuser-has-no-method-getvaluenothing-kproperty-and-t)
```

this happens when I was trying to change 

```
var name = remember ( mutableStateOf ("") )
```

to literal value using `by` keyword, so later when I want to get or set the value of name, it's as easy as:

```
// getter
$name

// setter
name = newVal;
```

so, using by keyword:

```
var name by remember { mutableStateOf("") } // initialise name using empty string
```

it will throw error:

```
Type 'State<List<User>?>' has no method 'getValue(Nothing?, KProperty<*>)' and thus it cannot serve as a delegate
```

Reason: 

the `getValue` is not imported correctly, on the import section, add:

```
import androidx.compose.runtime.*

```