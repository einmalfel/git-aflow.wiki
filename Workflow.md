Development goes in topic-branches. Each topic-branch belongs to one of “iterations” ([[Iteration]] is a section of git history in which all branches are started from same commit in master; each [[iteration]] has its own develop and staging branches).

When a [[topic]] is finished, developer invokes the tool (`git af finish`) that checks whether there is a topic(s) in develop that may produce merge-conflict with the finished one. If no, current [[topic]] itself gets merged into develop. If there is such [[topic]] (let's name it TopicA), tool suggests to merge it (`git af merge TopicA`) into current one. Also, if TopicA isn't yet merged into staging, developer could revert it from develop (`git af checkout develop && git af revert TopicA`) and merge then finish his topic. If TopicA is merged into staging, it is considered accepted by maintainer (developers generally don't have write-access to staging) and could not be reverted from develop until it gets reverted from staging.

Once get merged into develop, [[topic]] may be merged w/o any conflicts into any branch of [[iteration]] it belongs to. Exact [[topic]] lifecycle between merging into develop and merging into master may vary and depend on particular workflow.

For instance, maintainer may just pick topics he likes into staging (`git af checkout staging && git af merge TopicA TopicB...`) until there is enough features. After some testing, (s)he could merge all topics from staging into master (`git checkout master && git af merge -a`) and tag a release. 

Alternatively (s)he could compound a testing branch of all master topics + some of staging topics:

    git af start TestBranchName
    git af merge --all --source master
    git af merge --source staging TopicA TopicB TopicC

Then, ask QA to test TestBranchName, then merge these topics into master (`git checkout master && git af merge -a -s TestBranchName`).