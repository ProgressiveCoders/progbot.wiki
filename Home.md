ProgBot is a slash command handler for Progressive Coders' Slack channels.
It implements (so far) three commands:
* /[searchuser](SearchUser) <comma separated list of skills> - searches the opted-in users for the specified skills. There is an implied 'OR' for each skill.
* /searchproject <comma separated list of skills> - searches for projects requesting any of the specified skills.
* /searchprojectusers <project name> - searches for users possessing any of the skills specified by the named project
* _/listskills - list all skills currently offered by users or requested by projects_
* _/listprojects - list all open projects_
