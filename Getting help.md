Learning QIIME
--------------

To get started with learning QIIME, you should begin with the [QIIME tutorials](http://qiime.org/tutorials/index.html). 

Once you've worked through the *Getting Started* tutorials, you can begin to branch out to some of the additional functionality. You can browse the available QIIME scripts in the [QIIME script index](http://scripts.qiime.org), which provides links to their help text. Most of the QIIME scripts contain usage examples that are based on real data. To try these usage examples, you can download the files from the corresponding directory in [``qiime_test_data``](https://github.com/biocore/qiime/tree/master/qiime_test_data). These files can also serve as examples of what your input files should look like. The same help text that is linked from the [QIIME script index](http://scripts.qiime.org) is also available by calling a QIIME script with the ``-h`` option (for example ``print_qiime_config.py -h``).

If you'd like some in-person time with the QIIME developers, where you can learn about QIIME and microbial community analysis and gain hands-on experience with QIIME, you can attend a QIIME workshop or get in touch about hosting an official QIIME workshop at your location. See the [QIIME workshop page](http://workshops.qiime.org) for details.

Getting help with QIIME
-----------------------

The QIIME Forum is your primary resource for getting help with QIIME. You should begin by searching the QIIME Forum to see if your question has already been answered. If not, you should post a new question. There are a few steps you can take when asking a question on the QIIME forum to help get the quickest response.

### Step 1

Most importantly, you should create a small test data set that reproduces the error that you're getting, and send that data to us along with the exact command that is generating the error. This allows us to attempt to reproduce the error on our end, which makes it much faster to sort out what's going on than going back-and-forth with questions by e-mail.

For example, if you're trying to align 100,000 sequences with ``align_seqs.py``, and getting a failure, try to reduce that data set down to the smallest number of sequences that will reproduce that error, and send that fasta file. To do this, copy the fasta file (so you don't mess with your original) and start extracting sequences from the file and re-testing. Try extracting the first sequence and see if you get an error. From the command line, call: 

```
head -n 2 seqs.fasta > first_seq.fasta
```

to extract the first sequence (assuming that your fasta file is using the one-line-per-sequence format). If this gives the error, then sends us the ``first_seq.fasta`` file. If not, try increasing the number of sequences in that file, or try only running the last sequence in the file using ``tail`` instead of ``head``. If you're using a template alignment (e.g. with PyNAST), do the same thing there: reduce to the smallest number of sequences that will recreate the error.

Be sure to send all of the files necessary to generate the error, and any files that are getting created in failed run. If this is a workflow script, be sure to include the parameters file that you are using. The best thing to do is create a directory (e.g., ``align_seqs_failure_<my_name>``) which contains all of the input files, run the command in that directory, save the command and output in a notes.txt file in that directory, zip it up, and send it with the command and output also in the e-mail.

### Step 2 

Once you've reduced to the smallest set of sequences that recreate the error, send us the exact command that you ran and the full error message that is being generated. Cut and paste this from the terminal.

For tips on how to send us files, see the note on 'Sending files to the QIIME developers' below.

### Step 3

Run:

```
print_qiime_config.py -tb
```

in the terminal, and paste all of the text that is printed into the e-mail to us. This gives us information on what version of QIIME and its dependencies you are using.

If this seems like a lot of work to do before sending us a message, remember that we will end up asking you for it anyway at some point. By not having to wait for us to bounce questions back to you, you get your answer faster, and putting it together will help you improve your skills at debugging command line application issues. We find that in a lot of cases, running through step 1 above allows the user to figure out what the problem is on their own (e.g., a file ending with ``.fasta`` is not really a fasta file). Finally, the less time that we spend on support, the more time we can spend on new features in QIIME and our own research.

### Sending files to the QIIME developers
[Dropbox](https://www.dropbox.com/) (OS X/Windows/Linux) is a convenient (and free!) tool for sharing small data sets. See their help on [publicly sharing files](https://www.dropbox.com/help/20). This will allow you to publicly share a zip file, for example.

Reporting bugs and requesting new features
------------------------------------------

Bugs and feature requests should be posted to the [QIIME issue tracker](http://github.com/qiime/qiime/issues). 