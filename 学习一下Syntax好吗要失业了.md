### Primitive type& String
Convert int <-> String
<br> e.x. ```str[index++] = String.valueOf(i);```
<br> e.x. ```Integer.parseInt(s);```

Split String
<br> e.x. ```for (String temp : path.split("/"))```
(//ab/c/../) --> ("","ab","c","..")

### Array& ArrayList
ArrayList Initialization
<br> e.x. ```List<String> supplierNames = Arrays.asList("sup1", "sup2", "sup3");```

### HashTable
HashSet Initialization
<br> e.x. ```Set<String> skip = new HashSet<>(Arrays.asList("..",".",""));```

Add value to HashMap/HashSet
<br> e.x. ```List<String> list = map.getOrDefault(key, new ArrayList<String>());```

### Generic 
Need to use List<List<Integer>> graph in signature 
<br> e.x. ```private void buildGraph(List<List<Integer>> graph, int n, int[][] edges){...}```

