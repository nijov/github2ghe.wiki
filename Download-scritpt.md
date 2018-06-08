#!/bin/sh

# Be careful with this set to true
LOCKREPOS=false
ARCHIVE=githubdotcom-ingest-archive.tar.gz

failquit() {
        echo "FATAL: $*"
        exit 1
}

usagequit() {
        echo 'Usage:'
        echo 'GITHUB_ACCESS_TOKEN=token'
        echo 'ORGNAME=yourorg'
        echo 'GITHUB_USERNAME=your github.com username'
        echo "$0: <repository name>"
        exit 1
}

[ -z "$@" ] && usagequit

[ -z "$GITHUB_ACCESS_TOKEN" ] && failquit "GITHUB_ACCESS_TOKEN must be set."
[ -z "$ORGNAME" ] && failquit "ORGNAME must be set."
[ -z "$GITHUB_USERNAME" ] && failquit "GITHUB_USERNAME must be set."

# Only support one repo for now. Multiple should be simple.
REPO=$1
REPOS=\"$ORGNAME/$REPO\"

[ -z "$(which curl 2> /dev/null)" ] && failquit 'You need to install curl.'

migrationurl=$( \
        curl -s -H "Authorization: token $GITHUB_ACCESS_TOKEN" -X POST \
                -H "Accept: application/vnd.github.wyandotte-preview+json" \
                -d'{"lock_repositories":'"$LOCKREPOS"',"repositories":['"$REPOS"']}' \
                "https://api.github.com/orgs/$ORGNAME/migrations" | \
                grep '"url"' | grep migrations | cut -d \" -f 4
        )


while sleep 10; do
        state=$(
                curl -s -H "Authorization: token $GITHUB_ACCESS_TOKEN" \
                        -H "Accept: application/vnd.github.wyandotte-preview+json" \
                        "$migrationurl" | grep '"state"'
                )
        echo "$migrationurl: $state"
        echo $state | grep -q exported && break
        echo "Polling again in ten seconds."
done

curl -u $GITHUB_USERNAME:$GITHUB_ACCESS_TOKEN \
        -H "Accept: application/vnd.github.wyandotte-preview+json" \
        -L -o $ARCHIVE \
        "$migrationurl/archive"

ls -l $ARCHIVE
