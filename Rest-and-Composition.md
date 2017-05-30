#### Using Composition in a non document paradigm

**Although the introduction to the Composition resource implies that the Composition is only with used in documents ([see document paradigm](http://build.fhir.org/documents.html)), this is allowed.**

Consider composition as an 'authoring/publishing' wrapper, not a sematic wrapper that carries actual meaning.

From Grahame Grieve

> Why does Composition have to be a document and have text" - it doesn't. Only when used in a document in the document paradigm do document expectations apply. You can - and we do - use Composition in the other paradigms. You could create a task to clarify the latter part of the text you quoted, that those rules apply to it's usage in the Document context

What is the difference:

1. Wrapped in a bundle using type 'collection' vs 'document'
2. No expectation for text and heirarchical order
   - In FHIR terms, why not just send the underlying resources and let the receiver generate the composition structure?
   - little difference in computability
   - on the ohter hand text can be made mandatory in profiles at the individual resource level
