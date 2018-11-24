# Code Review
This is a review of [ÕIS 2 Chatbot](https://github.com/Terminaator/chatbot).
## Bugs
* ``questions.Courses.CourseQuestions.__init__()``:
  * [typo in ``possibleTopics``](https://github.com/Terminaator/chatbot/blob/master/langprocessing/questions/Courses.py#L9): "eelduaineid" (should it be "eeldusaineid"?)

## Duplicates
* [``Courses.synthezieWord()``](https://github.com/Terminaator/chatbot/blob/master/langprocessing/questions/Courses.py#L274) is a duplicate with [``StructureUnits.synthezieWord()``](https://github.com/Terminaator/chatbot/blob/master/langprocessing/questions/StructureUnits.py#L114)

## Anti-Patterns
* Across the project (Not as important considering their project doesn't require following PEP 8):
  * [Using anything other than lowercase with underscores in function names](
https://docs.quantifiedcode.com/python-anti-patterns/readability/using_camelcase_in_function_names.html)

## Inconsistencies
* Inconsistent usage of 'EAP'. Used are ['eap'](https://github.com/Terminaator/chatbot/blob/master/langprocessing/questions/Courses.py#L9) and ['EAP'](https://github.com/Terminaator/chatbot/blob/master/langprocessing/questions/answers/whatAnswers.py#L10).
* Inconsistent usage of 'EAP-de'. Used are ['eap'de'](https://github.com/Terminaator/chatbot/blob/master/langprocessing/questions/HelpCommand.py#L15) and ['eapde'](https://github.com/Terminaator/chatbot/blob/master/langprocessing/questions/Courses.py#L9).
* ``questions.HelpCommand.HelpCommand.answer()``:
  * Inconsistent language of strings. Variable [``result``](https://github.com/Terminaator/chatbot/blob/master/langprocessing/questions/HelpCommand.py#L20) uses both English and Estonian.
* Inconsistencies in how the bot refers to itself in [``questions.WhoAreYou``](https://github.com/Terminaator/chatbot/blob/master/langprocessing/questions/WhoAreYou.py#L12) and [``questions.HelpCommand``](https://github.com/Terminaator/chatbot/blob/master/langprocessing/questions/HelpCommand.py#L20).
* Inconsistent ``.py`` file naming: [``langprocessing.questions``](https://github.com/Terminaator/chatbot/tree/master/langprocessing/questions) uses CamelCase, while the rest of the project uses mixedCase.
* Inconsistent class naming: class [``chatbot()``](https://github.com/Terminaator/chatbot/blob/master/langprocessing/chatbot.py#L6) uses lowercase and has redundant parentheses unlike the rest of the of the project, which uses CamelCase and have no parentheses.


## Other notes
* ``langprocessing.questions.Courses.CourseQuestions.__init__()``:
  * [TODO statements](https://github.com/Terminaator/chatbot/blob/master/langprocessing/questions/Courses.py#L8) without corresponding issues in the Issue Tracker.

# Installation Test

# Acceptance Test

## Questions regarding courses

### Credits

| Input | Output | Comments |
| ------------- | ------------- | ------------- |
| Mitu EAPd on MTAT.03.262? | Mulle tundub, et sa tahtsid küsida infot struktuuriüksuse kohta. Struktuuriüksuse kohta saad küsida kodulehte, telefoninumbrit, asukohta ja emaili. Palun täpsusta! | It would be more convenient if you could ask about courses by their code. Currently, codes can only be used to ask about structural units. |
| Mitu EAPd on aine Mobiilirakenduste loomine?  | Selle nimega on 2 erinevat kursust. MTAT.03.262 mille maht on 3 eap ja SVNC.00.057 mille maht on 4 eap. | Correct |
| Mitu EAPd Eestikeelne kommunikatsioon arvutiteaduses?  | Kursuse Eestikeelne kommunikatsioon arvutiteaduses maht on 3 eap | Correct |
| Mitu EAPd asdasdasd?  | Kahjuks ma ei saanud teist aru | Correct |