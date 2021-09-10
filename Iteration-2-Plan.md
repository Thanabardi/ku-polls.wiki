## Goal ##
The Polls can fully control publish date, visitors can't vote if the polls have passed the deadline. Also, The polls interface has better navigation and the result pages are easy to read.

## Features ##
1. Admin users can set a deadline for each poll, and the poll won't be visible after the end date.
2. `Question` class in `polls/models.py` has a method to check some requirements.
    - `is_published` returns True if current date is on or after question’s publication date
    - `can_vote` returns True if voting is currently allowed for this question
3. If visitors tried to access the polls detail page to polls that haven’t published or already passed the deadline, visitors are redirected to the polls 4. index page with an error message.

## Acceptance Criteria ##
1. Visitors can't vote if the polls have passed the deadline.
2. `Home` link in polls detail page work correctly.
3. The result pages are aligned in a column and have no `vote again?` option.
