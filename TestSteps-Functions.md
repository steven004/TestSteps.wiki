## pre-defined pass/fail functions
[ok](https://github.com/steven004/TestSteps/wiki/TestSteps-Functions#okcond-passdescnone-faildescnone), [fail](https://github.com/steven004/TestSteps/wiki/TestSteps-Functions#okcond-passdescnone-faildescnone), [eq](https://github.com/steven004/TestSteps/wiki/TestSteps-Functions#eqo1-o2-passdesc-faildesc), ne, gt, lt, le, ge, match, unmatch, has, hasnt

### ok(cond, passdesc=None, faildesc=None)
pass if cond is 0, None, or considered as True, otherwise fail. passdesc is logged when pass, or faildesc is logged
The pass criteria can be set using ReturnPassSet function. 
When passdesc is None, it logs Cond's value when passed, if faildesc is None, it logs Cond's value or passdesc when fail. 

### fail(desc='')
always fail, and log desc

### eq(o1, o2, passdesc='', faildesc='')
pass if o1 == o2, otherwise fail. 
log "value(o1) == value(o2)?" when passdesc and faildesc are not defined. Or log passdesc/faildesc when pass/fail

 


