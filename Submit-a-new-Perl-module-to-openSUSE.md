# How to submit a new Perl module to openSUSE

First, the module needs to be submitted to [devel:languages:perl](https://build.opensuse.org/project/show/devel:languages:perl).

From there, it can be submitted to [openSUSE:Factory](https://build.opensuse.org/project/show/openSUSE:Factory).

All CPAN modules are automatically updated and built in one of the CPAN-A, CPAN-B, ... projects you can find here:
[Subprojects of devel:languages:perl](https://build.opensuse.org/project/subprojects/devel:languages:perl).

# Submit to devel:languages:perl

Let's take [CPAN-Y](https://build.opensuse.org/project/show/devel:languages:perl:CPAN-Y), for example.
Suppose you want to submit [perl-YAML-PP-Ref](https://build.opensuse.org/package/show/devel:languages:perl:CPAN-Y/perl-YAML-PP-Ref).

## Branch

If you have an account and are logged in, you should see a "Branch package" link. Click that and just go with the default options and click on "Branch". It will create a project under your `home:username` directory.

## Metadata

Fill out the meta data. Under the package name, there is an "Edit" button.

### Title

Fill in the module abstract, that you usually find under the NAME header on metacpan.
[YAML::PP::Ref](https://metacpan.org/pod/YAML::PP::Ref)
```
NAME
YAML::PP::Ref - Generated Reference Parser backend for YAML::PP
```
"Generated Reference Parser backend for YAML::PP"

### URL

https://metacpan.org/pod/YAML::PP::Ref

### Description

Copy the description from the metacpan page, but cut it if it gets too long. Ideally it should be the first 3 paragraphs.

Click "Update".

## Submit

If all builds are green, it's ready to submit to [devel:languages:perl](https://build.opensuse.org/project/show/devel:languages:perl).

In the navigation, click on "Submit Package".

* Target project: devel:languages:perl
* Target package: perl-YAML-PP-Ref
* Reason for submitting

## Unsuccessful build

If one of the build says "Unresolvable", you need to submit the mentioned depenmdencies first.

If the build says "Failed", look into the log and check if there is already an upstream issue about the failure, or if the module would need additional manual dependencies added, like C libraries, for example.