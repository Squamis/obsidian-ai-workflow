[[Zettelkasten workflow]]
TLDR:
1. Read/highlight/move into lit notes in one go
2. Edit lit notes (correct spelling, make concise, fill blanks, add your own thinking, link ideas)
3. Turn your lit notes into atomic ideas
4. Look at clusters of atomic ideas and start pulling them into essays, papers, and posts

---

# Books

## currently reading
```dataview
LIST
FROM #lit AND #book AND #reading
SORT file.name ASC
```

## needs processing
```dataview
LIST
FROM #lit AND #book AND -#reading AND -#editing AND -#completed
SORT file.name ASC
```

## editing
```dataview
LIST
FROM #lit AND #book AND #editing
SORT file.name ASC
```

## completed
```dataview
LIST
FROM #lit AND #book AND #completed
SORT file.name ASC
```

---

# Videos

## currently watching
```dataview
LIST
FROM #lit AND #video AND #reading
SORT file.name ASC
```

## needs processing
```dataview
LIST
FROM #lit AND #video AND -#reading AND -#editing AND -#completed
SORT file.name ASC
```

## completed
```dataview
LIST
FROM #lit AND #video AND #completed
SORT file.name ASC
```

---

# Podcasts

## currently listening
```dataview
LIST
FROM #lit AND #podcast AND #reading
SORT file.name ASC
```

## needs processing
```dataview
LIST
FROM #lit AND #podcast AND -#reading AND -#editing AND -#completed
SORT file.name ASC
```

## completed
```dataview
LIST
FROM #lit AND #podcast AND #completed
SORT file.name ASC
```

---

# Articles

## currently reading
```dataview
LIST
FROM #lit AND #article AND #reading
SORT file.name ASC
```

## needs processing
```dataview
LIST
FROM #lit AND #article AND -#reading AND -#editing AND -#completed
SORT file.name ASC
```

## completed
```dataview
LIST
FROM #lit AND #article AND #completed
SORT file.name ASC
```
