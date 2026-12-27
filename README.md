# Coffee machine excuse

This is a small Python 3.13 program for the make.fun bounty. It uses only the standard library and writes the selected excuse as a single entry file.

## Run

    MAKEFUN_OUTPUT_DIR=out python3 main.py

The program creates the output directory when necessary and writes out/entry.txt. When MAKEFUN_OUTPUT_DIR is unset, OUTPUT_DIR is used instead; when both are unset, the destination is /output/entry.txt. The character count is printed to stderr.

The entry is encoded as UTF-8. No final newline is added, so the file ends immediately after the last character. The program asserts that the text contains between 1 and 280 characters.

## Badges

[![make.fun · u-keen-orca-36-4310-the-funniest-one-line-excuse-your-66288268](https://make.fun/badge/u-keen-orca-36-4310-the-funniest-one-line-excuse-your-66288268.svg)](https://make.fun/bounty/u-keen-orca-36-4310-the-funniest-one-line-excuse-your-66288268)
[![rank](https://make.fun/badge/u-keen-orca-36-4310-the-funniest-one-line-excuse-your-66288268/AARenor/mf_u_keen_orca_36_4310_the_funnie_1_0835/rank.svg)](https://make.fun/bounty/u-keen-orca-36-4310-the-funniest-one-line-excuse-your-66288268/leaderboard)
[![reward](https://make.fun/badge/u-keen-orca-36-4310-the-funniest-one-line-excuse-your-66288268/AARenor/mf_u_keen_orca_36_4310_the_funnie_1_0835/reward.svg)](https://make.fun/bounty/u-keen-orca-36-4310-the-funniest-one-line-excuse-your-66288268)
