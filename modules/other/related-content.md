# Related Content

## Console

### relatedcontent:index

Indexes related content for every model the engine knows about. It is not scheduled, so run it when you need to build or rebuild the relationship data.

```bash
nails relatedcontent:index
nails relatedcontent:index --model='App\Model\Article'
nails relatedcontent:index --fresh
```

| Option | Effect |
| --- | --- |
| `--fresh`, `-f` | Empty the existing relationship data before indexing. A warning is shown first. |
| `--model`, `-m` | Only index this model class. Repeat the option to index several. Without it, every model in the engine's model map is indexed. |

Each item is indexed in turn. A failure on one item is printed and the run continues with the next. A failure that stops the whole run is reported and exits with a failure status.

