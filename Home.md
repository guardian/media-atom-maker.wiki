This is a simple tool to demonstrate the creation of media atoms.

Using it you can:

+ Create a new Atom
+ Add youtube URLs to that Atom as "assets"
+ Publish the atom to the kinesis stream (which will cause CAPI to index it)
+ Add another asset and republish
+ Revert to an older version of the video

Build automation is done using [CirleCI](https://circleci.com/gh/guardian/media-atom-maker), and then deployment is handled by RiffRaff.

Currently there is only a `CODE` stack, you can visit it here:

http://media-ato-mediaato-12x6tngg51osh-1809533230.eu-west-1.elb.amazonaws.com/atoms