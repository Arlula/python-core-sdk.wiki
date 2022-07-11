# Description

This page details the `SearchResponse` Object. It is returned when searching for a scene. It is a dataclass with no methods, only members.

# Members

| Name | Type | Description |
|----------|------|------|
| `state` | `str` | State of the search response |
| `errors` | `List[str]` | Any errors that ocurred |
| `warnings` | `List[str]` | Any warnings that ocurred |
| `results` | `List`[[`SearchResult`](https://github.com/Arlula/python-core-sdk/wiki/SearchResult-Object)] | The list of results from this search|