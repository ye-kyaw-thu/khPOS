# khPOS (draft released 1.0)
khPOS (Khmer Part-of-Speech) Corpus for Khmer NLP Research and Developments

## License
Creative Commons Attribution-NonCommercial-Share Alike 4.0 International (CC BY-NC-SA 4.0) License  
[Details Info of License](https://creativecommons.org/licenses/by-nc-sa/4.0/)

## Introduction
The khPOS Corpus (Khmer POS Corpus) is a 12,000-sentence (25,626-word) corpus, manually word-segmented and POS-tagged for NLP research and development for the Khmer language. We collected Khmer sentences from websites covering various areas, such as economics, news, and politics. The corpus also contains student and voter lists from the National Election Committee of Cambodia. The average number of words per sentence is 10.75. Symbols such as "។" (Khmer sign Khan), "៖" (Khmer sign Camnuc pii kuuh), "-", "?", "\[", and "\]" are also counted as words. The shortest sentence contains only one word and the longest contains 169, as follows (line number: Khmer sentence):

1814 : " ម៉ែ ឥត មាន ស្អប់_ខ្ពើម ឪពុក កូន ឯង ទេ ម៉ែ តែង នឹក មក កូន នឹង ឪពុក ឯង ពុំ មាន ភ្លេច ព្រម_ទាំង អ្នក\~ភូមិ ផង របង ជាមួយ ឯង ទៀត ដែល ម្ដាយ ធ្លាប់ នៅ ជាមួយ គេ ប៉ុន្តែ ម៉ែ ជាតិ ជា ទេព_ធីតា ពុំ អាច នៅ ជាមួយ មនុស្ស_លោក បាន យូរ ទេ រាល់ ថ្ងៃ ម៉ែ តែង ទៅ បំពេញ កិច្ច នៅ ចំពោះ មុខ ព្រះ\~ភក្ត្រ ព្រះ\~ឥន្ទ្រាធិរាជ គឺ សុំ អង្វរ ឲ្យ ព្រះ\~អង្គ ប្រទាន ពរ ដល់ កូន ឯង និង ឪពុក កូន ឯង កុំ បី ខាន មិន តែ ប៉ុណ្ណោះ ម្ដាយ បាន ទាំង ទូល សុំ ព្រះ\~ឥន្ទ្រ ឲ្យ ព្រះ\~អង្គ មេត្តា ផ្សាយ នូវ សុភ_មង្គល ដល់ មនុស្ស នៅ ឋាន នេះ ទូទៅ ផង កូន_ប្រុស ពន្លក ម្ដាយ ! ម្ដាយ ពុំ អាច នៅ ជាមួយ_នឹង កូន បាន ទៀត តែ ម្ដាយ យក កូន ឯង ទៅ លេង ប្រាសាទ ម្ដាយ ឯ ឋាន លើ មួយ ដង ម្ដាយ នឹង នាំ កូន ឯង ទៅ មុជ_ទឹក ក្នុង អាង ក្រអូប នៅ_ក្នុង សួន ព្រះ\~ឥន្ទ្រ ហើយ ទឹក នោះ នឹង ជម្រះ កាយ កូន ឯង ឲ្យ បាត់ ធំ ក្លិន មនុស្ស_លោក បន្ទាប់_ពី នោះ មក ម្ដាយ នឹង នាំ កូន ឯង ចូល ទៅ_ក្នុង ប្រាសាទ រួច នាំ កូន ឯង ទៅ ថ្វាយ_បង្រះ\~ឥន្ទ្រ " ។

## Word Segmentation
In Khmer texts, words composed of single or multiple syllables are usually not separated by whitespace. Spaces are used for easier reading and are generally placed between phrases, but there are no clear rules for their use in the Khmer language. Therefore, word segmentation is a necessary prerequisite for POS tagging. Four classes of segment (word) types were observed during the manual segmentation of the Khmer text corpus, each representing a different type of word. These were:

  - Word Type 1: Single Words
  - Word Type 2: Compound Words
  - Word Type 3: Compound Words with Prefixes
  - Word Type 4: Compound Words with Suffixes

For detailed information on the word segmentation rules and how we built the Khmer word segmentation model, please refer to our published paper (see Publication Section).

## POS Tags
A part of speech is a category to which a word is assigned in accordance with its syntactic functions. In the Khmer grammatical system, many linguists have defined their own POS according to their research trend. Although many books have been published, there is no standard agreement, especially on the number and names of POS tags. Compared to the English language, some English POS are not used in Khmer, such as gerunds, comparative and superlative adjectives, particles, etc. Based on the CHOUN NATH dictionary, the Khmer POS Tag set is defined. Some new POS tags not defined in the dictionary have been added to consider the word disambiguation task. Unlike English grammar, some Khmer sentences consist of more than one verb.

The definitions and descriptions of POS tags are presented in detail as follows:
1. Abbreviation (AB): For example, គម or គ.ម for kilometer (km), អសប for United Nations (UN), ពស or ព.ស for ពុទ សក ជ (Buddhism era), នប or ន.ប for នគរ ល (police), អហ or អ.ហ for  វុធហត  (Military Police), etc.
2. Adjective (JJ): An adjective is a word used to modify or describe a noun. An adjective is usually at the right-hand side of a noun. Very few adjectives are positioned before a noun, e.g., ក្រហម (red), កន្លះ (half), ប្លែក (strange), តូច (small), ល្អ (good), ស្អាត (beautiful), etc.
3. Adverb (RB): An adverb is a word used to modify a verb, adjective, or another adverb, for example, ណាស់ (very), ពុំ (not), ទើប (just), ពេកក្រៃ (very), ហើយ (already), etc.
4. Auxiliary Verb (AUX): Only three groups of verbs are tagged as auxiliary verbs used to make tenses.
   - Past form: បាន or មាន + Verb
   - Progressive form: កំពុង + Verb
   - Future form: នឹង + Verb
5. Cardinal Number (CD): A cardinal number is a word or a number that denotes quantity, for example, បី (three), ១០០ (100), ចតុ (four), ពាន់ (thousand), លាន (million), etc.
6. Conjunction (CC): A conjunction is a word used to connect words, phrases, and sentences, e.g., ក៏ប៉ុន្តែ (but), ពីព្រោះ (because), ដ្បិត (for, since), ទម្រាំតែ (until), ពុំនោះសោត (otherwise), បើ (if), etc.
7. Currency (CUR): CUR for currency symbols such as ៛, \$, ₤, €, etc.
8. Determiner Pronoun (DT): In Khmer grammar, determiners are classified under pronouns, unlike in English. It is used to tell the location or/and uncertainty of a noun. They are equivalent to the English words: this, that, those, these, all, every, each, some, etc. For example, នេះ (this), នោះ (that), ទាំងនេះ (these), ទាំងអស់ (all), នានា (various), ខ្លះ (some), សព្វ (every), etc.
9. Double Sign (DBL): A double sign (ៗ) is used to remind the reader to read the previous word twice. For example, មនុស្ស/NN (people) គ្រប់/DT (every) ៗ/DBL គ្នា/PRO (person), "everybody" in English.
10. Et Cetera (ETC): ។ល។ is equal to et cetera (etc.) in English.
11. Full Stop (KAN): There are two full stops in the Khmer language: ។ for a sentence and ៕ for a paragraph.
12. Interjection (UH): A word representing the sound of an animal, a machine, or a surprised sound. Interjections are always at the beginning of a sentence and are mostly followed by an exclamation mark, e.g., អូ (Oh!), ម៉េវ (Meow), អ៊ុះ (uh), etc.
13. Measure Word (M): Measure Words are classified to describe a different quality corresponding to a class of noun. Some of these words cannot be found in English. For example: ព្រះសង្គ/NN (monk) ២/CD (2) អង្គ/M (person), សំលៀកបំពាក់/NN (cloth) ១/CD (1), សម្រាប់/M (set), ឆ្កែ/NN (dog) ១/CD (1) ក្បាល/M (head), etc.
14. Noun (NN): A noun is a word or compound word that identifies a person, an animal, an object, an idea, a thing, etc. For example: ឡាន (Car), ការអភិវឌ្ឍន៍ (Development), សកម្មភាព (Action), ខ្មៅដៃ (Pencil), ទឹកកក (Ice), etc.
15. Particle (PA): We consider three types of particles: hesitation, response, and final. For the two medial particle words, ក៏ ("so, then, but" in English) and នូវ ("of, with" in English) \[1\], we consider them RB and IN.
    - Hesitation Particle: ខ្ញុំ (I) គិត (think) …អ៊ើ/PA (Er. . .) មិន (not) ឃើញ (see), ("I er… don’t think so" in English)
    - Response Particle: អើ/PA (Hm, Ah) ខ្ញុំ (I) ដឹង (know) ហើយ (already), ("Hmm, I already know" in English)
    - Final Particle: There are some final particles, such as ណា៎, សិន and ចុះ. Example usage of ណា៎: កុំ/RB (don't) ភ្លេច/VB (forget) ណា៎/PA, ("Hmm don't forget!" in English), Example usage of សិន: ចាំ/VB (wait) បន្តិច/RB (a while) សិន/PA, Example usage of ចុះ: ទៅ/VB (go) ចុះ/PA
16. Preposition (IN): A preposition is a word or a compound word used to connect two different words or phrases. It indicates the place, time, possession, relation, etc. For example, ចំពោះ (to), ដល់ (to), ដើម្បី (in order to), ក្នុង (in), លើ (on), រវាង (between, around), etc.
17. Pronoun (PRO): A pronoun is a word that is a substitute for a noun or a noun phrase. Those words are equivalent to English words: I, he, she, it, we, they, them, him, her, etc. For example, ខ្ញុំ (I), គាត់ (he or she), យើង (we), ពួកយើង (our group or we), ខ្ញុំបាទ (polite form of I, me), ទូលបង្គំ (I, me for conversation with the royal family), etc.
18. Proper Noun (PN): A proper noun is a noun that represents a unique thing, for example, the name of a person, place, and date, etc. For example: សុខា (Sokha) ភ្នំពេញ (Phnom Penh), ថ្ងៃអង្គារ (Tuesday), កាល់តិច (Caltex), មេគង្គ (Mekong), etc.
19. Question Word (QT): In the Khmer language, តើ is mostly used at the beginning of an interrogative sentence. For example,
តើ/QT អ្នក/PRO (you) ឈ្មោះ/NN (name) អ្វី/PRO (what)?, "What is your name?" in English.
20. Relative Pronoun (RPN): In the Khmer language, there is only one relative pronoun. It is ដែល "that, which, where, who" in English.
21. Symbol (SYM): SYM for other signs or symbols, such as +, -, \*, \/, ៖, =, @, \#, \%, etc.
22. VB_JJ: VB_JJ is a tag for an adjective whose original form is a Verb. Currently, there is no proposed POS tag name for such Khmer words. Although we can use the JJ tag, we want to clarify by using the VB_JJ POS tag for its function and also for semantic purposes. For example:

    - The word សម្រាប់ (for) or ដើម្បី (to) is normally removed in both written and spoken Khmer. 
   កន្លែង/NN (place) សម្រាប់ (for) ធ្វើការ/VB\_JJ (working), office in English  
   ម៉ាស៊ីន/NN (Machine) សម្រាប់ (for) បោក/VB\_JJ (washing) ខោអាវ/NN (cloth), washing machine in English 
   ពួកគាត់/PRO (they) អាច/VB (can) មាន/VB (have) ការងារ/NN (work) ធ្វើ/VB\_JJ (to do)
    - When the Khmer Relative Pronoun is removed, the verb form remains the same as it was. It must be VB_JJ; it is no longer a verb in the subordinate clause.
    សិស្ស (student) ដែល (who) មាន/VB (has) ពិន្ទុ (mark) ខ្ពស់ (hight) នឹង (will) ទទួលបាន (get) អាហារូបករណ៍ (scholarship), student who has hight mark will get a scholarship in English but when ដែល who is removed, មាន/VB (has) should become មាន/VB\_JJ (having) 
23. Verb (VB): A verb is a word that shows the action, event, and condition. A verb is the middle part of a phrase. Normally, a verb always needs an object, and sometimes it also needs a complement. For example, ស្តាប់ (listen), មានប្រសាសន៍ (say), ស្រលាញ់ (love), ច្រៀង (sing), បើកបរ (drive), etc.
24. Verb Complement (VCOM): Its original form is a verb, but it will turn into VCOM when there are two verbs in a sentence to emphasize the first verb. Especially when a compound verb is split by the word មិន (no or not), the first part is a verb and the second part is VCOM. For example, លក់ (sell) ដាច់/VCOM (a lot), ប្រលង (exam) មិន (no) ជាប់/VCOM (pass), ដេក/VB (sleep), មិន/RB (not) លក់/VCOM (sleep well), etc.
 
## Files/Scripts  
Corpus-draft-ver-1.0/ (**_latest version_**)  

**Scripts:**  
mk-wordtag.pl: Perl script for printing word-only files, tag-only files, listing compound words, etc.
mk-pair.pl: Perl script for combining a word file and a tag file into word/tag format.

**Data:**  
data/: Data preparation folder for incremental POS-tagging models.

**Models:**  
Two-Hours/: Incremental training (2,000 to 12,000 sentences) of 2-hour annotation approach models with khPOS corpus.
Running logfile: [note.txt](https://github.com/ye-kyaw-thu/khPOS/blob/master/corpus-draft-ver-1.0/model/2hours/note.txt)  

3gHMM/: Incremental training (2,000 to 12,000 sentences) of 3-gram HMM (Hidden Markov Model) models with the khPOS corpus.
Running logfile: [note.txt](https://github.com/ye-kyaw-thu/khPOS/blob/master/corpus-draft-ver-1.0/model/3gHMM/note.txt)  

crf/: Incremental training (2,000 to 12,000 sentences) of CRF POS-tagging models with the khPOS corpus.
Running logfile: [note.txt](https://github.com/ye-kyaw-thu/khPOS/blob/master/corpus-draft-ver-1.0/model/crf/note.txt)  

kytea/: Incremental training (2,000 to 12,000 sentences) of L2 regularized SVM models with the khPOS corpus.
Running logfile: [note](https://github.com/ye-kyaw-thu/khPOS/blob/master/corpus-draft-ver-1.0/model/kytea/note.txt)  
 
maxent/: Incremental training (2,000 to 12,000 sentences) of Maximum Entropy models with the khPOS corpus.
Running logfile: [note.txt](https://github.com/ye-kyaw-thu/khPOS/blob/master/corpus-draft-ver-1.0/model/maxent/note.txt)  

rdr/: Incremental training (2,000 to 12,000 sentences) of RDR (Ripple Down Rule-based) models with the khPOS corpus.
Running logfile: [note.txt](https://github.com/ye-kyaw-thu/khPOS/blob/master/corpus-draft-ver-1.0/model/rdr/note.txt)  
  
## Development and Support  

**Contributors**

Vichet Chea  
[Ye Kyaw Thu](https://sites.google.com/site/yekyawthunlp/) 

## Acknowledgments
We would like to express our gratitude to Mr. Sorn Kea and Miss Leng Greyhuy for manually helping with POS tagging 12,100 sentences of the Khmer Corpus.

## Publication  
*Please cite the following paper:*
Ye Kyaw Thu, Vichet Chea, Yoshinori Sagisaka, "Comparison of Six POS Tagging Methods on 12K Sentences Khmer Language POS Tagged Corpus", In the first Regional Conference on Optical character recognition and Natural language processing technologies for ASEAN languages (ONA 2017), December 7-8, 2017, Phnom Penh, Cambodia. [paper](https://github.com/ye-kyaw-thu/khPOS/blob/master/khpos.pdf)

## References
Vichet Chea, Ye Kyaw Thu, Chenchen Ding, Masao Utiyama, Andrew Finch, and Eiichiro Sumita, "Khmer Word Segmentation Using Conditional Random Fields", In Khmer Natural Language Processing 2015 (KNLP2015), December 4, 2015, Phnom Penh, Cambodia.
[paper](http://khmernlp.org/2015/wp-content/uploads/2016/09/Paper-Khmer-Word-Segmentation-Using-.pdf)

Madeline Elizabeth. Ehrman, Kem Sos, Foreign Service Institute (U.S.), and Defense Language Institute (U.S.). Contemporary Cambodian: grammatical sketch, by Madeline E. Ehrman, with the assistance of Kem Sos. Foreign Service Institute, Dept. of State; \[for sale by the Supt. of Docs., U.S. Govt. Print. O.\] Washington, 1972.

