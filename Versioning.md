### Introduction

For transparency and insight into our release cycle, and for striving to maintain backward compatibility, Gleez used a simple set of rules and requirements that dictate how version numbers are assigned and incremented. This set of rules is named **Semantic Versioning**.


### How is it used in practice

Releases will be numbered with the following format:

`<major>.<minor>.<patch>`

And constructed with the following guidelines:

* Breaking backward compatibility bumps the major (and resets the minor and patch)
* New additions without breaking backward compatibility bumps the minor (and resets the patch)
* Bug fixes and misc changes bumps the patch


### Links

* [Semantic Versioning ](http://semver.org/)
* [RFC 2119](http://www.ietf.org/rfc/rfc2119.txt)
* [Wikipedia &mdash; Software versioning](http://en.wikipedia.org/wiki/Software_versioning)