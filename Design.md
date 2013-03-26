##Label IDs

With `mgrep` supporting a 64 bit key space we can just hash the label value to calculate its ID. This facilitates the process since we do not need to keep memory of an incremental value.

##Initial building the dictionary

```ruby
a
```

## Incremental update of the dictionary

```
a
```


## Triple Store Data for the annotator

The triple store uses a hierarchy of properties to differentiate between annotations on alt. labels, pref. labels or both:

```
ann:pref rdfs:subPropertyOf ann:label .
ann:alt rdfs:subPropertyOf ann:label .
```

Per label we save the following mappings:

```
ann_hash:654321 ann:pref <term/uri/1> .
ann_hash:123456 ann:alt <term/uri/1> .
```

* `654321` is the string hash for the pref. label value on term 1. 
* `123456` is the string hash for the alt. label value on term 1. 
