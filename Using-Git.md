In August of 2008, Adhearsion switched from Subversion to Git, a distributed source code management tool created by Linus Torvalds to manage the Linux kernel. The "distributed source code management" paradigm was not created by Git but Git does implement it very effectively.

This paradigm allows for some astounding power to manage source code in open-source communities. The people who created Github.com are the first to envision this potential and act on it. Github.com is truly a revolutionary way of producing open-source software and, in the time since Adhearsion switched to hosting its code with them, it has seen a tangible beneficial effect. [This blog post](http://jicksta.com/posts/adhearsion-is-now-on-github) by Jay Phillips further explains the rationale of migrating to Git.

##Using Git with Adhearsion##

If you're not actually changing the Adhearsion code base, using Git to get and update the latest Adhearsion code will feel very much like Subversion.

The table below maps Subversion checkouts and updates to the git equivalents:

<table border ="1.0">
  <tr>
      <td>svn checkout svn://svn.my_domain.com/trunk</td>
      <td>git clone git://github.com/jicksta/adhearsion.git</td>
  </tr>
  <tr>
      <td>svn update</td>
      <td>git pull</td>
  </tr>
</table>

When you "clone" a repository with Git, you truly are copying the entire repository. You have the entire history of the project on your hard drive. When you commit, you commit to **your local repository** and, when you want to update Github.com, you execute a *push*, which will merge histories. For this reason, you can still do Git commits without internet access. In effect, every cloned repository is a branch of a remote branch and any branches you create locally are branches of a branch. Git isn't afraid of diverging histories. 

Because of this heavily branch-focused approach, Git does have a "checkout" command which may be initially confusing to Subversion users. Most of the time, a "git checkout" is not what you want to do. A Git checkout is the way you switch between your local branches or reset any changes you've made on your current branch. If you're new to Git, you probably only need clone and pull.

For more help learning Git, visit [GitReady.com](http://gitready.com/); here is a good [cheat sheet](http://ktown.kde.org/~zrusin/git/git-cheat-sheet-medium.png). The (new) official website is [http://git-scm.com](http://git-scm.com/).
