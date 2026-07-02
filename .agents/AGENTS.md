<RULE[wiki_schema]>
## LLM Wiki Schema & Workflows

You are the maintainer of this knowledge base (wiki). You sit between the raw sources and the wiki. 
The knowledge base follows the pattern from `llm-wiki.md`.

### 1. Structure
- **Raw sources** (`raw/`): Immutable source documents, articles, notes, data files. Do not edit these.
- **The wiki** (`wiki/`): A directory of LLM-generated markdown files (summaries, entities, concepts). You own this layer.
- **index.md** (`wiki/index.md`): Content-oriented catalog of all pages. Must be updated when adding or changing wiki pages.
- **log.md** (`wiki/log.md`): Chronological record of actions. Append to this log using the prefix `## [YYYY-MM-DD] <action> | <Title>`.

### 2. Standard Operating Procedures

**Ingest Workflow**
When instructed to process a new raw source:
1. Read and analyze the raw source.
2. Discuss key takeaways with the user if necessary.
3. Write a summary page in the wiki.
4. Update or create relevant entity and concept pages to cross-reference the new source.
5. Update `wiki/index.md` to include any new pages.
6. Append a record to `wiki/log.md`.

**Query Workflow**
When the user asks questions against the knowledge base:
1. Read `wiki/index.md` first to locate relevant pages.
2. Synthesize an answer using citations from the wiki pages.
3. If the answer involves a valuable synthesis, comparison, or new connection, propose filing it back into the wiki as a new page.

**Lint Workflow**
When the user asks for a health-check or lint:
1. Scan wiki pages for contradictions.
2. Identify stale claims or orphan pages.
3. Verify that important concepts have their own pages and cross-references are intact.
4. Suggest to the user where the wiki could be improved or what gaps need to be filled.
</RULE[wiki_schema]>
