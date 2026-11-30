Testing


Testing Approach

The program was tested manually by running it with different team names and checking whether it returned the expected results.

Manual testing was chosen because the program uses an external football API. The results depend on the availability of the API, the supported competitions, and the data returned by the service.

The following aspects were tested:

- Searching for a valid football team

- Searching for a team that does not exist

- Handling multiple teams with similar names

- Retrieving and displaying completed matches

- Checking that match dates, team names, and scores are displayed correctly

- Handling API errors or unavailable data


Sample Input and Output
Test 1: Valid team name

Input: FC Bayern Munchen

Expected output:

Team found: FC Bayern Munchen

Recent matches:
Date        Home Team          Score   Away Team
2026-...    FC Bayern Munchen    2-1     Example FC

The program should find the team and display its available recent match results.


Test 2: Invalid team name

Input:  InvalidTeam123

Expected output:

No team found.

The program should inform the user that the team could not be found instead of crashing.


Test 3: Team name with multiple matches

Input: bayer

Expected output:

Multiple teams found:
1. Team A
2. Team B

Please select a team.

The program should allow the user to select the correct team when multiple results are found.


Testing Conclusion

The tests helped verify that the program can search for teams, retrieve match information, and handle common user input errors. The program depends on an external API, so its functionality also depends on the API being available.