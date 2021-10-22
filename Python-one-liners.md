Python one-liners

## for loop and add to list

* Before
```
res = []
for i in range(10):
    res.append(i)
```
* After
```
res = [i for i in range(10)]
```

## nested for loop and add to list

* Before
```
res = []
for x in range(3):
    for y in range(5):
        res.append((x,y))
```
* After
```
res = [(x,y) for x in range(3) for y in range(5)]
```

## for loop with if

* Before
```
res = []
for i in range(10):
    if res > 3:
       res.append(i)
```
* After
```
res = [i for i in range(10) if i > 3]
```


## Check key exists and adds value when key exists

* Before
```
target = {}
...
if "branch" not in target:
    target["branch"] = []
target["branch"].append(something)
```
* After
```
target = {}
...
target.setdefault("branch", []).append(something)
```