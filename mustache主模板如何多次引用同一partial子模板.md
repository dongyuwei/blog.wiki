同一partial子模板被主模板多次引用时，在主模板数据中，子模板的数据要提供不同数据上下文。
主模板( **main.mustache** )中对子模板的引用要限制在不同Sections Context下：
```
{{#dataContextA}}
    {{> partial.mustache}}
{{/dataContextA}}

{{#dataContextB}}
    {{> partial.mustache}}
{{/dataContextB}}

{{#dataContextC}}
    {{> partial.mustache}}
{{/dataContextC}}
```
 **partial.mustache** :
`hi,my name is: {{name}}`

 **主模板数据** 
```
{
   "dataContextA":{
      "name":"dongyuwei"
   },
   "dataContextB":{
      "name":"bigruby"
   },
   "dataContextC":{
      "name":"demo"
   }
}
```