**[QIIME 2](https://qiime2.org) has succeeded QIIME 1 as of 1 January 2018. QIIME 1 is no longer officially supported**, as our development and support efforts are now focused entirely on QIIME 2. For more information, see our blog post: [QIIME 2 has succeeded QIIME 1](https://qiime.wordpress.com/2018/01/03/qiime-2-has-succeeded-qiime-1/).

QIIME 1 users should transition from QIIME 1 to [QIIME 2](https://qiime2.org). If you're new to QIIME, you should start by learning [QIIME 2](https://qiime2.org), not QIIME 1.

This forum is no longer officially moderated by the QIIME development team. While developers and users may occasionally answer questions here, we are not regularly monitoring this forum or replying to questions.

**To get help with [QIIME 2](https://qiime2.org), please visit the [QIIME 2 Forum](https://forum.qiime2.org).**


***

<details>
<summary>View previous content of this page</summary>

# Table of contents

* [Useful resources](#useful-resources)
* [Learning QIIME](#learning-qiime)
* [Getting help with QIIME](#getting-help-with-qiime)
* [Reporting bugs and requesting new features](#reporting-bugs-and-requesting-new-features)

# Useful resources

The following resources may be helpful when learning and using QIIME.

## QIIME resources

- QIIME homepage: [qiime.org](http://qiime.org)

- QIIME script index: [scripts.qiime.org](http://scripts.qiime.org)

- QIIME workshops: [workshops.qiime.org](http://workshops.qiime.org)

- QIIME help videos: [videos.qiime.org](http://videos.qiime.org)

To print configuration and version info for QIIME and its dependencies, run:
    
    print_qiime_config.py

## Educational resources

- [Gut Check: Exploring Your Microbiome (Coursera)](https://www.coursera.org/learn/microbiome)
- [An Introduction To Applied Bioinformatics](http://readIAB.org/)
- Guide to statistical analysis in microbial ecology: [GUSTA ME](http://mb3is.megx.net/gustame)

## Scientific computing resources

- Software Carpentry (educational resources for Linux and scientific computing): [software-carpentry.org](http://software-carpentry.org)

- StarCluster (building AWS-based clusters): [star.mit.edu/cluster](http://star.mit.edu/cluster)

- IPython, and the IPython Notebook: [ipython.org](http://ipython.org)

## Related projects

- QIIME is powered by scikit-bio: [scikit-bio.org](http://scikit-bio.org)

- Qiita, QIIME-powered microbiome data storage and analysis: [qiita.microbio.me](http://qiita.microbio.me)

- biocore, collaboratively developed bioinformatics software: [github.com/biocore](http://github.com/biocore)

# Learning QIIME

To get started with learning QIIME, you should begin with the [QIIME tutorials](http://qiime.org/tutorials/index.html). 

Once you've worked through the *Getting Started* tutorials, you can begin to branch out to some of the additional functionality. You can browse the available QIIME scripts in the [QIIME script index](http://scripts.qiime.org), which provides links to their help text. Most of the QIIME scripts contain usage examples that are based on real data. To try these usage examples, you can download the files from the corresponding directory in [``qiime_test_data``](https://github.com/biocore/qiime/tree/master/qiime_test_data). These files can also serve as examples of what your input files should look like. The same help text that is linked from the [QIIME script index](http://scripts.qiime.org) is also available by calling a QIIME script with the ``-h`` option (for example ``print_qiime_config.py -h``).

QIIME workshops offer the opportunity to learn from the QIIME developers in person, and typically cover QIIME and microbial community analysis, and provide an opportunity to gain hands-on experience with QIIME. Attending a QIIME workshop or hosting an official QIIME workshop at your location are excellent opportunities to get started with QIIME. See the [QIIME workshop page](http://workshops.qiime.org) for details.

# Getting help with QIIME

The [QIIME Forum](http://forum.qiime.org) is your primary resource for getting help with QIIME. Going to the QIIME Forum for help is much more efficient than contacting developers directly, as we have a large team of QIIME developers who regularly monitor the forum. **We try to respond to questions posted on the QIIME Forum within one work day. On the other hand, if you email a QIIME developer directly, it may take days or weeks to get a response.** Additionally, providing technical support for QIIME in a public forum allows us to reduce our support burden because other users can learn from our answers to your questions. This allows the developers to focus more time on improving QIIME and on our own research projects. 

Before posting a question on the QIIME Forum, you should begin by searching to see if your question has already been answered. A good way to do this is to post an error message that you received in the search box. 

If you can't find an answer to your question, you should post a new question. Taking the following steps when asking a question on the QIIME forum will help you to get the quickest response.

**Step 1**

Most importantly, you should create a small test data set that reproduces the error that you're getting, and send that data to us along with the exact command that is generating the error. This allows us to attempt to reproduce the error on our end, which makes it much faster to sort out what's going on than going back-and-forth with questions by e-mail.

For example, if you're trying to align 100,000 sequences with ``align_seqs.py``, and getting a failure, try to reduce that data set down to the smallest number of sequences that will reproduce that error, and send that fasta file. To do this, copy the fasta file (don't modify your original) and start extracting sequences from the file. Re-run the command that failed on the smaller input file(s), and then send us the smallest file that recreates the error you were seeing with the full file. 

For example, try extracting the first sequence and see if you get the error. From the command line, call: 

```
head -n 2 seqs.fasta > first_seq.fasta
```

to extract the first sequence (assuming that your fasta file is using the one-line-per-sequence format). If this gives the error, then sends us the ``first_seq.fasta`` file. If not, try increasing the number of sequences in that file, or try only running the last sequence in the file using ``tail`` instead of ``head``.

Be sure to send all of the files necessary to generate the error, and any files that are getting created in failed run. If this is a workflow script, be sure to include any parameters file that you are using. The best thing to do is create a directory (e.g., ``align_seqs_failure_<your_name>``) which contains all of the input files, run the command in that directory, save the command and output in a notes.txt file in that directory, zip it up, and send it with the command and output also in the e-mail.

For tips on how to send us files, see the note on 'Sending files to the QIIME developers' below.

**Step 2**

Once you've reduced to the smallest set of sequences that recreate the error, send us the exact command that you ran and the full error message that is being generated. Cut and paste this from the terminal.

**Step 3**

Run:

```
print_qiime_config.py -tf
```

in the terminal, and paste all of the text that is printed into the e-mail to us. This gives us information on what version of QIIME and its dependencies you are using.

If this seems like a lot of work to do before sending us a message, remember that we will end up asking you for it anyway at some point. By not having to wait for us to bounce questions back to you, you get your answer faster, and putting it together will help you improve your skills at debugging command line application issues. We find that in a lot of cases, running through step 1 above allows the user to figure out what the problem is on their own (e.g., this process would quickly let you figure out if a file ending with ``.fasta`` was not really a fasta file).

**Sending files to the QIIME developers**
[Dropbox](https://www.dropbox.com/) (OS X/Windows/Linux) is a convenient (and free!) tool for sharing small data sets. See their help on [publicly sharing files](https://www.dropbox.com/help/20). This will allow you to publicly share a zip file, for example.

# Reporting bugs and requesting new features

If you think you've identified a bug in QIIME, you should post it to the [QIIME issue tracker](http://github.com/qiime/qiime/issues). If there is a feature that you're interested in seeing a future version of QIIME, the [QIIME issue tracker](http://github.com/qiime/qiime/issues) is also the place to post that. 
</details>