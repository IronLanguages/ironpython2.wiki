<p>While the main IronPython/IronRuby repository is in git, it is possible to work with Mercurial instead, thanks to the wonderful <a href="http://hg-git.github.com/">hg-git</a> plugin. With it, you can push and pull from a git repository, but still use the Mercurial commands you know and love. To save everyone the hassle, though, I've set up a read-only mirror on bitbucket that is synchronized with the github repo. You can find it at <a href="http://bitbucket.org/ironpython/ironlanguages">http://bitbucket.org/ironpython/ironlanguages</a>.</p>
<p>I assume you have some familiarity with Mercurial. If not, take a look at <a href="http://hginit.com/">Hg Init</a> and then give <a href="http://hgbook.red-bean.com/read/">the Mercurial book</a> a quick read to get a handle on the basic concepts.</p>
<h4>Initial Setup</h4>
<p>Before doing anything else, you'll need the latest version of Mercurial. On Windows, I strongly recommend <a href="http://tortoisehg.bitbucket.org/">TortoiseHG</a> because it already includes almost everything you'll need.</p>
<p>Now, make sure the following sections are in your <a href="http://www.selenic.com/mercurial/hgrc.5.html">Mercurial.ini</a> file:</p><pre>[extensions]
mq=
rebase=
bookmarks=

