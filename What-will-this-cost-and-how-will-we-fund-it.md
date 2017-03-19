Writing software, using free tools like GitHub, doesn't cost us much. It costs a bit of electricity, a bit of bandwidth, a bit of computer time; but for people who already have electricity, internet and computers it's marginal. We can run betas on my server, which I pay for anyway, so again that effectively doesn't cost anything.

But when we go live to tens of thousands of users, there are going to be costs.

In the [Scaling document](https://github.com/simon-brooke/youyesyet/blob/master/doc/specification/scaling.md) I suggest that the database servers can be dockerised. Well, not really. The databases have to exist in real storage somewhere, and they have to sit on fairly big iron: we'll be asking for a lot of throughput. So we need to hire probably a couple of Linode servers (primary and hot failover) for each 'shard'. Each pair will cost us around £80/month.

My estimate is that peak load is probably about 700 transactions per second (see the scaling document). It's not impossible to handle that on one Postgres server, but it's pretty tight. So I think we're going to have to split the country into 'geographic shards', and, as load builds up, share those shards over more servers.

Serving the app itself is much simpler, for two reasons. One is that the app servers don't need persistent storage so they can easily be dockerised; the second is, because the single page app means that most of the compute happens at the client end, all the app server is doing most of the time is converting data from SQL to JSON and back again. So we can spin up app servers simply and cheaply, in something like the Amazon cloud; getting load balancing infrastructure designed and working for this needs to be done, but again the preparation is something that geeks can do in their spare time.

If we're renting a couple of servers per shard to run the database, there's no reason why one of them can't run an app server as well; that means that at times of low load we're only paying for the database servers which we're going to have have to pay for anyway. As load ramps up on sunny evenings, we can spin up docker instances dynamically as needed, provided we've done the ground work; and they will cost us a few pence per hour each. We don't need to keep them up 24/7. 

So assuming we have a pattern over the 18 months up to polling day

    +---------------------------+------------+------------+------------+------------+
    | Period                    | West       | East       | North      | Cost       |
    +---------------------------+------------+------------+------------+------------+
    | First nine months         | 1 shard                              |   £720     |
    +---------------------------+------------+-------------------------+------------+
    | Next six months           | 1 shard    | 1 shard                 |   £960     |
    +---------------------------+------------+------------+------------+------------+
    | Next two months           | 1 shard    | 1 shard    | 1 shard    |   £600     |
    |                           | + dockers  |            |            |            |
    +---------------------------+------------+------------+------------+------------+
    | Final month               | 2 shards?  | 1 shard    | 1 shard    |   £500     |
    |                           | + dockers  | + dockers  | + dockers  |            |
    +---------------------------+------------+------------+------------+------------+

So that's probably under £3,000 in server rental over the period, which is fairly manageable. We can easily crowd-fund that. There also needs to be an analysis server which replicates data from all the shards over night. That's probably a real physical machine which sits in someone's office somewhere, and we probably have to buy it. About £2500?

We will get the voters roll data soon after the campaign begins, if we register as a participating body or make and arrangement with some group who has registered. But I don't yet know what format it will come in and it certainly won't be geocoded. We can buy geocoding as a service; Google will geocode 2500 addresses a day for free, and charge 1 US$ for each 2000 extra. But we will have of the order of 1.5 million addresses to geocode, so we're going to need to budget around £1,000 for geocoding. Again, this isn't big money.

## System Administration

However, we're going to have to have good system administration. I think we need to have one sysadmin on on duty every evening that significant numbers of folk are out canvassing, which, towards the end of the campaign, will be every evening.

## Volunteer System Administration

If we're going to do this just on voluntary system administration, it would save a huge amount of money. But we would need a rota of about ten suitably qualified sysadmins, and we'd need systems to support their working as a team. This may be a big ask. If system administration fails at a key point, it will undermine confidence in the system.

## Professional system administration

The alternative is that we hire a good sysadmin - probably part time in the first nine months, but certainly full time towards the end. Such people don't come cheap, although we might find a pro-indy one who was prepared to work for cheap. But I think we would need to budget around £50-80,000 to pay that person, and that starts to look like serious money. This person would still need some volunteer help, as in the last few months cover will be needed every night.

## Summary

In summary I'm confident we can build this app and deliver it to the campaign inside £100,000 (with a paid sysadmin) or £15,000 (without). If we have something that works well by the end of this summer, it's worth trying to crowd-fund that. And we don't have to crowd fund it all in a oner - the first few months will be relatively cheap. If it works, I'm sure we will find the funding.