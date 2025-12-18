## Manage tool consumers

See [@Rating-PHP/wiki](https://github.com/celtic-project/Rating-PHP/wiki/Usage#manage-tool-consumers)

## Tool manual

The tool generates random parameters for the task, and requires the solution to be given in the input fields.

The POST processing part compares the sent POST parameters to the correct answers (calculated from the generated parameters previously).
Each correct answer is worth 50 points. The wrong answer is worth 10 points. No point is given for unfilled input field.

Possible outputs as grade:

    0  - empty input fields
    10 - only one of the fields was filled but the answer is wrong
    20 - both answer is wrong
    50 - one of the fields was filled with the correct answer, the other was left empty
    60 - one correct and one wrong answer
    100 - two correct answers

The grade is send to the LTI platform (e.g. Moodle).

### Files

* `MyTool.php` - contains the `MyTool` class of methods for processing launch requests from an LTI platform
* `libMyTool.php` - contains the `MyPars` class of specific methods for the application such as
  * parameter generation
  * POST processing
  * grading
  * recording answers to database
  * sending grades to LTI platform
* `index.php` - displays a simple task in Statics and the form of the fields to be submitted