[diff]
git=1
</pre>
<p>While none of these are strictly required, the <a href="http://mercurial.selenic.com/wiki/BookmarksExtension">bookmarks extension</a> is needed if you want to work with git directly, and <a href="http://mercurial.selenic.com/wiki/RebaseExtension">rebase</a> and <a href="http://mercurial.selenic.com/wiki/MqExtension">mq</a> are just really nice to have. You'll want them later anyway, so you might as well turn them all on now. Git diffs are more useful than the unified diffs Mercurial generates by default, so turn those on as well.</p>
<h4><strong>Working With a Bitbucket Fork</strong></h4>
<p>To use bitbucket forks, you'll need a bitbucket account. If you don't already have one, go to <a href="http://bitbucket.org">bitbucket.org</a> and create an account. For all of the details on creating a fork, I'll just point at <a href="http://confluence.atlassian.com/display/BITBUCKET/Forking+a+Bitbucket+Repository">Bitbucket's own documentation</a>, which is very good. In short, go to <a href="http://bitbucket.org/ironpython/ironlanguages">http://bitbucket.org/ironpython/ironlanguages</a>, click on "fork", and give the fork a descriptive name and create it.</p>
<p>Now, create a clone of your fork:</p><pre>&gt; hg clone <a href="https://yourname@bitbucket.org/yourname/yourfork">https://yourname@bitbucket.org/yourname/yourfork</a></pre>
<p>With your own fork you can push to it so that others can see your changes. However, pulling will (by default) pull from your fork, which <strong>is not</strong> automatically kept in sync with the original repository. To get any changes from the original repository, you'll need to pull from it directly:</p><pre>&gt; hg pull --update <a href="http://bitbucket.org/ironpython/ironlanguages">http://bitbucket.org/ironpython/ironlanguages
</a></pre>
<p>To save a bit of typing, add an alias to the [paths] section of the <tt>.hg\hgrc file</tt> of your clone:</p><pre>[paths]
ironlanguages=http://bitbucket.org/ironpython/ironlanguages
</pre>
<p>And then you can do a pull from the alias instead of the URL:</p><pre>&gt; hg pull --update ironlanguages</pre>
<p>You'll probably need to do a <a href="http://hgbook.red-bean.com/read/a-tour-of-mercurial-merging-work.html">merge</a> at this point. If you haven't pushed any changes publically, you could use <tt>hg rebase</tt> as well, but in this case I highly recommend using <tt>hg merge</tt> because it's safer. You should merge from upstream only as often as you need to, as too many merge commits can clutter the history. However, <strong>always</strong> merge in the upstream changes just before you send a pull request. It will make my life much easier.</p>
<p>Now you can use Mercurial as you normally would to track whatever changes you are making.</p>
<p>Once your changes are done, you'll need to send a pull request. First, if you haven't already, commit and push your changes to your fork:</p><pre>&gt; hg commit
&gt; hg push
</pre>
<p>Then, go to the original repository (<a href="http://bitbucket.org/ironpython/ironlanguages">http://bitbucket.org/ironpython/ironlanguages</a>), click "pull request", and enter a quick explanatory message. One of the IronPython coordinators (most likely me) will pull the request into our local repo, review it, and then push it to the main repo on github; this will trigger a synchronization, which will then pull your changes into the bitbucket mirror. Phew.</p>
<h4>Working Directly With the Bitbucket Mirror</h4>
<p>While using your own fork is highly recommended (because pull requests make integrating the changes very easy), you may want to work with the mirror repository directly. In particular, you don't need a bitbucket account to work with the mirror directly. However, the mirror is read-only, so if you choose to work this way, you'll need to submit patches (described below). For minor changes -- basically, a single commit -- this is fine, but for larger changes I strongly recommend using a fork or MQ, or it will make creating the patch extremely difficult.</p>
<p>First, clone the mirror repository:</p><pre>&gt; hg clone <a href="http://bitbucket.org/ironpython/ironlanguages">http://bitbucket.org/ironpython/ironlanguages</a></pre>
<p>You can now use hg as usual to track your changes. I recommend using rebase to stay up to date, to keep the history free of merges:</p><pre>&gt; hg pull --rebase</pre>
<blockquote>
<p><strong>Rebase Warning</strong></p>
<p>For the most part, the <a href="http://mercurial.selenic.com/wiki/RebaseProject">rebase extension</a> is safe to use, with one exception: <strong>do not</strong> use rebase on a repo that you've made public unless you want to break every other clone of that repo. The only time I recommend using it is when you <strong>only</strong> have a local clone, because it will make the resulting patches cleaner than repeated merges.</p>
<p>If you want rebase-like functionality that is safe to push publically, you should use <a href="http://hgbook.red-bean.com/read/managing-change-with-mercurial-queues.html">MQ</a>.</p></blockquote>
<p>When your changes are complete, you'll need to create a patch and submit it.</p>
<h4>Submitting a Patch</h4>
<p>First, either <a href="http://ironpython.codeplex.com/workitem/list/basic/">find the corresponding issue</a> that your patch is resolving or <a href="http://ironpython.codeplex.com/WorkItem/Create">create a new one</a>. Next, do an <tt>hg pull --rebase</tt> to make sure that you're up–to-date with the latest changes, which will make the patch easier to apply.</p>
<p>Now you need to determine which revisions are needed for the patch using <tt>hg log</tt>. Ideally, this is only the most recent revision (tip), or the last few revisions. Once you know what revisions comprise your changes, you can use <tt>hg export</tt> to create a patch (which can then be applied using <tt>hg import</tt> – funny, that).</p>
<p>If your fix is only the most recent commit, it's fairly easy:</p><pre>&gt; hg export tip –-output 12345-fix-broken-foo.patch
</pre>
<p>When naming the patch file, please include the issue number and a very brief description in the name of the file.</p>
<p>If the patch has more than one commit, you'll need to <a href="http://www.selenic.com/mercurial/hg.1.html#specifying-multiple-revisions">specify the revisions</a> to export. In this example, we take all of the commits from revision 123 and to the tip:</p><pre>&gt; hg export 123: –-output 12346-fix-broken-bar.patch</pre>
<p>If there are other revisions (such as merge commits) intermixed with work commits, it is still possible to produce a clean patch, but you'll need to use the <a href="http://www.selenic.com/mercurial/hg.1.html#specifying-revision-sets">full revision set query language</a> to do it. In that case you're probably better off creating a fork, merging it in, pushing to it, and sending a pull request.</p>
<p>Once the patch is created, attach it to the appropriate issue and someone should pick it up. If we miss it (sorry!), just send an email to <a href="http://ironpython.net/support/">the mailing list</a> to remind us.</p>

<small>(This is based on [[a blog post by Jeff Hardy|http://jdhardy.blogspot.com/2010/11/developing-ironpython-with-mercurial.html]])</small>