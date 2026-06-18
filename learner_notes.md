# Learner Notes — Stretch Thu (GraphRAG hybrid retrieval)

Use this file to capture your design decisions and what you observed.
It is read by the TA during grading.

## Design decisions

### Vector candidates
I call Neo4j's native vector procedure directly:
`db.index.vector.queryNodes('recipe_descriptions', $k, $vector)`. The query
embedding is produced with the course `embed_text()` helper so it stays in the
same 384-dimensional MiniLM space as the fixture embeddings. I did not tune the
index configuration because the fixture creates the required cosine index, and
changing dimensions or similarity would break compatibility with the loaded
recipe vectors.

I kept candidate-k equal to returned-k. For this stretch the fixture is small
and the documented fusion rule only re-ranks the vector candidates it receives;
expanding the candidate pool would be a reasonable production recall experiment,
but it is not needed for the assignment contract.

### Traversal
I fetch context lazily, one Cypher query per vector candidate. With 50 recipes
and `k <= 10`, this keeps the code easy to read and mirrors the assignment
steps. A batched `WHERE r.id IN $ids` query would reduce round trips for larger
corpora, but the extra grouping logic is unnecessary at this scale.

### Fusion
The documented rule rewards graph completeness, not graph relevance. A recipe
with any cuisine, any author, and any ingredient list gets the same +0.3 boost
even if those fields are unrelated to the query. An alternative rule would keep
the base vector score but add normalized signals for query-aware context, such
as ingredient overlap and cuisine hierarchy matches through
`(:Cuisine)-[:SUBCLASS_OF*0..]->(:Cuisine)`. I would expect that to help the
Sichuan and southern Italy queries most, because terms like "Sichuan" and
"southern italy" carry structured cuisine meaning that a flat completeness
boost cannot distinguish.

## Eval observations

The stronger queries are the ones whose sensory or ingredient language is close
to recipe descriptions: "stir-fried spicy chicken with peppercorn and peanuts",
"silky tofu in fiery sichuan numbing sauce", "vinegared rice rolled with
seaweed and fresh fish", "warm tortillas with marinated grilled meat and lime",
and "fluffy stack of pancakes with maple syrup for breakfast". Those queries
give MiniLM concrete anchors such as peppercorn, tofu, seaweed, tortillas, lime,
and maple syrup.

The weaker queries are broader category descriptions: "fresh tomato mozzarella
and basil from southern italy", "noodle soup with rich pork broth and toppings",
and "creamy oven-baked layered pasta with meat sauce". The likely failure mode
is lexically plausible but topically distant retrieval: recipes share words like
"tomato", "noodle", "broth", "baked", or "sauce" while missing the intended
cuisine or dish family. The current fusion rule can demote context-bare recipes,
but it does not understand that a cuisine ancestor or specific ingredient should
matter more for a given query.

This suggests MiniLM-L6-v2 is useful for a compact recipe corpus, but it is a
general-purpose encoder. It captures broad paraphrase similarity better than
domain taxonomy, so graph evidence is valuable when the query depends on cuisine
hierarchy, provenance, or ingredient constraints.

## Production framing

GraphRAG hybrid retrieval — vector index + graph traversal fused at
answer time — is a first-class production pattern; it is the same
*schema-bounded NL→evidence* primitive you saw on Weaviate in Module 8
and will see again on the deployment surface in Module 10. The engine
differs (Weaviate's HNSW versus Neo4j's native vector index); the
primitive does not. Note one place where the Neo4j-side fusion gave
you a result that a vector-only Weaviate pipeline could not have
produced.

The Neo4j-side fusion can re-rank recipes based on whether the graph actually
contains cuisine, author, and ingredient evidence. A vector-only pipeline can
retrieve an embedded recipe description, but it cannot demote a context-bare
recipe simply because the knowledge graph has no supporting cuisine or ingredient
edges for answer construction.
