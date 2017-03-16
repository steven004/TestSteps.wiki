[ok](https://github.com/steven004/TestSteps/wiki/TestSteps-Functions#okcond-passdescnone-faildescnone), [fail](https://github.com/steven004/TestSteps/wiki/Predefined-pass-fail-functions#faildesc), [match](https://github.com/steven004/TestSteps/wiki/Predefined-pass-fail-functions#matcho1-o2-passdesc-faildesc), [unmatch](https://github.com/steven004/TestSteps/wiki/Predefined-pass-fail-functions#unmatcho1-o2-passdesc-faildesc), [has](https://github.com/steven004/TestSteps/wiki/Predefined-pass-fail-functions#haso1-o2-passdesc-faildesc), [hasnt](https://github.com/steven004/TestSteps/wiki/Predefined-pass-fail-functions#hasnto1-o2-passdesc-faildesc), [eq](https://github.com/steven004/TestSteps/wiki/Predefined-pass-fail-functions#eqo1-o2-passdesc-faildesc), [ne](https://github.com/steven004/TestSteps/wiki/Predefined-pass-fail-functions#neo1-o2-passdesc-faildesc), [gt](https://github.com/steven004/TestSteps/wiki/Predefined-pass-fail-functions#gto1-o2-passdesc-faildesc), [lt](https://github.com/steven004/TestSteps/wiki/Predefined-pass-fail-functions#lto1-o2-passdesc-faildesc), [ge](https://github.com/steven004/TestSteps/wiki/Predefined-pass-fail-functions#geo1-o2-passdesc-faildesc), [le](https://github.com/steven004/TestSteps/wiki/Predefined-pass-fail-functions#leo1-o2-passdesc-faildesc)


### ok(cond, passdesc=None, faildesc=None)
pass if cond is 0, None, or considered as True, otherwise fail. passdesc is logged when pass, or faildesc is logged
The pass criteria can be set using ReturnPassSet function. 

When passdesc is None, it logs Cond's value when passed, if faildesc is None, it logs Cond's value or passdesc when fail.  

### fail(desc='')
always fail, and log desc  

### match(o1, o2, passdesc='', faildesc='')
pass if o1 match o2, otherwise fail. Here o2 is a regular expression, match is to search o1 to see if return True. 

log "value(o1) =~ value(o2)?" when passdesc and faildesc are not defined. Or log passdesc/faildesc when pass/fail
```
# Example
from test_steps import match
match("Writing test scripts is not easy", "(test|development).scripts") 
# pass, log "Writing test scripts is not easy" =~ "(test|development).scripts" 
```  

### unmatch(o1, o2, passdesc='', faildesc='')
pass if o1 unmatch o2, otherwise fail. Here o2 is a regular expression, unmatch is to search o1 to see if return False.

log "value(o1) !~ value(o2)?" when passdesc and faildesc are not defined. Or log passdesc/faildesc when pass/fail   


### has(o1, o2, passdesc='', faildesc='')
pass if o2 in o2, otherwise fail. Here O1 could be a string, a list, or a dictionary, o2 could be a string or an item is a list or key in a dictionary. 

log "value(o1) => value(o2)?" when passdesc and faildesc are not defined. Or log passdesc/faildesc when pass/fail
```
# Example
from test_steps import has
has("Writing test scripts is not easy", "test") 
# pass, log "Writing test scripts is not easy" => "test" 
has(['shanghai', 'beijing', 'chengdu'], "wuhan") 
# fail, log ['shanghai', 'beijing', 'chengdu'] => "wuhan" ? 
```   

### hasnt(o1, o2, passdesc='', faildesc='')
pass if not o2 in o2, otherwise fail. Here O1 could be a string, a list, or a dictionary, o2 could be a string or an item is a list or key in a dictionary. 

log "value(o1) !> value(o2)?" when passdesc and faildesc are not defined. Or log passdesc/faildesc when pass/fail   


### eq(o1, o2, passdesc='', faildesc='')
pass if o1 == o2, otherwise fail. 

log "value(o1) == value(o2)?" when passdesc and faildesc are not defined. Or log passdesc/faildesc when pass/fail   

### ne(o1, o2, passdesc='', faildesc='')
pass if o1 != o2, otherwise fail. 

log "value(o1) != value(o2)?" when passdesc and faildesc are not defined. Or log passdesc/faildesc when pass/fail   
 
### gt(o1, o2, passdesc='', faildesc='')
pass if o1 > o2, otherwise fail. 

log "value(o1) > value(o2)?" when passdesc and faildesc are not defined. Or log passdesc/faildesc when pass/fail   

### lt(o1, o2, passdesc='', faildesc='')
pass if o1 < o2, otherwise fail. 

log "value(o1) < value(o2)?" when passdesc and faildesc are not defined. Or log passdesc/faildesc when pass/fail   

### ge(o1, o2, passdesc='', faildesc='')
pass if o1 >= o2, otherwise fail. 

log "value(o1) >= value(o2)?" when passdesc and faildesc are not defined. Or log passdesc/faildesc when pass/fail   

### le(o1, o2, passdesc='', faildesc='')
pass if o1 <= o2, otherwise fail. 

log "value(o1) <= value(o2)?" when passdesc and faildesc are not defined. Or log passdesc/faildesc when pass/fail   
