---
layout: post
title: "12 Posts on 12c: CTAS with Statistics"
date: 2014-12-09 16:30:00 +0000
tags: ["12c", "tcoug", "stats"]
excerpt: "When executing a CREATE TABLE AS SELECT statement, new statistics are generated for this new database object. Unlike other features in this series, this is default behavior: BIG WIN. Create the…"
redirect_from:
  - /2014/12/12-posts-on-12c-ctas-with-statistics.html
---
When executing a CREATE TABLE AS SELECT statement, new statistics are generated for this new database object. Unlike other features in this series, this is default behavior: BIG WIN.  

Create the table.  

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEinfMxyCrodDKzYhKMqpJ-h3fdsO4S4WcUSIBpgFV23_4ppzFhfd2Q1FI7NVo6J06bY0_yxTyuN2Z4Ku37ghoL9NMhTUFTFz0pqj-9yUMz4Mt-8IijwN9ubBzEiSB20EDbwNqF6nuKyLgE/s1600/Screen+Shot+2014-12-05+at+12.52.31+PM.png)

Look, we have some statistics!   

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgr-tQ7AYpbL5yA02jcews-TMVL29IfNa0LV-ldHVOdi4o2i599smFhknW-HJimLGLNZj-n0FA18OA32US9tTR9aZvtlyE46UH80gvm4k1zfJEfmg8WLJ5W5n39qU1iAquZmlpRTVsu3Yk/s1600/Screen+Shot+2014-12-05+at+12.52.50+PM.png)

and column statistics!

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEg-UXrAcvIJbap46bVu7fA4Soq2xgIQjuvJQJvWZPkEnT6nGdZqZXaA55fjln_Q8-dO8CObTRL1E8-fkecKYDn9ldI-zdQ8VYa5TRpLY7gpDYk8mG-QUj61DLGflq6edvC0R-xnHHpvApA/s1600/Screen+Shot+2014-12-05+at+12.56.21+PM.png)

and histograms!

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhjylmdK1G4kPCLj8fvo_dko_35kcJA43YesBVl-PPMZPbrUlv7P_gyIHyVbCzRjzNp_T4_U2EQ0xyPeg-mNncsVgAZTAWQ3S3zEt4cL6emSMuaJ8FFJYVyHu9-No7wQQd6u4JOqet6KcY/s1600/Screen+Shot+2014-12-05+at+12.55.27+PM.png)

 It's just that simple.
