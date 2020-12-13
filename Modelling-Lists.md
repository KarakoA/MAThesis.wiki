All cases in one
```vue
<ul>
  <li id="problemsList" v-for="problem in problems" :key="problem.id">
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

`Read`
- the whole list
- a single element
- iterate

`Write`
- replace the whole list
- replace/update a single element
- iterate while replacing/updating