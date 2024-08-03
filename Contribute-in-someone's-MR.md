1.  `git checkout --orphan fix-undefined-variable-info` will create an empty branch without any history
2.  `git reset --hard` just to make sure it's not depend to any branch
3.  `git pull https://gitlab.com/aggestor/tiki.git fix-undefined-variable-info` to retrieve the branch from aggestor repo
4. You will add, commit --amend --no-edit and finally `git push https://gitlab.com/aggestor/tiki.git` fix-undefined-variable-info -f` to force