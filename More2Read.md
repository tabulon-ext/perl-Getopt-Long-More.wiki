

For the moment, this is just a place to note down lists of other modules to look into at some point.

It's just a reading list, basically; without any further implications. 

---

Before all, there is of course [GOL][GOL] itself, which [GLM] claims to be a drop in replacement.

Then there is the [blog series on Getopt modules][perlancar-blog-series-on-Getopt-modules] that @perlancar wrote a few years back.


Apart form that, we had already identified a few modules with which we may wish 
for GLM to reach feature parity (conceptually, at least):

  - [Getopt::Long::Complete][Getopt::Long::Complete]
  - [Getopt::Long::Subcommand][Getopt::Long::Subcommand]
  
  - [GLD][GLD], et. al.
  - [MooX::Options], et. al.
  - [MooseX::Getopt], et. al.

There may be some others to look into, e.g. : 

  - [App::Options][App::Options]   # in Betwee
  - [Getopt::Flex][Getopt::Flex]
  - [Getopt::Lucid][Getopt::Lucid]
  - [Smart::Options][Smart::Options]


And perhaps a couple that take the docs-first approach:

  - [Docopt][Docopt] , which is a perl "port" adaptation of cross-language [docopt][docopt.org]
  - [Getopt::Euclid][Getopt::Euclid]
  
And then a few exotic ones:

  - [App::Spec][App::Spec]     # interesting concept
  - [Getopt::Attribute][Getopt::Attribute]


  
Any others you can think of ?

And then there are a few CLI frameworks to inspire from and/or at least 
which could benefit if some of their `GetOpt` related work is done at a lower layer:

  - [App::CLI][App::CLI]
  - [App::Cmd][App::Cmd]

  
  - [CLI::Osprey][CLI::Osprey]
  - [CLI::Startup][CLI::Startup]
  
  - [MooX::Cmd][MooX::Cmd]
  - [Perinci::CmdLine][Perinci::CmdLine]

( Of course, there is no shortage of `Getopt::*` modules out there on CPAN.
BTW, this may by itself be taken as a sign that there is a something wrong going on...)



---

[App::CLI]: https://metacpan.org/pod/App::CLI
[App::Cmd]: https://metacpan.org/pod/App::Cmd
[App::Options]:https://metacpan.org/pod/App::Options
[App::Spec]: https://metacpan.org/pod/App::Spec

[CLI::Osprey]: https://metacpan.org/pod/CLI::Osprey
[CLI::Startup]: https://metacpan.org/pod/CLI::Startup

[Docopt]: https://metacpan.org/pod/Docopt
[docopt.org]: http://docopt.org/

[Getopt::ArgvFile]: https://metacpan.org/pod/Getopt::ArgvFile
[Getopt::Attribute]: https://metacpan.org/pod/Getopt::Attribute
[Getopt::Euclid]: https://metacpan.org/pod/Getopt::Euclid
[Getopt::Flex]: https://metacpan.org/pod/Getopt::Flex
[Getopt::Lucid]: https://metacpan.org/pod/Getopt::Long

[Getopt::Long::Complete]: https://metacpan.org/pod/Getopt::Long::Complete
[Getopt::Long::Subcommand]: https://metacpan.org/pod/Getopt::Long::Subcommand

[GLD]: https://metacpan.org/pod/Getopt::Long::Descriptive
[GLM]: https://metacpan.org/pod/Getopt::Long::More
[GOL]: https://metacpan.org/pod/Getopt::Long

[MooseX::Getopt]: https://metacpan.org/pod/MooseX::Getopt
[MooX::Cmd]: https://metacpan.org/pod/MooX::Cmd
[MooX::Options]: https://metacpan.org/pod/MooX::Options

[Smart::Options]: https://metacpan.org/pod/Smart::Options

[Perinci::CmdLine]: https://metacpan.org/pod/Perinci::CmdLine
[perlancar-blog-series-on-Getopt-modules]: https://perlancar.wordpress.com/2016/12/01/getopt-modules-01-getoptlong/




