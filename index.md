# Welcome to LVM wiki documentation

## Data types (v0.5.0):

| struct                        | typedef                       | pointer to struct               | pointer to pointer to struct |
|-------------------------------|-------------------------------|---------------------------------|------------------------------|
| [gc_s](./gc_s.md)             | [gc_t](./gc_s.md)             | [\*gc_p](./gc_s.md)             | [\*\*gc_pp](./gc_s.md)       |
| [text_s](./text_s.md)         | [text_t](./text_t.md)         | [\*text_p](./text_s.md)         | [\*\*text_pp](./text_s.md)   |
| [token_s](./token_s.md)       | [token_t](./token_s.md)       | [\*token_p](token_s.md)         | N\/A                         |
| [function_s](./function_s.md) | [function_t](./function_s.md) | [\*function_p](./function_s.md) | N\/A                         |
| [closure_s](./closure_s.md)   | [closure_t](./closure_s.md)   | [\*closure_p](./closure_s.md)   | N\/A                         |
| [list_s](./list_s.md)         | [list_t](./list_s.md)         | [\*list_p](./list_s.md)         | N\/A                         |
| [vector_s](./vector_s.md)     | [vector_t](./vector_s.md)     | [\*vector_p](./\*vector_s.md)   | N\/A                         |
| [hashmap_s](./hashmap_s.md)   | [hashmap_t](./hashmap_s.md)   | [\*hashmap_p](./hashmap_s.md)   | N\/A                         |
| [env_s](./env_s.md)           | [env_t](./env_s.md)           | [\*env_p](./env_s.md)           | [\*\*env_pp](./env_s.md)     |
| [error_s](./error_s.md)       | [error_t](./error_s.md)       | [\*error_p](./error_s.md)       | N\/A                         |
| [comment_s](./comment_s.md)   | [comment_t](./comment_s.md)   | [\*comment_p](./*comment_s.md)  | N\/A                         |
| [mal_s](./mal_s.md)           | [mal_t](./mal_s.md)           | [\*mal_p](./mal_s.md)           | [\*\*mal_pp](./mal_s.md)     |
| [lvm_s](./lvm_s.md)           | [lvm_t](./lvm_s.md)           | [\*lvm_p](./lvm_s.md)           | [\*\*lvm_pp](./lvm_s.md)     |

---

## Functions (v0.5.0):

### [text_p](./text_s.md) [text_make](./text_s.md)([lvm_p](./lvm_s.md) this, [char *](./std.md)str);
### [text_p](./text_s.md) [text_append](./text_s.md)([lvm_p](./lvm_s.md) this, [text_p](./text_s.md) text, [char](./std.md) item);
### [text_p](./text_s.md) [text_concat](./text_s.md)([lvm_p](./lvm_s.md) this, [text_p](./text_s.md) text, [char *](./std.md)item);
### [text_p](./text_s.md) [text_concat_text](./text_s.md)([lvm_p](./lvm_s.md) this, [text_p](./text_s.md) text, [text_p](./text_s.md) item);
### [text_p](./text_s.md) [text_offset](./text_s.md)([lvm_p](./lvm_s.md) this, [text_p](./text_s.md) text, [size_t](./std.md) offset);
### [text_p](./text_s.md) [text_escape](./text_s.md)([lvm_p](./lvm_s.md) this, [text_p](./text_s.md) text);
### [text_p](./text_s.md) [text_unescape](./text_s.md)([lvm_p](./lvm_s.md) this, [text_p](./text_s.md) text);
### [text_p](./text_s.md) [text_make_integer](./text_s.md)([lvm_p](./lvm_s.md) this, [long](./std.md) item);
### [text_p](./text_s.md) [text_make_decimal](./text_s.md)([lvm_p](./lvm_s.md) this, [double](./std.md) item);
### [long](./std.md) [text_to_integer](./text_s.md)([lvm_p](./lvm_s.md) this, [text_p](./text_s.md) p);
### [double](./std.md) [text_to_decimal](./text_s.md)([lvm_p](./lvm_s.md) this, [text_p](./text_s.md) p);
### [int](./std.md) [text_cmp](./text_s.md)([lvm_p](./lvm_s.md) this, [text_p](./text_s.md) text, [char *](./std.md)item);
### [int](./std.md) [text_cmp_text](./text_s.md)([lvm_p](./lvm_s.md) this, [text_p](./text_s.md) text, [text_p](./text_s.md) item);
### [size_t](./std.md) [text_hash_fnv_1a](./text_s.md)([lvm_p](./lvm_s.md) this, [text_p](./text_s.md) p);
### [size_t](./std.md) [text_hash_jenkins](./text_s.md)([lvm_p](./lvm_s.md) this, [text_p](./text_s.md) p);
### [text_p](./text_s.md) [text_display_position](./text_s.md)([lvm_p](./lvm_s.md) this, [token_p](./token_s.md) token, [char *](./std.md)text);
### [char *](./std.md)[text_str](./text_s.md)([lvm_p](./lvm_s.md) this, [text_p](./text_s.md) text);
### [void](./std.md) [text_free](./text_s.md)([lvm_p](./lvm_s.md) this, [gc_p](./gc_s.md) text);
### [bool](./std.md) [error_make](./error_s.md)([lvm_p](./lvm_s.md) this);
### [text_p](./text_s.md) [error_append](./error_s.md)([lvm_p](./lvm_s.md) this, [error_type](./error_s.md) type, [text_p](./text_s.md) text);
### [text_p](./text_s.md) [error_collapse](./error_s.md)([lvm_p](./lvm_s.md) this);
### [void](./std.md) [error_free](./error_s.md)([lvm_p](./lvm_s.md) this, [gc_p](./gc_s.md) gc);
### [bool](./std.md) [comment_make](./comment_s.md)([lvm_p](./lvm_s.md) this);
### [text_p](./text_s.md) [comment_append](./comment_s.md)([lvm_p](./lvm_s.md) this, [text_p](./text_s.md) text);
### [text_p](./text_s.md) [comment_collapse](./comment_s.md)([lvm_p](./lvm_s.md) this);
### [void](./std.md) [comment_free](./comment_s.md)([lvm_p](./lvm_s.md) this, [gc_p](./gc_s.md) gc);
### [function_p](./function_s.md) [function_make](./function_s.md)([lvm_p](./lvm_s.md) this, [mal_p](./mal_s.md) (*definition)([lvm_p](./lvm_s.md) this, [mal_p](./mal_s.md) params), [text_p](./text_s.md) name);
### [void](./std.md) [function_free](./function_s.md)([lvm_p](./lvm_s.md) this, [gc_p](./gc_s.md) gc);
### [closure_p](./closure_s.md) [closure_make](./closure_s.md)([lvm_p](./lvm_s.md) this, [env_p](./env_s.md) env, [mal_p](./mal_s.md) parameters, [mal_p](./mal_s.md) definition, [mal_p](./mal_s.md) more);
### [text_p](./text_s.md) [closure_text](./closure_s.md)([lvm_p](./lvm_s.md) this, [closure_p](./closure_s.md) closure);
### [mal_p](./mal_s.md) [closure_parameters](./closure_s.md)([lvm_p](./lvm_s.md) this, [mal_pp](./mal_s.md) params, [mal_pp](./mal_s.md) more);
### [void](./std.md) [closure_free](./closure_s.md)([lvm_p](./lvm_s.md) this, [gc_p](./gc_s.md) gc);
### [list_p](./list_s.md) [list_make](./list_s.md)([lvm_p](./lvm_s.md) this, [size_t](./std.md) init);
### [bool](./std.md) [list_append](./list_s.md)([lvm_p](./lvm_s.md) this, [list_p](./list_s.md) list, [mal_p](./mal_s.md) mal);
### [text_p](./text_s.md) [list_text](./list_s.md)([lvm_p](./lvm_s.md) this, [list_p](./list_s.md) list);
### [text_p](./text_s.md) [list_more_text](./list_s.md)([lvm_p](./lvm_s.md) this, [list_p](./list_s.md) list, [mal_p](./mal_s.md) more);
### [list_p](./list_s.md) [list_offset](./list_s.md)([lvm_p](./lvm_s.md) this, [list_p](./list_s.md) original, [size_t](./std.md) offset);
### [list_p](./list_s.md) [list_params](./list_s.md)([lvm_p](./lvm_s.md) this, [list_p](./list_s.md) original);
### [mal_p](./mal_s.md) [list_find](./list_s.md)([lvm_p](./lvm_s.md) this, [list_p](./list_s.md) list, [mal_p](./mal_s.md) symbol);
### [mal_p](./mal_s.md) [list_equal](./list_s.md)([lvm_p](./lvm_s.md) this, [list_p](./list_s.md) list0, [list_p](./list_s.md) list1);
### [void](./std.md) [list_free](./list_s.md)([lvm_p](./lvm_s.md) this, [gc_p](./gc_s.md) list);
### [vector_p](./vector_s.md) [vector_make](./vector_s.md)([lvm_p](./lvm_s.md) this, [size_t](./std.md) init);
### [bool](./std.md) [vector_append](./vector_s.md)([lvm_p](./lvm_s.md) this, [vector_p](./vector_s.md) vector, [mal_p](./mal_s.md) mal);
### [mal_p](./mal_s.md) [vector_equal](./vector_s.md)([lvm_p](./lvm_s.md) this, [vector_p](./vector_s.md) vector0, [vector_p](./vector_s.md) vector1);
### [list_p](./list_s.md) [vector_list](./vector_s.md)([lvm_p](./lvm_s.md) this, [vector_p](./vector_s.md) vector);
### [void](./std.md) [vector_free](./vector_s.md)([lvm_p](./lvm_s.md) this, [gc_p](./gc_s.md) vector);
### [hashmap_p](./hashmap_s.md) [hashmap_make](./hashmap_s.md)([lvm_p](./lvm_s.md) this, [size_t](./std.md) init);
### [bool](./std.md) [hashmap_set](./hashmap_s.md)([lvm_p](./lvm_s.md) this, [hashmap_p](./hashmap_s.md) hashmap, [mal_p](./mal_s.md) key, [mal_p](./mal_s.md) value);
### [bool](./std.md) [hashmap_get](./hashmap_s.md)([lvm_p](./lvm_s.md) this, [hashmap_p](./hashmap_s.md) hashmap, [mal_p](./mal_s.md) key, [mal_pp](./mal_s.md) value);
### [bool](./std.md) [hashmap_get_by_text](./hashmap_s.md)([lvm_p](./lvm_s.md) this, [hashmap_p](./hashmap_s.md) hashmap, [text_p](./text_s.md) key, [mal_pp](./mal_s.md) value);
### [bool](./std.md) [hashmap_append](./hashmap_s.md)([lvm_p](./lvm_s.md) this, [hashmap_p](./hashmap_s.md) hashmap, [mal_p](./mal_s.md) mal);
### [text_p](./text_s.md) [hashmap_text](./hashmap_s.md)([lvm_p](./lvm_s.md) this, [hashmap_p](./hashmap_s.md) hashmap);
### [mal_p](./mal_s.md) [hashmap_equal](./hashmap_s.md)([lvm_p](./lvm_s.md) this, [hashmap_p](./hashmap_s.md) hashmap0, [hashmap_p](./hashmap_s.md) hashmap1);
### [void](./std.md) [hashmap_free](./hashmap_s.md)([lvm_p](./lvm_s.md) this, [gc_p](./gc_s.md) hashmap);
### [env_p](./env_s.md) [env_make](./env_s.md)([lvm_p](./lvm_s.md) this, [env_p](./env_s.md) outer, [list_p](./list_s.md) symbols, [list_p](./list_s.md) exprs, [mal_p](./mal_s.md) more, [size_t](./std.md) init);
### [bool](./std.md) [env_set](./env_s.md)([lvm_p](./lvm_s.md) this, [env_p](./env_s.md) env, [mal_p](./mal_s.md) key, [mal_p](./mal_s.md) value);
### [bool](./std.md) [env_get](./env_s.md)([lvm_p](./lvm_s.md) this, [env_p](./env_s.md) env, [mal_p](./mal_s.md) key, [mal_pp](./mal_s.md) value);
### [bool](./std.md) [env_get_by_text](./env_s.md)([lvm_p](./lvm_s.md) this, [env_p](./env_s.md) env, [text_p](./text_s.md) key, [mal_pp](./mal_s.md) value);
### [text_p](./text_s.md) [env_text](./env_s.md)([lvm_p](./lvm_s.md) this, [env_p](./env_s.md) env);
### [void](./std.md) [env_free](./env_s.md)([lvm_p](./lvm_s.md) this, [gc_p](./gc_s.md) env);:
### [char *](./std.md)[strdup](./lvm_s.md)([char *](./std.md)str);
### [char *](./std.md)[strndup](./lvm_s.md)([char *](./std.md)str, [size_t](./std.md) n);
### [char *](./std.md)[readline](./lvm_s.md)([lvm_p](./lvm_s.md) this, [char *](./std.md)prompt);
### [char](./std.md) [tokenizer_peek](./lvm_s.md)([lvm_p](./lvm_s.md) this);
### [char](./std.md) [tokenizer_peek_next](./lvm_s.md)([lvm_p](./lvm_s.md) this);
### [char](./std.md) [tokenizer_next](./lvm_s.md)([lvm_p](./lvm_s.md) this);
### [token_p](./token_s.md) [tokenizer_scan](./lvm_s.md)([lvm_p](./lvm_s.md) this);
### [token_p](./token_s.md) [token_make](./token_s.md)([token_p](./lvm_s.md) this);
### [token_p](./token_s.md) [token_eoi](./token_s.md)([lvm_p](./lvm_s.md) this);
### [token_p](./token_s.md) [token_comment](./token_s.md)([lvm_p](./lvm_s.md) this);
### [token_p](./token_s.md) [token_special](./token_s.md)([lvm_p](./lvm_s.md) this);
### [token_p](./token_s.md) [token_number](./token_s.md)([lvm_p](./lvm_s.md) this);
### [token_p](./token_s.md) [token_symbol](./token_s.md)([lvm_p](./lvm_s.md) this);
### [token_p](./token_s.md) [token_keyword](./token_s.md)([lvm_p](./lvm_s.md) this);
### [token_p](./token_s.md) [token_string](./token_s.md)([lvm_p](./lvm_s.md) this);
### [void](./std.md) [token_free](./token_s.md)([lvm_p](./lvm_s.md) this, [gc_p](./gc_s.md) gc);
### [token_p](./token_s.md) [reader_peek](./lvm_s.md)([lvm_p](./lvm_s.md) this);
### [token_p](./token_s.md) [reader_peek_next](./lvm_s.md)([lvm_p](./lvm_s.md) this);
### [token_p](./token_s.md) [reader_next](./lvm_s.md)([lvm_p](./lvm_s.md) this);
### [mal_p](./mal_s.md) [read_str](./lvm_s.md)([lvm_p](./lvm_s.md) this);
### [mal_p](./mal_s.md) [read_form](./lvm_s.md)([lvm_p](./lvm_s.md) this);
### [mal_p](./mal_s.md) [read_list](./lvm_s.md)([lvm_p](./lvm_s.md) this);
### [mal_p](./mal_s.md) [read_parenthesis](./lvm_s.md)([lvm_p](./lvm_s.md) this);
### [mal_p](./mal_s.md) [read_vector](./lvm_s.md)([lvm_p](./lvm_s.md) this);
### [mal_p](./mal_s.md) [read_brackets](./lvm_s.md)([lvm_p](./lvm_s.md) this);
### [mal_p](./mal_s.md) [read_hashmap](./lvm_s.md)([lvm_p](./lvm_s.md) this);
### [mal_p](./mal_s.md) [read_braces](./lvm_s.md)([lvm_p](./lvm_s.md) this);
### [mal_p](./mal_s.md) [read_symbol_list](./lvm_s.md)([lvm_p](./lvm_s.md) this, [char *](./std.md)name);
### [mal_p](./mal_s.md) [read_atom](./lvm_s.md)([lvm_p](./lvm_s.md) this);
### [mal_p](./mal_s.md) [mal_make](./mal_s.md)([lvm_p](./lvm_s.md) this, [mal_type](./mal_s.md) type);
### [mal_p](./mal_s.md) [mal_eoi](./mal_s.md)([lvm_p](./lvm_s.md) this);
### [mal_p](./mal_s.md) [mal_nil](./mal_s.md)([lvm_p](./lvm_s.md) this);
### [mal_p](./mal_s.md) [mal_error](./mal_s.md)([lvm_p](./lvm_s.md) this, [error_type](./error_s.md) type, [text_p](./text_s.md) text);
### [mal_p](./mal_s.md) [mal_boolean](./mal_s.md)([lvm_p](./lvm_s.md) this, [bool](./std.md) boolean);
### [mal_p](./mal_s.md) [mal_symbol](./mal_s.md)([lvm_p](./lvm_s.md) this, [text_p](./text_s.md) symbol);
### [mal_p](./mal_s.md) [mal_keyword](./mal_s.md)([lvm_p](./lvm_s.md) this, [text_p](./text_s.md) keyword);
### [mal_p](./mal_s.md) [mal_string](./mal_s.md)([lvm_p](./lvm_s.md) this, [text_p](./text_s.md) string);
### [mal_p](./mal_s.md) [mal_list](./mal_s.md)([mal_p](./lvm_s.md) this, [list_p](./list_s.md) list);
### [mal_p](./mal_s.md) [mal_vector](./mal_s.md)([lvm_p](./lvm_s.md) this, [vector_p](./vector_s.md) vector);
### [mal_p](./mal_s.md) [mal_hashmap](./mal_s.md)([lvm_p](./lvm_s.md) this, [hashmap_p](./hashmap_s.md) hashmap);
### [mal_p](./mal_s.md) [mal_integer](./mal_s.md)([lvm_p](./lvm_s.md) this, [long](./std.md) integer);
### [mal_p](./mal_s.md) [mal_decimal](./mal_s.md)([lvm_p](./lvm_s.md) this, [double](./std.md) decimal);
### [mal_p](./mal_s.md) [mal_as_str](./mal_s.md)([lvm_p](./lvm_s.md) this, [mal_p](./mal_s.md) args, [bool](./std.md) readable, [char *](./std.md)separator);
### [mal_p](./mal_s.md) [mal_type_of](./mal_s.md)([lvm_p](./lvm_s.md) this, [mal_p](./mal_s.md) mal);
### [text_p](./text_s.md) [mal_print](./mal_s.md)([lvm_p](./lvm_s.md) this, [mal_p](./mal_s.md) mal, [bool](./std.md) readable);
### [void](./std.md) [mal_free](./mal_s.md)([lvm_p](./lvm_s.md) this, [gc_p](./gc_s.md) mal);
### [bool](./std.md) [is_eoi](./lvm_s.md)([mal_p](./mal_s.md) mal);
### [bool](./std.md) [is_nil](./lvm_s.md)([mal_p](./mal_s.md) mal);
### [bool](./std.md) [is_true](./lvm_s.md)([mal_p](./mal_s.md) mal);
### [bool](./std.md) [is_false](./lvm_s.md)([mal_p](./mal_s.md) mal);
### [bool](./std.md) [is_error](./lvm_s.md)([mal_p](./mal_s.md) mal);
### [bool](./std.md) [is_integer](./lvm_s.md)([mal_p](./mal_s.md) mal);
### [bool](./std.md) [is_decimal](./lvm_s.md)([mal_p](./mal_s.md) mal);
### [bool](./std.md) [is_number](./lvm_s.md)([mal_p](./mal_s.md) mal);
### [bool](./std.md) [is_symbol](./lvm_s.md)([mal_p](./mal_s.md) mal);
### [bool](./std.md) [is_keyword](./lvm_s.md)([mal_p](./mal_s.md) mal);
### [bool](./std.md) [is_string](./lvm_s.md)([mal_p](./mal_s.md) mal);
### [bool](./std.md) [is_self_evaluating](./lvm_s.md)([mal_p](./mal_s.md) mal);
### [bool](./std.md) [is_list](./lvm_s.md)([mal_p](./mal_s.md) mal);
### [bool](./std.md) [is_vector](./lvm_s.md)([mal_p](./mal_s.md) mal);
### [bool](./std.md) [is_hashmap](./lvm_s.md)([mal_p](./mal_s.md) mal);
### [bool](./std.md) [is_env](./lvm_s.md)([mal_p](./mal_s.md) mal);
### [bool](./std.md) [is_sequential](./lvm_s.md)([mal_p](./mal_s.md) mal);
### [bool](./std.md) [is_function](./lvm_s.md)([mal_p](./mal_s.md) mal);
### [bool](./std.md) [is_callable](./lvm_s.md)([mal_p](./mal_s.md) mal);
### [lvm_p](./lvm_s.md) [lvm_make](./lvm_s.md)();
### [void](./std.md) [lvm_gc](./lvm_s.md)([lvm_p](./lvm_s.md) this);
### [void](./std.md) [lvm_gc_free](./lvm_s.md)([lvm_p](./lvm_s.md) this);
### [void](./std.md) [lvm_free](./lvm_s.md)(lvm_pp this);
### [mal_p](./mal_s.md) eval_ast([lvm_p](./lvm_s.md) this, [mal_p](./mal_s.md) ast, [env_p](./env_s.md) env);
### [mal_p](./mal_s.md) eval_list([lvm_p](./lvm_s.md) this, [list_p](./list_s.md) original, [env_p](./env_s.md) env);
### [mal_p](./mal_s.md) eval_vector([lvm_p](./lvm_s.md) this, [vector_p](./vector_s.md) original, [env_p](./env_s.md) env);
### [mal_p](./mal_s.md) eval_hashmap([lvm_p](./lvm_s.md) this, [hashmap_p](./hashmap_s.md) original, [env_p](./env_s.md) env);
### [mal_p](./mal_s.md) eval_def_bang([lvm_p](./lvm_s.md) this, [mal_p](./mal_s.md) ast, [env_p](./env_s.md) env);
### [mal_p](./mal_s.md) eval_let_star([lvm_p](./lvm_s.md) this, [mal_p](./mal_s.md) ast, [env_pp](./env_s.md) outer);
### [mal_p](./mal_s.md) eval_if([lvm_p](./lvm_s.md) this, [mal_p](./mal_s.md) ast, [env_pp](./env_s.md) env);
### [mal_p](./mal_s.md) eval_fn_star([lvm_p](./lvm_s.md) this, [mal_p](./mal_s.md) ast, [env_p](./env_s.md) env);
### [mal_p](./mal_s.md) eval_do([lvm_p](./lvm_s.md) this, [mal_p](./mal_s.md) ast, [env_p](./env_s.md) env);
### [mal_p](./mal_s.md) core_add([lvm_p](./lvm_s.md) this, [mal_p](./mal_s.md) args);
### [mal_p](./mal_s.md) core_sub([lvm_p](./lvm_s.md) this, [mal_p](./mal_s.md) args);
### [mal_p](./mal_s.md) core_mul([lvm_p](./lvm_s.md) this, [mal_p](./mal_s.md) args);
### [mal_p](./mal_s.md) core_div([lvm_p](./lvm_s.md) this, [mal_p](./mal_s.md) args);
### [mal_p](./mal_s.md) core_eq([lvm_p](./lvm_s.md) this, [mal_p](./mal_s.md) args);
### [mal_p](./mal_s.md) core_lt([lvm_p](./lvm_s.md) this, [mal_p](./mal_s.md) args);
### [mal_p](./mal_s.md) core_le([lvm_p](./lvm_s.md) this, [mal_p](./mal_s.md) args);
### [mal_p](./mal_s.md) core_gt([lvm_p](./lvm_s.md) this, [mal_p](./mal_s.md) args);
### [mal_p](./mal_s.md) core_ge([lvm_p](./lvm_s.md) this, [mal_p](./mal_s.md) args);
### [mal_p](./mal_s.md) core_list([lvm_p](./lvm_s.md) this, [mal_p](./mal_s.md) args);
### [mal_p](./mal_s.md) core_vector([lvm_p](./lvm_s.md) this, [mal_p](./mal_s.md) args);
### [mal_p](./mal_s.md) core_hashmap([lvm_p](./lvm_s.md) this, [mal_p](./mal_s.md) args);
### [mal_p](./mal_s.md) core_zip([lvm_p](./lvm_s.md) this, [mal_p](./mal_s.md) args);
### [mal_p](./mal_s.md) core_listp([lvm_p](./lvm_s.md) this, [mal_p](./mal_s.md) args);
### [mal_p](./mal_s.md) core_vectorp([lvm_p](./lvm_s.md) this, [mal_p](./mal_s.md) args);
### [mal_p](./mal_s.md) core_hashmapp([lvm_p](./lvm_s.md) this, [mal_p](./mal_s.md) args);
### [mal_p](./mal_s.md) core_envp([lvm_p](./lvm_s.md) this, [mal_p](./mal_s.md) args);
### [mal_p](./mal_s.md) core_emptyp([lvm_p](./lvm_s.md) this, [mal_p](./mal_s.md) args);
### [mal_p](./mal_s.md) core_count([lvm_p](./lvm_s.md) this, [mal_p](./mal_s.md) args);
### [mal_p](./mal_s.md) core_pr_str([lvm_p](./lvm_s.md) this, [mal_p](./mal_s.md) args);
### [mal_p](./mal_s.md) core_str([lvm_p](./lvm_s.md) this, [mal_p](./mal_s.md) args);
### [mal_p](./mal_s.md) core_prn([lvm_p](./lvm_s.md) this, [mal_p](./mal_s.md) args);
### [mal_p](./mal_s.md) core_println([lvm_p](./lvm_s.md) this, [mal_p](./mal_s.md) args);
### [mal_p](./mal_s.md) core_type([lvm_p](./lvm_s.md) this, [mal_p](./mal_s.md) args);
### [mal_p](./mal_s.md) [lvm_read](./lvm_s.md)([lvm_p](./lvm_s.md) this, [char *](./std.md)str);
### [mal_p](./mal_s.md) [lvm_eval](./lvm_s.md)([lvm_p](./lvm_s.md) this, [mal_p](./mal_s.md) ast, [env_p](./env_s.md) env);
### [char *](./std.md)[lvm_print](./lvm_s.md)([lvm_p](./lvm_s.md) this, [mal_p](./mal_s.md) value);
### [char *](./std.md)[lvm_rep](./lvm_s.md)([lvm_p](./lvm_s.md) this, [char *](./std.md) str);
---