# Security policy

People use OpenRung where a mistake in our code could put them at risk. If you
find a security problem, please tell us privately first.

## How to report

Email [admin@openrung.org](mailto:admin@openrung.org) with "Security" in the
subject line. Say what you found, in which version, and how to reproduce it. If
you live behind censorship, don't use a mail service based in your country.

Please don't open a public issue. Test on your own copy, not on the running
network or on anyone else's device or relay: people depend on them. A relay
started with the normal setup joins the running network, so use our
[network lab](https://github.com/openrung/openrung/tree/main/test/e2e) instead.
It runs a broker, relays and a client on your own machine, cut off from the
internet.

## What happens next

- We aim to answer within a week.
- We tell you whether we can confirm the problem, and what we plan to do.
- When the fix is released, we credit you if you'd like that.

Please give us time to release a fix before you publish anything. Our users need
it before attackers read about it.

## What this covers

The code in the public repositories at <https://github.com/openrung>. Problems in
Xray-core, sing-box or another project we build on are best reported to that
project. Tell us too if they affect OpenRung.
