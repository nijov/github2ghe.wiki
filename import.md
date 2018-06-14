```
export REPONAME=stt-openstack-storage
export REPOARCH=${REPONAME}/archive.tar.gz

mkdir -p ./${REPONAME}

ghe-migrator prepare $REPOARCH > ./${REPONAME}/prepare.log
export MGUID=` grep "Migration GUID:" ./${REPONAME}/prepare.log | awk -F': ' '/Migration GUID: /{print $2}'`

echo ${REPONAME} : Migration id is : ${MGUID}

ghe-migrator conflicts -g ${MGUID} >  ./${REPONAME}/conflicts.csv
  - First time it is empty. I think it create everything fresh
  - ghe-migrator audit  -g ${MGUID}  => this should give everything as import, means create new
  - We want LDAP users not to be created, rather mapped to LDAP.
row 72: couldn't map "user,https://github.com/pwmorreale,https://gheldap.us01.ooa.sttgts.com/pmorreale,map": Cannot map https://github.com/pwmorreale to https://gheldap.us01.ooa.sttgts.com/pmorreale because target could not be found
row 73: couldn't map "user,https://github.com/pwyoung,https://gheldap.us01.ooa.sttgts.com/pyoung,map": Cannot map https://github.com/pwyoung to https://gheldap.us01.ooa.sttgts.com/pyoung because target could not be found
  - So user to be renamed. 

#Dont do the conflict file as is - unless verified and checked
#ghe-migrator map -i ./${REPONAME}/conflicts.csv -g ${MGUID}
 - Map LDAP with github ids
ghe-migrator map -i mapped-rename.csv -g ${MGUID}
 
 - Second time onwards
ghe-migrator map -i unmapped-map.csv -g ${MGUID}
ghe-migrator map -i mapped-map.csv -g ${MGUID}
ghe-migrator map -i mapped-teamproject.csv -g ${MGUID}

ghe-migrator audit  -g ${MGUID}
ghe-migrator audit -m user -g ${MGUID} > users.csv

Delete the conflict file and recheck the remaining conflicts
rm ./${REPONAME}/conflicts.csv 
ghe-migrator conflicts -g ${MGUID} >  ./${REPONAME}/conflicts.csv

verify the conflicts file and correct the mapping
vi ./${REPONAME}/conflicts.csv

- map the remaining ids to default github ids - these ids dont have a corresponding ldap id
ghe-migrator map -i ./${REPONAME}/conflicts.csv -g ${MGUID}


-final conflict checks
rm ./${REPONAME}/conflicts.csv 
ghe-migrator conflicts -g ${MGUID} >  ./${REPONAME}/conflicts2.csv

verify the conflicts file and correct the mapping
vi ./${REPONAME}/conflicts.csv

ghe-migrator import ${REPOARCH} -g ${MGUID}
ghe-migrator audit -s failed_import,failed_map,failed_rename,failed_merge -g ${MGUID}

ghe-migrator audit  -g ${MGUID}
ghe-migrator unlock -g  ${MGUID}

ghe-migrator audit -m user -g ${MGUID} > users.csv

sync user with LDAP
-------------------------------
curl -k -u ghe-XXXX:CCCCC7c520c13a06153497463afe0 -X POST https://gheldap.us01.ooa.sttgts.com/api/v3/admin/ldap/users/agkannachankudy/sync

curl -k -u ghe-XXXX:CCCCC79e5eb000f7c520c13a06153497463afe0 -X POST https://gheldap.us01.ooa.sttgts.com/api/v3/admin/ldap/users/dralhan/sync

projects
curl -k -u ghe-XXXX:de91dd988f5866ece87f3ff9c40997fe8e4e091f  -H "Accept:   application/vnd.github.inertia-preview+json"  -X GET  https://${GHE_HOST}/api/v3/orgs/STTOOA/projects


```
