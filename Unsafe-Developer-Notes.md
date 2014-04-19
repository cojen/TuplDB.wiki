TreeCursorFrame

- Who owns the instances?
- Who manages concurrency on TCFs?
- Need a <null> state to tombstone without deleting.
- A vector<TCF> that does not have all <null> values.  Everytime you pop entry keep popping until not a <null> marker.
- TCF::bind = push
- TCF::unbind = tombstone or pop depending on location.
