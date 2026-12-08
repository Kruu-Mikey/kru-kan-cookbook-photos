# kru-kan-cookbook-photos

Public copies of the cropped photos of **Thai Cooking**, Kru Kan's cookbook
(`Kruu-Mikey/kru-kan-cookbook`), so Google Docs can fetch them by web
address when a recipe is imported. Each Doc keeps its own copy once
imported.

This repo holds only image files. Recipes, tools, credits and licences live
in `kru-kan-cookbook`. The source, author and licence of each photo are in
its `data/photos.json`. Credits are in the book's Photo Credits Doc.

Files are named `r<NN>-<slug>.jpg` (NN = the recipe's source number), cropped
to 16:9 at 2000 x 1125 px. The cover of a 4-page recipe (decision K19) has
2 to 4 square pictures, `r<NN>-<slug>-c<K>.jpg` (K = the slot, 1 = the
finished dish), cropped 1:1 at 1200 x 1200 px. A replacement photo gets a new name, so that an
old cached copy cannot come back.
