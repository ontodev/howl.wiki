Our goal with HOWL is to define a concrete syntax for
[RDF](http://www.w3.org/standards/techs/rdf) and
[OWL](http://www.w3.org/standards/techs/owl)
that is easy for both humans and machines to read and write.

Our starting point is [N-Quads](http://www.w3.org/TR/n-quads/),
which is the simplest concrete syntax for RDF that includes
[RDF datasets](http://www.w3.org/TR/rdf11-concepts/#section-dataset)
(also known as "named graphs").
Other concrete syntaxes for RDF have some good features, including
[TriG](http://www.w3.org/TR/trig/)
(based on [Turtle](http://www.w3.org/TR/turtle/)) and
[JSON-LD](http://www.w3.org/TR/json-ld/).
OWL extends RDF for use with ontologies,
and has its own concrete syntaxes, including
[Manchester Syntax](http://www.w3.org/TR/owl2-manchester-syntax/).

None of the existing syntaxes is ideally suited for editing RDF and OWL by hand. JSON-LD is feature-rich, but JSON itself difficult for humans to read and write. Manchester syntax supports OWL well, but does not support named graphs, and is not as good as TriG for plain RDF. TriG is perhaps the best format for human editing of RDF, but OWL expressions are much more difficult to write in TriG than Manchester.

With HOWL we adapt and combine some of the best features of existing syntaxes:

- Turtle/TriG-style "stanzas" and prefixes
- JSON-LD's support for arbitrary labels and default types
- Manchester's OWL expressions

We also try to reduce or eliminate "line noise" such as quotation marks and terminator characters.


### From N-Quads to HOWL

Consider HOWL to be an extension of the
[grammar for N-Quads](http://www.w3.org/TR/n-quads/#sec-grammar),
through a number of small steps.

1. Be explicit about whitespace between subject, predication, object, and graph.

2. Eliminate the terminal `.`.

3. Allow blank lines.

4. Allow comments. Lines starting with `#` are comments.

5. Use "stanzas" for graphs. Stanzas require the HOWL processor to keep track of some state, i.e. the current graph. Before processing begins, the current graph is the default graph. We start a stanza for a named graph with `GRAPH <foo>` on a line by itself, or just `GRAPH` for the default graph. The following lines within the stanza are triples that belong to that graph. This is similar to TriG, but HOWL does not use curly braces to delimit the graph.

6. Use stanzas for subjects. The HOWL processor must keep track of the current subject. Before processing begins there is no current subject. A current subject must be set before predicate and objects can be processed, otherwise an error must the raised. The subject's IRIREF on a line by itself sets the current subject. The following lines in the stanza are predicate-object pairs. This is similar to Turtle, but HOWL does not require `;` and `.` characters.

7. Distinguish four types of predicate-object pairs, based on the object, and add a little syntax (the purpose of which will become clear shortly):

    - plain literal: `<predicate> "object"` becomes `<predicate>: "object"`
    - language literal: `<predicate> "object"@lang` becomes `<predicate> LANGUAGE lang: "object"`
    - typed literal: `<predicate> "object"^^<type>` becomes `<predicate> TYPE <type>: "object"`
    - link literal: `<predicate> <object>` becomes `<predicate>:> <object>`

8. Allow predicates to have default language or type. The HOWL processor will keep track of the association. In subsequent lines, if that predicate is used with a plain literal, the default language or type will be applied. An explicit language literal or typed literal will override any default for that predicate. (JSON-LD also supports defaults languages and types.) The default can be changed by a subsequent DEFAULT line, or removed with NONE.

   - `DEFAULT <predicate> LANGUAGE lang`
   - `DEFAULT <predicate> TYPE <type>`
   - `DEFAULT <predicate> NONE`

9. Do not quote literals. The syntax added in 7 allows us to dispense with quotation marks around literals.

10. Allow multi-line literals with indents. The HOWL processor will combine consecutive lines when all lines after the first are either blank or indented with exactly two spaces. Those two spaces will be removed by the processor. The subsequent lines become part of the literal.

11. Allow a BASE IRI. Relative IRIs will be resolved against the base. The base can be changed by a subsequent `BASE <foo>` line. The HOWL processor will keep track of the current base. Before processing begins, the base is empty [how does Turtle behave?]. This feature is similar to Turtle.

12. Allow prefixed names by introducing `PREFIX` definitions, and expanding IRIREF to include prefixed names. This is similar to Turtle.

13. Allow labels by introducing `LABEL` definitions, and expanding IRIREF to include labels. Labels will be implicitly defined by all `rdfs:label` statements, as long as the value is a valid HOWL label. The HOWL processor will track the association between each label and the IRI that it labels. This is somewhat similar to JSON-LD.

14. Introduce expressions to make it easy to read and write complex RDF constructions. The `:>> ` syntax indicates an expression, and distinguishes it from a label. Expressions can be multiline using indentation, as in 10. The default expression type is Manchester, but HOWL may support other types:

    - `<predicate>:>> expression` which assumes Manchester Syntax
    - `<predicate> TYPE <type>:>> expression` where the syntax type is explicit

15. Introduce syntax for OWL annotations. Using `> <predicate>: object` will annotate the previous statement with this predicate and object. Nesting `>>` allows nested OWL annotations.