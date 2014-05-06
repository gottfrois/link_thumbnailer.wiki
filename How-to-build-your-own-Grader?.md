# Parameters

Graders must take `1` parameter:

- `description` -- a string representing one of the description candidates for given website.

# Return value

Graders must return an `Integer`:

- Positive if the scored description is considered `good` with your custom criteria
- Negative if the scored description is considered `bad` with your custom criteria

When all graders returned their value, LinkThumbnailer return the sum of all graders.