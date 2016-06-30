# Pattern

The pattern is a special string indicating multiple chapters or ranges.

A valid pattern consists of the chapter-numbers seperated by semicolon, or an interval of chapters, defined by the first chapter, a hyphen and the last chapter

Examples:

| Pattern | Matched chapters |
| ------- | ---------------- |
| (empty) | (all) |
| 42 | 42 <br/> (42) |
| 42;45 | 42 and 45 <br/> (42, 45) |
| 42-46 | 42 to 46 <br/> (42, 43, 44, 45, 46) |
| 42-46;50-52 | 42 to 46 and 50 to 52 <br/> (42, 43, 44, 45, 46, 50, 51, 52) |
