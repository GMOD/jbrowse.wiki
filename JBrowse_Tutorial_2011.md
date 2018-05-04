---
title: JBrowse Tutorial 2011
permalink: /JBrowse_Tutorial_2011/
---

Prerequisites
-------------

These have <b>already been set up</b> on the VM image.

Perl:

-   [BioPerl 1.6](/BioPerl "wikilink")
-   -   (optional, for speed)

-   -   -   -

System packages:

-   libpng12-0
-   libpng12-dev

Optional, for BAM files:

-   samtools, and its dependency libncurses5-dev
-   perl module:

<div class="dont">
And this is how they were installed: <b>(don't do this)</b>

    $ sudo apt-get install git-core libpng12-0 libpng12-dev libncurses5-dev
    $ cd ~/Documents/Software
    $ wget http://sourceforge.net/projects/samtools/files/samtools/0.1.7/samtools-0.1.7a.tar.bz2
    $ tar xjf samtools-0.1.7a.tar.bz2
    $ cd samtools-0.1.7a/
    $ make
    $ sudo cpan
    cpan[1]> install Bio::DB::Das::Chado Bio::DB::Sam JSON JSON::XS PerlIO::gzip Heap::Simple Heap::Simple::XS Devel::Size

</div>
Also: make sure you can Copy/paste from wiki.

Shell tricks:

-   Tab completion
-   History
-   History search

JBrowse Introduction
--------------------

How and why [JBrowse](/JBrowse "wikilink") is different from most other web-based genome browsers, including [GBrowse](/GBrowse "wikilink").

More detail: [paper](http://genome.cshlp.org/content/19/9/1630.full)
 [Media:JBrowse_GMOD_Meeting_2011.pdf](/Media:JBrowse_GMOD_Meeting_2011.pdf "wikilink")

JBrowse arch
------------

[||600px](/Image:Jbrowse_arch.png "wikilink")

Setting up JBrowse
------------------

### Getting JBrowse

<div class="dont">
-   Install git **(This has already been done in the VMware image.)**

<!-- -->

    $ sudo apt-get install git-core

</div>
-   prepare a directory for JBrowse

`$ `<span class="enter">`cd /var/www`</span>
`$ `<span class="enter">`sudo mkdir jbrowse`</span>
`$ `<span class="enter">`sudo chown gmod.gmod jbrowse`</span>

-   download it from github

`$ `<span class="enter">`git clone `[`git://github.com/jbrowse/jbrowse.git`](git://github.com/jbrowse/jbrowse.git)` jbrowse`</span>

(or alternately)

`$ `<span class="enter">`git clone `[`https://github.com/jbrowse/jbrowse.git`](https://github.com/jbrowse/jbrowse.git)` jbrowse`</span>

### Starting Point

Visit in web browser: <http://localhost/jbrowse/>

You should see just a blank white page.

### Basic Steps

Setting up a JBrowse instance with feature data goes in three basic steps:

1.  Specify reference sequences
2.  Load feature data
3.  Collect feature names

### Data from a database

Here, we'll use the [Chado](/Chado "wikilink") adapter; other common database adapters are and .

Starting config file: `~/Documents/Data/jbrowse/first-config.json`

    {
      "description": "Pythium",
      "db_adaptor": "Bio::DB::Das::Chado",
      "db_args": { "-dsn": "dbi:Pg:dbname=chado",
                   "-user": "gmod",
                   "-pass": ""},

    ...

#### Specify reference sequences

The first script to run is `bin/prepare-refseqs.pl`; that script is the way you tell JBrowse about what your reference sequences are. Running `bin/prepare-refseqs.pl` also sets up the "DNA" track.

Run this from within the `/var/www/jbrowse` directory (you could run it elsewhere, but you'd have to explicitly specify the location of the data directory on the command line).

`$ `<span class="enter">`cd /var/www/jbrowse`</span>
`$ `<span class="enter">`bin/prepare-refseqs.pl --conf ~/Documents/Data/jbrowse/first-config.json \`
`    --refs scf1117875582023`</span>

Visit in web browser: you should new see the JBrowse UI (and if you zoom all the way in, some sequence)

#### Load Feature Data

Next, we'll use `biodb-to-json.pl` to get feature data out of the database and turn it into [JSON](/gmod:Glossary#JSON "wikilink") data that the web browser can use.

Add a basic track definition; this will tell `biodb-to-json.pl` what features to put into the track, and how the track should look:

<javascript>...

` "TRACK DEFAULTS": {`
`   "class": "feature"`
` },`

` "tracks": [`
`   {`
`     "track": "gene",`
`     "key": "Gene",`
`     "feature": ["gene"],`
`     "autocomplete": "all",`
`     "class": "feature2",`
`     "urlTemplate": "`[`http://www.google.com/search?q`](http://www.google.com/search?q)`={name}"`
`   }`
` ]`

}</javascript>

`track` specifies the track identifier (a unique name for the track, for the software to use). This should be just letters and numbers and - and _ characters; using other characters makes things less convenient.

`key` specifies a human-friendly name for the track, which can use any characters you want.

`feature` gives a list of feature types to include in the track.

`autocomplete` including this setting makes the features in the track searchable.

`urltemplate` specifies a URL pattern that you can use to link genomic features to specific web pages.

`class` specifies the [CSS](/gmod:Glossary#CSS "wikilink") class that describes how the feature should look. The classes are specified in the `genome.css` file:

`$ `<span class="enter">`less genome.css`</span>

For this particular track, I've specified the `"feature2"` class which looks like this in the CSS file:

<javascript>.plus-feature2, .minus-feature2 {

`   position:absolute;`
`   height: 15px;`
`   background-repeat: repeat-x;`
`   cursor: pointer;`
`   min-width: 1px;`
`   z-index: 10;`

}

.plus-feature2 { background-image: url('img/plus-herringbone16.png'); }

.minus-feature2 { background-image: url('img/minus-herringbone16.png'); }</javascript>

Run the `bin/biodb-to-json.pl` script with this config file to set up this track:

`$ `<span class="enter">`bin/biodb-to-json.pl --conf ~/Documents/Data/jbrowse/first-config.json`</span>

(visit in web browser: you should see a new gene track)

#### More complex track

Now we'll add a second track; this one will have subfeatures. This snippet is from: `~/Documents/Data/jbrowse/second-config.json`

<javascript>...

`   {`
`     "track": "match",`
`     "key": "Matches",`
`     "feature": ["match"],`
`     "autocomplete": "all",`
`     "subfeatures": true,`
`     "class": "generic_parent",`
`     "subfeature_classes": {`
`         "match_part": "match_part"`
`     },`
`     "clientConfig": {`
`         "subfeatureScale": 20`
`     }`
`   }`

...</javascript>

`$ `<span class="enter">`bin/biodb-to-json.pl --conf ~/Documents/Data/jbrowse/second-config.json`</span>

(visit in web browser: you should see a new track, which has subfeatures if you're zoomed in far enough)

#### Collect feature names

When you generate JSON for a track, if you specify `"autocomplete"` then a listing of all of the names/IDs from that track (along with the locations of the corresponding features) will also be generated.

The `bin/generate-names.pl` script collects those lists of names from all the tracks and combines them into one big tree that the client uses to search.

`$ `<span class="enter">`bin/generate-names.pl -v`</span>

Visit in web browser, search for feature name: e.g.,


**maker-scf1117875582023-snap-gene-0.3**

### Data from flat files

We're going to recreate a JBrowse instance from a different data source: flat files.

First, wipe the slate clean by removing the `data` directory:

`$ `<span class="enter">`rm -r data`</span>

If you visit your JBrowse instance in a web browser, you'll see a blank screen again

#### Sequences

To import sequence data from a fasta file into a JBrowse instance, use `prepare-refseqs.pl` with the `--fasta` argument:

`$ `<span class="enter">`bin/prepare-refseqs.pl --fasta ~/Documents/Data/jbrowse/scf1117875582023.fasta`</span>

Visit in web browser; you should see a second reference sequence.

#### Features

To get feature data from flat files into JBrowse, use `flatfile-to-json.pl`. We'll use some more of the data from the [MAKER](/MAKER "wikilink") session:

`$ `<span class="enter">`bin/flatfile-to-json.pl \`
`    --gff /home/gmod/Documents/Data/maker/example2_pyu/finished.maker.output/gff/scf1117875582023.gff \`
`    --type match --getSubs --tracklabel "gff_match" --key "GFF match" \`
`    --cssclass generic_parent --subfeatureClasses '{"match_part": "generic_part_a"}'`</span>

Visit in web browser; you should see a new "GFF match" track.

#### BAM data

To incorporate data from a BAM source:

`$ `<span class="enter">` bin/bam-to-json.pl \`
`    --bam ~/Documents/Data/jbrowse/simulated-sorted.bam \`
`    --tracklabel BAM_data --key "BAM Data"`

### Quantitative data

JBrowse can also display quantitative data in the wiggle format. JBrowse processes wiggle files with a C++ program, which you have to compile:

`$ `<span class="enter">`make`</span>

Now you can process the wiggle file:

`$ `<span class="enter">`bin/wig-to-json.pl --wig ~/Documents/Data/jbrowse/pyu.wig \`
`    --tracklabel "coverage_wig" --key "Wiggle Coverage" --min 0 --max 50`</span>

Visit in web browser

Common Problems
---------------

-   JSON syntax errors

Other links
-----------

-   Config file ref: <http://jbrowse.org/code/jbrowse-master/docs/config.html>
-   DIV test: <http://jbrowse.org/test/boatdiv/boat.html>

[Category:2011 Spring Training](/Category:2011_Spring_Training "wikilink") [Category:Tutorials](/Category:Tutorials "wikilink") [Category:JBrowse](/Category:JBrowse "wikilink")