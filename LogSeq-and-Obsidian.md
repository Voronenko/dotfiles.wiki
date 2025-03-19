# Logseq & Obsidian

Tooling:  
- https://logseq.com/
- https://obsidian.md/



## Obsidian Search hints

Look for both tags:  `block:(#tag1 #tag2)`



## Logseq Settings

logseq/config.edn

add

```
 :page-name-order "file"
 :journal/file-name-format "yyyy-MM-dd"
```

Make sure format matches to chosen obsidian format for tasks (YYYY-MM-DD)

## Obsidian settings:

## Community plugins

- Outliner https://github.com/vslinko/obsidian-outliner
- Zoom https://github.com/vslinko/obsidian-zoom 
- PlantUML https://github.com/joethei/obsidian-plantuml

### Pages
managing pages
Files and Links > default location for new notes > in the folder specified below > “pages”

### managing attachments

Files and Links > default location for new attachments > in the folder specified below > “assets”

Files and Links > new link format > relative path to file

Files and Links > Use Wikilinks > off

### Journal Daily notes

Core Plugin > Daily Notes > On

Daily Notes > date format > “YYYY-MM-DD”

Daily Notes > new file location > “journals”

### Tasks
Create a page called [[logseq tasks]]

create queries on that page in the form:

match-case:DOING

i.e.

```
{{query (and [[DOING]])}}
```



Inspired by:

- https://discuss.logseq.com/t/making-obsidian-play-nice-with-logseq/1185
- https://www.youtube.com/watch?v=knxDHO3U2_8
