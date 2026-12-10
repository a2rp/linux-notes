# Chapter 060: Capstone — Automate Backups and Health Checks

## Capstone brief

Create a small, safe backup and health-check plan for a disposable Linux VM. The backup should archive practice files, report basic system health, and produce useful logs. Test restore into a separate directory.

Do not schedule this on production until it has been reviewed, tested, and adapted to policy.

## 1. Requirements

- Back up only a known practice directory.
- Write archives to a designated backup directory.
- Use timestamped filenames.
- Check command failures and disk space.
- Record a checksum.
- Keep a retention policy rather than deleting files arbitrarily.
- Restore to a separate test directory.
- Never put secrets in logs or archive output.

## 2. Prepare a lab

Choose a disposable VM and a small data directory with non-sensitive files. Decide where the backup directory lives. For a meaningful backup test, keep it on storage separate from the source when possible.

Record the expected archive size, retention count, owner, and recovery steps. Confirm enough disk capacity before testing.

## 3. Example backup script

This example is intentionally limited to a practice directory. Review and change paths only after testing. It does not automatically delete old backups.

~~~bash
#!/usr/bin/env bash
set -u

source_dir="$HOME/linux-file-practice"
backup_dir="$HOME/linux-backups"

if [ ! -d "$source_dir" ]; then
    printf 'Missing source directory: %s\n' "$source_dir" >&2
    exit 1
fi

mkdir -p "$backup_dir" || {
    printf 'Could not create backup directory\n' >&2
    exit 1
}

stamp=$(date +%Y%m%d-%H%M%S)
archive="$backup_dir/linux-practice-$stamp.tar.gz"

if tar -czf "$archive" -C "$HOME" linux-file-practice; then
    sha256sum "$archive" > "$archive.sha256"
    printf 'Created backup: %s\n' "$archive"
else
    printf 'Backup command failed\n' >&2
    exit 1
fi
~~~

The script assumes GNU-style tools and a trusted local directory. A production backup needs stronger error handling, monitoring, permissions, encryption where appropriate, off-host storage, and reliable retention. Avoid putting credentials in the script.

## 4. Health checks

Useful read-only checks include:

~~~bash
date
uptime
df -h
df -i
free -h
systemctl --failed
~~~

systemctl applies only where systemd is active. A health check should report meaningful conditions, not merely collect output. Define thresholds and alert owners based on workload.

## 5. Restore test

List archive contents before extracting:

~~~bash
tar -tzf "$archive"
~~~

Restore into a fresh directory and compare files. Do not extract over the original. Record whether permissions, timestamps, ownership, and application consistency meet your needs.

## 6. Scheduling and retention

Only schedule after the script works manually and has been reviewed. Choose cron or a systemd timer based on the environment. Use a dedicated low-privilege account and capture failures.

Retention cleanup is destructive. Define the policy, test selection logic on printed filenames, and maintain an independent copy before deleting old backups. Never add a broad rm command to this sample without review.

## 7. Exercises

1. Why should the backup target be separate from the source?
2. Why use timestamped archive names?
3. What does the checksum help verify?
4. Does a successful tar exit prove that restore works?
5. Why does this example omit automatic retention deletion?
6. What should a health check do with a failed condition?
7. Why should the scheduled job use a low-privilege account?

### Answers

1. A source-disk failure should not destroy both original and backup.
2. It avoids overwriting previous runs and helps identify when a backup was created.
3. It helps detect changes to archive bytes when compared with a trusted checksum.
4. No. Restore must be tested; data can still be incomplete or unusable for an application.
5. Retention deletion is destructive and requires an explicit, verified policy.
6. Report it clearly and alert the responsible owner through a monitored channel.
7. To limit damage if the script or account is compromised or misconfigured.

## 8. Hands-on challenge

Run the sample script against the practice directory, verify the checksum, list the archive, restore to a separate path, compare one file, and document a retention policy. Do not delete backups as part of the exercise.

### Example verification

~~~bash
sha256sum -c "$archive.sha256"
tar -tzf "$archive"
mkdir restore-check
tar -xzf "$archive" -C restore-check
~~~

The exact archive variable may not persist outside the script. Locate the newly created archive by listing the backup directory, then assign its exact path after checking it.

## Key takeaways

- Backups need a clear scope, target, retention policy, and restore test.
- The sample script is for disposable data, not production use without review.
- Checksums detect byte changes but do not guarantee application consistency.
- Health checks need thresholds, owners, and alert handling.
- Retention deletion is destructive and must be tested separately.

## Further reading

- [GNU tar manual](https://www.gnu.org/software/tar/manual/)
- [GNU Coreutils: sha256sum](https://www.gnu.org/software/coreutils/manual/html_node/sha2-utilities.html)
- [systemd timer documentation](https://www.freedesktop.org/software/systemd/man/latest/systemd.timer.html)
- [NIST contingency planning guidance](https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final)
