
export REPONAME=ingest
export REPOARCH=${REPONAME}/archive.tar.gz

mkdir -p ./${REPONAME}

ghe-migrator prepare $REPOARCH > ./${REPONAME}/prepare.log
export MGUID=` grep "Migration GUID:" ./${REPONAME}/prepare.log | awk -F': ' '/Migration GUID: /{print $2}'`

echo ${REPONAME} : Migration id is : ${MGUID}

ghe-migrator conflicts -g ${MGUID} >  ./${REPONAME}/conflicts.csv
  - First time it is empty. I think it create everything fresh

ghe-migrator map -i ./${REPONAME}/conflicts.csv -g ${MGUID}

ghe-migrator import ${REPOARCH} -g ${MGUID}
ghe-migrator audit  -g ${MGUID}
ghe-migrator unlock -g  ${MGUID}


ghe-migrator audit -m user -g ${MGUID} > users.csv