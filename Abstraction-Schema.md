Abstractor stores predicates/attributes in the AbstractorAbstractionSchema model.  Each AbstractorAbstractionSchema has an object type that determines how the data point will be represented in the user interface:

* **list**: an autocompleting list of possible values (intended for larger lists).
* **number**: a HTML 5 number type input.
* **boolean**: a radio button list of 'True' and 'False'.
* **string**: a regular HTML text input type.
* **radio button list**: a radio button list of possible values (intended for small lists).
* **date**: a datepicker input type.
* **dynamic list**: an autocompleting list of possible values determined dynamically by delegation to a configured instance method on the subject entity/subject.
* **text**: a textarea input.

Each entry in AbstractorAbstractionSchema has a formal predicate, display name and preferred name.

* predicate: should not contain spaces, as it will be used to represent the attribute in pivoted SQL statements.
* display name: should be the optimal way to communicate the meaning of the attribute.
* preferred name: should be the most common way for which the property is mentioned in textual content.