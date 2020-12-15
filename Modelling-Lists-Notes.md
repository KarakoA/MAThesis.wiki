Minimum problem
```vue
<ul>
  <li id="problemsList" v-for="problem in problems" :key="problem.id">
      <span>{{ problem.a }}</span>
  </li>
</ul>
<span id="countRight"> {{ count_right }}</span>
<span id="firstAnswer"> {{problems[0].answer}} </span>
```

Minimum problem write
```vue
<ul>
  <li id="problemsList" v-for="problem in problems" :key="problem.id">
      <span>{{ problem.a }}</span>
  </li>
</ul>
<span id="countRight"> {{ count_right }}</span>
<button id="setFirstAnswer" @click="problems[0].answer = 5"/>
```

Minimum problem write same
```vue
<ul>
  <li id="problemsList" v-for="problem in problems" :key="problem.id">
      <span>{{ problem.a }}</span>
  </li>
</ul>
<span id="countRight"> {{ count_right }}</span>
<button id="setFirstA" @click="problems[0].a = 5"/>
```


Minimum problem write whole
```vue
<ul>
  <li id="problemsList" v-for="problem in problems" :key="problem.id">
      <span>{{ problem.a }}</span>
  </li>
</ul>
<span id="countRight"> {{ count_right }}</span>
<button id="setFirst" @click="problems[0] = {answer: 0, a:2, b:2}"/>
```

Minimum problem write multiple
```vue
<ul>
  <li id="problemsList" v-for="problem in problems" :key="problem.id">
      <span>{{ problem.a }}</span>
  </li>
</ul>
<span id="countRight"> {{ count_right }}</span>
<button id="setAllA" @click="for (problem: problems) problem.a = 2"/> <!--pseudocode-->
<button id="setFirstA" @click="problems[0].a = 5"/>
```

NOTE is it possible to write partial while recreating?
if just assigning property - props updated
don't think so
```js
 data() {
    return {
      problems: [{a:1, answer:1}, {a:2, answer:3}, {a:3, answer:undefined}],
      count_right: 0,
    };
```
All problems in one as code TODO
//inside span if(X) enabled 
```vue
<ul>
  <li id="problemsList" v-for="problem in problems" :key="problem.id"> <--! -->
    <div>
      <span>{{ problem.a }}</span> + <span> {{ problem.b }}</span> =
      <span><input v-model="problem.answer" /></span>
    </div>
  </li>
</ul>
<span> {{ count_right }}</span>
<span> {{problems[0].answer}} </span> <!-- accessing element from the list-->
```
with context
```js
  data() {
    return {
      problems: [], //e.g. {a:0, b:0, c:0, answer: undefined}
      count_right: 0,
    };
  },
```
Types of access:

`Read` (R)
1. the whole list
2. a single element
3. iterate

`Write` (W)
1. replace the whole list
2. replace/update a single element
3. iterate while replacing/updating


Other issues:
##### Encoding the entries inside the list (v-for)

A) a_i

Problems:
- loses precision between them potentially

B) a1, a2, ... up to actual number on screen

Problems: 
- what if none at start?

##### What is expected?

Only relations between tags for BDD
so basically care only about how `problemsList.a` interacts. This can be directly derived from a) or merged based on b). Merging would allow for differentiation and modelling based on subtypes e.g. Ai -> [Ai_even, Ai_odd ]. Problem - not visible to user. Could model things like 
L[0] = X from outside and reflect that as [Ai_first, Ai_other]. Ai_first is a subtype of Ai_other, so it has the same edges Ai_other has + the Ai_first edge


"Based on static code" or "Based on snapshot of code"
"folded" (combine to common index) or "unfolded" (every entity, no generalization)

Problem of access of only parts, also solved by this 'subtype' modelling


Generalize either way
If A) subtypes

If B) try to merge a_1, a_2, a_3 based on how they are accessed. If all have the same, merge to one, else create subcategories.