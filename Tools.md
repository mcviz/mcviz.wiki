Tools can be specified on the command line using -t<ToolName>

Many tools can be specified; and some can be specified repeatedly.
Kinks
---------
Summarizes particles that recoil against the system (momentum or color changes) . They appear as "kinks" in lines.

Gluballs
-----------
Summarizes gluon-gluon interaction into one big "glue-ball" vertex. You should probably call -tLoops after this...

Loops
---------
Drops particles which start and end at one vertex; for example after Gluball summary there will be many gluons that start and end at the gluball vertex.

Chainmail
---------------
Summarizes multiple Particles that start and end at the same vertex. This reduces the "Chainmail look" that you get when you use -sFancyLines and -tGluballs on a QCD event.

Clusters
-------
Summarizes clusters (particles after a hadronization vertex) into one "particle". A hadronization vertex is one where there is are at least a colored-only object and an anti-colored only object going in, and no colored objects coming out.

Pluck
---------
Pick out one vertex and just display it with its incoming and outgoing particles. Useful for unsummarizing; but currently not really usable since we have no way of specifying which vertex...

Unsummarize
--------------------
Undo one level of summarization (gluball, kinks or jets). Useful with pluck
