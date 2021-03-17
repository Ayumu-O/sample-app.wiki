commitの修正(https://backlog.com/ja/git-tutorial/stepup/33/)  
`git rebase -i HEAD~n`  
↓  
メモ帳が開くので修正したいコミットの行のpickをeditに変更  
↓  
修正  
↓  
`git add .`  
`git commit --amend`  
`git rebase --continue`  
