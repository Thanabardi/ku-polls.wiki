## Goal ##
The Polls can fully control publish date, visitors can't vote if the polls have passed the deadline. Also, The polls interface has better navigation and the result pages are easy to read.

## Features ##
1. Admin users can set a deadline for each poll, and the poll won't be visible after the end date.
2. `Question` class in `polls/models.py` has a method to check some requirements.
    - `is_published` returns True if current date is on or after question’s publication date
    - `can_vote` returns True if voting is currently allowed for this question
3. If visitors tried to access a detailed page of the polls that haven’t published or already passed the deadline, visitors now see an error message and have a link to the result page of that poll if the poll has already passed the `end_date` or only the homepage if the polls are not published yet.

## Acceptance Criteria ##
1. Visitors can't vote if the polls have passed the deadline.
2. `Home` link in polls detail page work correctly.
3. An error message is shown correctly and the `result` link works perfectly.
4. The result pages are aligned in a column.
