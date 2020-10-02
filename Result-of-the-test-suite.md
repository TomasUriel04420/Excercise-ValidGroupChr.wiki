## Result of the test suite

* Test 1: null
* Test 1 result: false
* Test 2: 
* Test 2 result: false
* Test 3: }
* Test 3 result: false
* Test 4: {
* Test 4 result: false
* Test 5: ()
* Test 5 result: true
* Test 6: )(
* Test 6 result: false
* Test 7: []
* Test 7 result: true
* Test 8: {}
* Test 8 result: true
* Test 9: ()()
* Test 9 result: true
* Test 10: [][]
* Test 10 result: true
* Test 11: {}{}
* Test 11 result: true
* Test 12: {}[]()
* Test 12 result: true
* Test 13: ([{}])
* Test 13 result: true
* Test 14: [{()}]
* Test 14 result: true
* Test 15: {([])}
* Test 15 result: true
* Test 16: {([})]
* Test 16 result: false
* Test 17: {([]}
* Test 17 result: false
* Test 18: [{()}
* Test 18 result: false
* Test 19: {([])}()[{()}]
* Test 19 result: true
* Test 20: {([])})[{()}]
* Test 20 result: false
* Test 21: {([)}()[{()}]
* Test 21 result: false
* Test 22: {([])}(){()}]
* Test 22 result: false
* Test 23: a+(c-d)
* Test 23 result: true
* Test 24: e/[3*{f-1}]
* Test 24 result: true
* Test 25: (g+h)*{(i/j)-3}
* Test 25 result: true
* Test 26: e/[3*f-1}]
* Test 26 result: false
* Test 27: {([])}()[{()}]{([])}()[{()}]{([])}()[{()}]{([])}()[{()}]{([])}()[{()}]{([])}()[{()}]
* Test 27 result: true
* Test 28: {([])}()[{()}]{([])}()[{()}]{([])}()[{)}]{([])}()[{()}]{([])}()[{()}]{([])}()[{()}]
* Test 28 result: false
* Test 29: {([])}()[{()}]}{([])}()[{()}]{([])}()[{()}]{()])}()[{()}]{([])}()[{()}]{([])}()[{()}]
* Test 29 result: false
