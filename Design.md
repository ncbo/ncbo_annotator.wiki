##Label IDs

With `mgrep` supporting a 64 bit key space we can just hash the label value to calculate its ID. This facilitates the process since we do not need to keep memory of an incremental value.

##Dictionary
###First pass

Iterate over every last submission to generate the dictionary file. Class pagination should be used to be able to traverse all classes even in large ontologies. Some approximation of ruby code: 

```ruby
Ontology.all.each do |ont|
    #skip if summary only
    last = ont.last_submission
    begin
        class_page = Class.page submission: last, page: page, size: size
        class_page.each do |cls|
            generate_annotator_entry(cls)
        end
        page = class_page.next_page
    end while !page.nil?
end
```

The call `generate_annotator_entry` should record the mapping between labels (alt/pref) and their hashes. The following data structure would cover the requirements:

```
   { 9876543210 => [ (term1,syn), (term2,alt)  ] }
```

This is a hash where the keys are the hash IDs and the values are arrays of tuples `(termID, syn/alt)`.

###Incremental updates

```
a
```


## Triple Store Data for the annotator

The triple store uses a hierarchy of properties to differentiate between annotations on alt. labels, pref. labels or both:

```
ann:pref rdfs:subPropertyOf ann:label .
ann:alt rdfs:subPropertyOf ann:label .
```

Per label we save the following links between the hashes and the term IRIs:

```
ann_hash:654321 ann:pref <term/uri/1> .
ann_hash:123456 ann:alt <term/uri/1> .
```

* `654321` is the string hash for the pref. label value on term 1. 
* `123456` is the string hash for the alt. label value on term 1. 
