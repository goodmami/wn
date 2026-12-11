Migrating from the NLTK
=======================

This guide is for users of the `NLTK <https://www.nltk.org/>`_\ 's
``nltk.corpus.wordnet`` module who are migrating to Wn. It is not
guaranteed that Wn will produce the same results as the NLTK's module,
but with some care its behavior can be very similar.

Overview
--------

One important thing to note is that Wn will search all wordnets in the
database by default where the NLTK would only search the English.

>>> from nltk.corpus import wordnet as nltk_wn
>>> nltk_wn.synsets('chat')                 # only English
>>> nltk_wn.synsets('chat', lang='fra')     # only French
>>> import wn
>>> wn.synsets('chat')                      # all wordnets
>>> wn.synsets('chat', lang='fr')           # only French

With Wn it helps to create a :class:`wn.Wordnet` object to pre-filter
the results by language or lexicon.

>>> en = wn.Wordnet('omw-en:1.4')
>>> en.synsets('chat')                     # only the OMW English Wordnet

Looking up synsets by offset
----------------------------

Unlike NLTK's ``synset_from_pos_and_offset()``, Wn looks up a synset by
its identifier. Offsets are specific to a WordNet version. With
``omw-en:1.4``, which is based on Princeton WordNet 3.0, the identifier
includes the eight-digit, zero-padded offset and the part of speech.

>>> import wn
>>> from wn.util import synset_id_formatter
>>> en = wn.Wordnet('omw-en:1.4')  # install with wn.download('omw-en:1.4')
>>> omw_id = synset_id_formatter(prefix='omw-en')
>>> en.synset(omw_id(offset=2001858, pos='v'))
Synset('omw-en-02001858-v')

For an offset string such as ``wn:00981304a``, remove the ``wn:``
prefix, take the final character as the part of speech, and convert
the preceding digits to an integer. If a lookup with ``a`` fails, try
``s``: some sources label adjective satellites as ``a``, but Wn
distinguishes them in synset identifiers.

>>> offset = 'wn:00981304a'
>>> en.synset(omw_id(offset=int(offset[3:-1]), pos='s'))
Synset('omw-en-00981304-s')

Equivalent Operations
---------------------

The following table lists equivalent API calls for the NLTK's wordnet
module and Wn assuming the respective modules have been instantiated
(in separate Python sessions) as follows:

NLTK:

>>> from nltk.corpus import wordnet as wn
>>> ss = wn.synsets("chat", pos="v")[0]

Wn:

>>> import wn
>>> en = wn.Wordnet('omw-en:1.4')
>>> ss = en.synsets("chat", pos="v")[0]

.. default-role:: python

Primary Queries
'''''''''''''''

=========================================  ===============================================
NLTK                                       Wn
=========================================  ===============================================
`wn.langs()`                               `[lex.language for lex in wn.lexicons()]`
`wn.lemmas("chat")`                        --
--                                         `en.words("chat")`
--                                         `en.senses("chat")`
`wn.synsets("chat")`                       `en.synsets("chat")`
`wn.synsets("chat", pos="v")`              `en.synsets("chat", pos="v")`
`wn.all_synsets()`                         `en.synsets()`
`wn.all_synsets(pos="v")`                  `en.synsets(pos="v")`
=========================================  ===============================================

Synsets -- Basic
''''''''''''''''

===================  =================
NLTK                 Wn
===================  =================
`ss.lemmas()`        --
--                   `ss.senses()`
--                   `ss.words()`
`ss.lemmas_names()`  `ss.lemmas()`
`ss.definition()`    `ss.definition()`
`ss.examples()`      `ss.examples()`
`ss.pos()`           `ss.pos`
===================  =================

Synsets -- Relations
''''''''''''''''''''

==========================================  =====================================
NLTK                                        Wn
==========================================  =====================================
`ss.hypernyms()`                            `ss.get_related("hypernym")`
`ss.instance_hypernyms()`                   `ss.get_related("instance_hypernym")`
`ss.hypernyms() + ss.instance_hypernyms()`  `ss.hypernyms()`
`ss.hyponyms()`                             `ss.get_related("hyponym")`
`ss.member_holonyms()`                      `ss.get_related("holo_member")`
`ss.member_meronyms()`                      `ss.get_related("mero_member")`
`ss.closure(lambda x: x.hypernyms())`       `ss.closure("hypernym")`
==========================================  =====================================

Synsets -- Taxonomic Structure
''''''''''''''''''''''''''''''

================================  =========================================================
NLTK                              Wn
================================  =========================================================
`ss.min_depth()`                  `ss.min_depth()`
`ss.max_depth()`                  `ss.max_depth()`
`ss.hypernym_paths()`             `[list(reversed([ss] + p)) for p in ss.hypernym_paths()]`
`ss.common_hypernyms(ss)`         `ss.common_hypernyms(ss)`
`ss.lowest_common_hypernyms(ss)`  `ss.lowest_common_hypernyms(ss)`
`ss.shortest_path_distance(ss)`   `len(ss.shortest_path(ss))`
================================  =========================================================

.. reset default role
.. default-role::

(these tables are incomplete)
