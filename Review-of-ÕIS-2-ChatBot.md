# Code Review
## Bugs
* ``langprocessing.questions.Courses.CourseQuestions.__init__()``:
  * [typo in ``possibleTopics``](https://github.com/Terminaator/chatbot/blob/master/langprocessing/questions/Courses.py#L9): "eelduaineid" (should it be "eeldusaineid"?)

## Duplicates
* ``langprocessing.questions.Courses.synthezieWord()`` is a duplicate with ``langprocessing.questions.StructureUnits.synthezieWord()``

## Anti-Patterns
* ``langprocessing.chatbot.chatbot()``:
  * ``.updateFrameLayer()`` and ``.fillFrameLayer()``:
    * [Not using ``items()`` when iterating over dictionaries.](https://docs.quantifiedcode.com/python-anti-patterns/readability/not_using_items_to_iterate_over_a_dictionary.html)
* Across the project (Not as important considering their project doesn't require following PEP 8):
  * [Using anything other than lowercase with underscores in function names](
https://docs.quantifiedcode.com/python-anti-patterns/readability/using_camelcase_in_function_names.html)

## Inconsistencies
* Inconsistent usage of 'EAP'. Use are 'eap' and 'EAP'.
* Inconsistent usage of 'EAPde'. Used are 'eap'de' and 'eapde', correct would be 'EAP-de'
* ``langprocessing.questions.HelpCommand.HelpCommand.answer()``:
  * Inconsistent language of strings. Variable ``result`` uses both English and Estonian.
* Inconsistencies in how the bot refers to itself in ``questions.WhoAreYou`` and ``questions.HelpCommand``.
* Inconsistent ``.py`` file naming: ``langprocessing.questions`` uses CamelCase, while the rest of the project uses mixedCase.
* Inconsistent class naming: class ``chatbot()`` uses lowercase and has redundant parentheses unlike the rest of the of the project, which uses CamelCase and have no parentheses.


## Other notes
* ``langprocessing.questions.Courses.CourseQuestions.__init__()``:
  * TODO statements without corresponding issues in the Issue Tracker.

# Installation Test

# Acceptance Test