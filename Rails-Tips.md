### Constructing parameters in controller tests

Arrays: 

```
put :update, post_ids: [123, 124]
=> post_ids[]=123&post_ids=124
```

Nested arrays:

```
put :update, comment_ids: {'123' => [4120, 4121]}
=> comment_ids[123]=4120&comment_ids[123]=4121
```