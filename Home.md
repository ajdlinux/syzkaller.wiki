PPC64LE issues to look into

- kernel instruction fetch regex

@ajd any idea why reports like https://syzkaller-ppc64.appspot.com/text?tag=CrashLog&x=1724f8fb000000 and https://syzkaller-ppc64.appspot.com/text?tag=CrashLog&x=1191dfbf000000 are getting filed as corrupted reports? they seem like you're just missing a regex or something?

(https://syzkaller-ppc64.appspot.com/bug?id=264c94b38a36d7d0275cea08d2a16504465d9083) (edited) 

- Enabling ppc64le in travis.yml