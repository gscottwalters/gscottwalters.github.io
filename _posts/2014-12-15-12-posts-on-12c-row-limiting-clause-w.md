---
layout: post
title: "12 Posts on 12c: Row-Limiting Clause w/ Effective Dated Rows"
date: 2014-12-15 15:30:00 +0000
tags: ["PeopleSoft", "12c", "tcoug", "sql"]
excerpt: "I have the extreme pleasure to work with several PeopleSoft applications. Keen readers of this blog series may have noticed this already; plus 10 Internet points if you did. PeopleSoft makes create…"
redirect_from:
  - /2014/12/12-posts-on-12c-row-limiting-clause-w.html
---
I have the extreme pleasure to work with several PeopleSoft applications. Keen readers of this blog series may have noticed this already; plus 10 Internet points if you did. PeopleSoft makes create use of effective dated rows. (note to self, write a blog post on managing effective dated rows some day). 

When querying a table with effective dates, we usually end up with a query like so: 

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiHTu3IfQjToXJ4FLnZP7l_zqbsiW3-hCGepIameDRSy5dwLBrT4rvfR_DyWZWUgQwvm05fI7t8dvktO0zf-jpDKHbwMBKUTki9KAmRzVJtM97pfankuXcOG_eqrK_Z4CnJxwgC2WnSTBc/s1600/effdt.png)

 In this case, we are selecting the most recent row according to the maximum effective date and the maximum effective sequence. One might expect that the explain plan for this could be terrible, but it's actually not bad. We indexed properly.  

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjVjEj_93wVQHtK_0Nd84HbGV-kiz5qig9TLtSkU3Qog5i9rLkzRin1PJ4VmCMay7TmBzZgkSi3BiE7tqtPW19Krra_Mo3XaxVDr9LGlAGwBpTPuqSjkiMCTXoenX6n7kpgtaQg2PfqdUk/s1600/effdt2.png)

 Actually, this is a pretty good explain plan, so good in-fact that I wasn't sure how Oracle would improve on this, but I wouldn't have got this far if there wasn't some good pay off at the end.

We can re-write this SQL to use the row-limiting clause, and order by to get the same result, like so:  

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiWg_4fdzz78QBtuI4DCrovOgxtPsE7nXLgPuKP_IfcfK7lZKCz-viJ4IDMw3DbPEpTGzArzvQ_uEXnZZdw_hY1G8EEZ1ZdhyUQwHJCehl96Gl30k5HcVO4EIssy_H4mEZuyWtXyumQfMY/s1600/effdt3.png)

At the very least, this looks cleaner and it easier to read. But the explain plan is pretty amazing: 

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgdAAVpVSssg9reziZkwQCWnYFhLma3yHftmllxa3_jpHBIpOQ9qcwq5HIkxlvMQbvHSN9G7Ty4YC8GoPAn99qEePoJiL8yogDLeHYF9qtMQsaRwoa-Mt667is3MD2Ko0uwLsiSgHN0zD8/s1600/effdt4.png)

Cost goes down, bytes returned are reduced, and we have an accurate data set returned. This is a pretty simple example, but more complete procedures which require effective dated rows would benefit from this type of re-write. 

NOTE: this is \#11 in a series of 12. Tomorrow, will be the final installment.
