# Config steps

1. Go to http://localhost:1234/tiki-admin.php, search `multilike` in preferences,then put:
```
relation_prefix=tikiorg.multilike.dev26
ids=like,love,wtf,unlike
values=1,2,0,-1
labels=Like,Love,Hmm?,Unlike
icon_selected=thumbs-up,heart,question-circle,thumbs-down
```
for Configuration for multilike Textarea.

2. After add:
```
{multilike relation_prefix="tikiorg.multilike.dev26" type="wiki page" object=$page}
```
in templates\tiki-show_page.tpl(for it to access all tiki pages).