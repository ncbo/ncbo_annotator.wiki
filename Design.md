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
   { 9876543210 => { term1 => "syn,ACR1" , term2 => "alt,ACR2" }
```

This is a hash where the keys are the hash IDs and the value is another hash where the keys are term IDs and the value is a syn/alt flag and the ontology acronym. Just a simple comma separated string would be a good approach to optimize performance--no JSON here. For `mgrep` we need another hash that maps the label with hash number:

```
   9876543210 => "melanoma"
```


Redis seems like a suitable backend for this. We can have two tables:

1. IdMappingTable: one for the ID to label mapping and another for ID/
2. IdHashTable: 

To record the data one can run the following operation:

```
SET   987654321 "melanoma"
HMSET 987654321 term1 "syn,acr1" term2 "alt,acr2"
```

For retrieval:

```
HKEYS 987654321 #term1, term2: for when the request does not filter on type of label or ontology. 
```
```
HGETALL 987654321 #returns the complete hash. It can be use to filter on type of label and/or ontology.
```

`mgrep` often annotates hundreds of terms so we must batch these look-ups. The redis protocol allows [pipelining](http://redis.io/topics/pipelining). The ruby client supports this protocol:

```
redis.pipelined do
  redis.hgetall "987654321"
  redis.hgetall "999999999"
  #(...)
  redis.hgetall "000000000"
end
```

In this way the client will only send one command to the redis server.

Some [more tricks here](http://mrdanadams.com/2012/pipeline-redis-commands-ruby/)

### MGREP Dictionary

It would be built out the redis server. Traverse all keys and append a line into dictionary file:
```
987654321 "melanoma"
...
000000000 "label 0"
```
 
###Incremental updates

Every time me parse an ontology we can update the redis server with the new labels. Once every day we can regenerate the `mgrep` dictionary and restart the `mgrep` servers.

Deleting old terms becomes more complicated. If generating the redis cache from the triple store is fast enough we can just repopulated entirely the redis server data once a week. 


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
