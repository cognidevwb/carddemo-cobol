# CardDemo — COBOL test project

Source-only copy of AWS CardDemo (github.com/aws-samples/aws-mainframe-modernization-carddemo,
Apache-2.0 — see LICENSE + NOTICE), used as the reference corpus for
`tools/understand-cobol` and the COBOL playbooks.

44 COBOL programs · 62 copybooks · 55 JCL jobs · CICS + DB2 + IMS + MQ + VSAM.
Stripped for the repo: EBCDIC/ASCII data files, diagrams, runtime sample zips.

Open this folder in the workbench to exercise the full COBOL Understand cycle:
CSD transactions → http, BMS maps → screens, EXEC SQL / EXEC CICS → db,
DDL → schema, JCL → batch orchestration.
