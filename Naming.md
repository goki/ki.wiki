Here's all the excellent general tips: https://golang.org/doc/effective_go.html#names and that page plus this one: https://github.com/golang/go/wiki/CodeReviewComments contain great general tips for coding and naming conventions.

# Specific Cases

The following are more specific cases:

* Don't use Get* -- just use the name itself, when a "getter" is necessary -- and in general avoid getters wherever possible (see next item)

* Accessor routines (when needed): generally create two different routines, one that only returns the item or nil if not found, and another that also returns an error:  e.g.,:
    + `ThingByName(name string) Thing` -- the return can be directly cast into another desired type, and often the user has every expectation that this will work, so all the extra checking and multiple returns only gets in the way.
    + `ThingByNameTry(name string) (Thing, error)` -- "Try" version connotes possibility of failure and error val.  The ONLY reason to actually have this version is so you have a ready-made error message available for logging etc.  Thus, although Go uses a bool for the `map[key]` accessor (e.g., `val, ok := map[key]`), use the error here!  If you really don't want to return the error, then don't even bother creating the Try version -- just test the return for != nil.
    + The non-try version conflicts with the Go std advice on not returning "in band" errors: https://github.com/golang/go/wiki/CodeReviewComments#in-band-errors -- but in practice, the prevalent need to convert the result of an accessor into another type outweighs the arguments there, and we provide the *Try version when you really are uncertain, with the added benefit of a nicely-formatted informative error message to pass around or print out!

* Do use Set* -- setter + field name -- this is convention in Qt too.
    + `SetString` is example of another case where an entire something can be set by passing a given type (e.g., a string) -- use shorter form instead of e.g., SetFromString or SetFmString -- SetString occurs in official go libs but SetFromString does not.  Also `FromString` is missing the key "Set" semantics, and mainly occurs in official libs in a small number of windows-based methods.
    + Avoid technical process-based names unless they are really what it is all about -- e.g., don't call something "Parse" if its real function is to set values of the object from a string -- `SetString` is a much better name in this case.

* Uppercase all Fields in general -- Strongly prefer to just deal with the fields directly without having to go through a getter method, and we want embedded objects and anyone else to be able to access those fields, and they also need to be saved / loaded through JSON, etc.  See Formal vs. Nicknames issue below, and ["Open Source" Design Philosophy](https://github.com/goki/gi/wiki/Design) for more general discussion.

* Above means that there can be conflicts for any interfaces that need to provide access to those fields, if you also want to export the fields in the struct implementation.  You have to be creative in coming up with different but equally sensible names in both the interface and the implementer.

* `Delete` instead of `Remove`
* `Iface` for `interface{}`
* `Filename` instead of `FileName`
* `Buf` instead of `Buff`
* avoid adding generic terms like `Item`, `Data`, `State`, `Run`, `Compute`, etc to names -- you'll find that they are usually superfluous -- almost everything a computer does involves these things, so just focus on what uniquely applies to the particular case you're trying to name.
	
* It *IS* ok to have types and fields / members of the same name!  So EventType() EventType is perfectly valid and that's a relief :)

* It is hard to remember, but important, that everything will be prefixed by the package name for users of the package, so *don't put a redundant prefix on anything*

* Use `AsType()` for methods that give you that give you that concrete type from a struct (where it isn't a conversion, just selecting that view of it)

* Use `TheThing` if you just have one instance of a given type -- e.g., `oswin.TheApp` in GoGi is the one instance of the App type.

* `Recycle*` for method that looks for a suitable existing item, and uses it, or returns a new one if nothing suitable found.  Used to call this FindOrMake, which is kind of awkward.

# Interface accessor methods vs. exported struct field name clashes: Formal vs. Nicknames

There are two main types of Interfaces (in the world of GoKi at least):

* The easy "standard" case, where the Interface exists to abstract over multiple possible "internal" implementations of something, and these impls use purely unexported lowercase names.  This is how it works for e.g., GoGi `oswin` drivers, and the `gpu` package etc.  In this case, the interface uses uppercase versions of the field names as the "no Get", clean accessor methods: e.g., `Name()` returns the struct `.name` field.  Perfect.

* The more prevalent case in GoKi / GoGi etc, using the ["Open Source" Design Philosophy](https://github.com/goki/gi/wiki/Design), is to use uppercase, "open", exported field names, which then immediately leads to conflicts between accessors and struct field names.

One solution is to fall back on `Get`, but that is so ugly.. Another solution would be to add a letter prefix like `I` in front of each such method, but again, not too elegant looking.

Instead, we adopt the following convention:

* **Formal names** are used in the interface accessor methods.  These are the full, longer, "official" names.
* **Nicknames** are used for the struct impl fields.  These are shorter, sometimes a bit weird, informal names.

Here are some "standard" examples from Ki/Gi/emergent (Formal -> Nickname)
* Name -> Nm
* Children -> Kids, Parent -> Par
* Type -> Typ
* Text -> Txt
* Style -> Sty
* Class -> Cls

Overall, this is not ideal, but seems like the best overall compromise.

Btw, the function of the interface in this "Open Source" design model, if not to hide the impl, is instead to enable virtual function calling within Go -- see [[Design]] page for more info.  Thus, each impl of a given interface is open and exported, and can easily be accessed and modified in sub-types in other packages (i.e., using anonymous embedding), but the overall interface(s) allow appropriate derive-type methods to be called as needed.

# IO Methods

IO functions: Here's my attempt to make sense of Go library conventions to provide up to 5 levels of IO abstraction:

* *Plain* **Write / Read** without a format specifier, and operating on raw bytes, are lowest level

* format-specific **Encode / Decode** use `Write / Read` to impl *parsing* level functions -- just deal with AST-level tokens etc

* format-specific **Marshal / Unmarshal** use `Encode / Decode` to implement serialization of object structures https://en.wikipedia.org/wiki/Marshalling_(computer_science) -- these are "impl" level routines that can be nested etc

## Extra "end-user" IO methods

These are extra methods provided to top-level entities that the "end user" will want to use:

* format-specific **Write / Read** (e.g., `WriteJSON, ReadXML`) are simple convenience wrappers around Marshal / Unmarshal, providing generic, simple `io.Writer / io.Reader` args, and handling any overall pre / post updating to ensure everything is ready to use.  Considered "Send / Recv" here but that seems to communication-specific -- re-using Write / Read seems fine given that these take the `io.Writer / Reader` args, and have the format-specific suffix, and are the lowest level of the "end user" stack..

* format-specific **Save / Open** (e.g., `SaveJSON, OpenXML`) are highest-level user-facing methods wrapping format-specific `Write / Read`, operating on files using `io.Create / io.Open`, and potentially providing a gui-level file chooser interface, etc.  Using **Open** here instead of *Load* because gui's uniformly use Open, so that seems to be the term of art, and the io.Open call is the first line of said functions, so..

# Enums (const int)

* Use plural for enum type, instead of using a "Type" suffix -- e.g., `NodeSignals` instead of `NodeSignalType`, and in general use a consistent prefix for all enum values: NodeSignalAdded etc 

* version of go generate stringer utility generates conversions back from string to given type: https://github.com/goki/stringer

* ki.EnumRegister (kit.AddEnum) -- see kit/types.go -- adds a lot of important functionality to enums
