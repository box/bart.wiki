Bart is an ever evolving project.

Long ago, it started with a different coding standards and did not use namespaces. A concerted effort was made to migrate the entire code base, but sections were missed or, for legacy, could not be changed. From time to time, you may encounter these sections. I try to call them out by linking this page.

Some things you might notice,
* Use the [[Witness]] class. This should be replaced with [[Log4PHP]].
* Underscores in names! These should almost always go away.
* Confusing use of configuration files. These should be replaced with [[Configuration]] classes.