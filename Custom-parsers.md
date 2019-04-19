It is possible to write custom parsers instead of using the ppx.
Custom parsers must implement the function `<type name>_of_<driver_name>_exn` for deserialization, and `<type_name>_to_<driver_name>`. 
If parsing fails, the function must raise a `<driver>.Protocol_error` exception. Serializing function not not expected to fail.

## Example using the json driver (`ppx_protocol_conv_json`)
```ocaml
open Protocol_conv_json
type time = Unix.tm
let time_of_json_exn t = 
  match Json.to_float t |> Unix.localtime with 
  | tm -> tm
  | exception Unix.(Unix_error (ERANGE, _, _)) -> 
    let err = Json.make_error ~value:t "Value not a valid timestamp" in
    raise (Json.Protocol_error err)

let time_to_json tm =
  Unix.mktime tm |> fst |> Json.of_float 

type t = { event: string; timestamp: time }
[@@deriving protocol ~driver:(module Json)]

(* Use the new t *)
let t = { event = "Ping"; timestamp=Unix.(localtime (gettimeofday ())) }
assert ((to_json t |> of_json_exn) = t);;
```

