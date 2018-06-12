```
export REPONAME=ingest
export REPOARCH=${REPONAME}/archive.tar.gz

mkdir -p ./${REPONAME}

ghe-migrator prepare $REPOARCH > ./${REPONAME}/prepare.log
export MGUID=` grep "Migration GUID:" ./${REPONAME}/prepare.log | awk -F': ' '/Migration GUID: /{print $2}'`

echo ${REPONAME} : Migration id is : ${MGUID}

ghe-migrator conflicts -g ${MGUID} >  ./${REPONAME}/conflicts.csv
  - First time it is empty. I think it create everything fresh

ghe-migrator map -i ./${REPONAME}/conflicts.csv -g ${MGUID}
 - Map LDAP with github ids
ghe-migrator map -i mapped-map.csv -g ${MGUID}
 - Map error id names with a fix id names - special chars in LDAP is not allowed
ghe-migrator map -i mapfix.csv  -g ${MGUID}

Delete the conflict file and recheck the remaining conflicts
rm ./${REPONAME}/conflicts.csv 
ghe-migrator conflicts -g ${MGUID} >  ./${REPONAME}/conflicts.csv

verify the conflicts file and correct the mapping
vi ./${REPONAME}/conflicts.csv

- map the remaining ids to default github ids - these ids dont have a corresponding ldap id
ghe-migrator map -i ./${REPONAME}/conflicts.csv -g ${MGUID}


-final conflict checks
rm ./${REPONAME}/conflicts.csv 
ghe-migrator conflicts -g ${MGUID} >  ./${REPONAME}/conflicts.csv

verify the conflicts file and correct the mapping
vi ./${REPONAME}/conflicts.csv


ghe-migrator import ${REPOARCH} -g ${MGUID}
ghe-migrator audit  -g ${MGUID}
ghe-migrator unlock -g  ${MGUID}

ghe-migrator audit -m user -g ${MGUID} > users.csv

sync user with LDAP
-------------------------------
curl -k -u ghe-XXXX:CCCCC7c520c13a06153497463afe0 -X POST https://gheldap.us01.ooa.sttgts.com/api/v3/admin/ldap/users/agkannachankudy/sync

curl -k -u ghe-XXXX:CCCCC79e5eb000f7c520c13a06153497463afe0 -X POST https://gheldap.us01.ooa.sttgts.com/api/v3/admin/ldap/users/dralhan/sync


```
