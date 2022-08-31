Welcome to the Ariel_Frontend wiki!
Github upload steps:
    專案部署到github以gitpage呈現<br>

    <[https://tzuhui.github.io/2020/03/02/Vue/Vue-CLI3-to-github-pages/](https://tzuhui.github.io/2020/03/02/Vue/Vue-CLI3-to-github-pages/)>

    專案部署到github以gitpage呈現遇到問題
    <https://dotblogs.com.tw/CYLcode/2020/06/07/120134>
    專案從local端推到github
      流程:
      #git init-會建立一個.git的資料夾(一開始沒有),刪掉後之前的commit等都會消失
      問題一:
      #若沒有會和現在的git相衝突,origin已存在的衝突(若之前有用別的github帳號推過則會爆出remote: Permission to YourUsername/RepoName.git denied to YourUsername.的錯)
      #解法:
      打開->控制台->使用者帳戶->管理您的認證->windows認證->找到github的認證清除
      #參考:
      <https://namepluto.com/%E5%85%A9%E5%88%86%E9%90%98%E8%A7%A3%E6%B1%BA-git-push-permission-denied-error-403-%E5%95%8F%E9%A1%8C/>
      #git status-查看專案變動
      #git add.-加入專案變動
      #git commit -m"xxxxx".-提交專案變動
      #git branch -M 分支名稱.-建立分支
      #git remote add origin https://Ariel19971024:access_token@github.com/Ariel19971024/your_repoName.git -設定遠端倉庫須設定token否則會pending
      #git remote -v -能查看遠端倉庫
      #git push -u origin main -推到遠端倉庫

    參考資源:
    <https://ithelp.ithome.com.tw/articles/10280309?sc=iThomeR>
    從github clone專案<
    #git clone repo_url
    #cd folder
    #git branch -a -查看所有分支
    #git checkout 分支名稱
    #註記:git clone 遠端專案URL -b 分支名稱
