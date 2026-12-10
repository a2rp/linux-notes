# Chapter 039: Backup Strategies, Archives, and Restore Practice

## Goals

Learn the 3-2-1 backup idea, choose backup scope and retention, create a small archive of practice files, and verify restoration without overwriting the original.

## 1. Backups protect against different failures

A backup is a recoverable copy of data. It can help with accidental deletion, hardware failure, ransomware, corruption, or operator mistakes. One copy on the same disk is not a reliable backup against disk failure.

A common guideline is 3-2-1:

- Keep at least three copies of important data.
- Use at least two kinds of storage.
- Keep at least one copy off-site or otherwise isolated.

This is a planning guideline, not a guarantee. Choose protections based on data value, threat model, and recovery requirements.

## 2. Decide what to back up

Identify:

- Critical data and configuration.
- Data that can be recreated.
- How frequently it changes.
- Required retention period.
- Recovery time and recovery point objectives.
- Encryption and access requirements.
- Who can restore and who can delete backups.

Application-consistent backups may require database-aware procedures. Copying a live database file can produce an unusable backup.

## 3. Create a practice archive

From the directory above linux-file-practice:

~~~bash
tar -czf practice-backup.tar.gz linux-file-practice
tar -tzf practice-backup.tar.gz
~~~

The first command creates a gzip-compressed tar archive; the second lists its contents. Only use it on a disposable practice directory.

## 4. Restore to a separate location

Create an empty restore directory and extract there:

~~~bash
mkdir restore-test
tar -xzf practice-backup.tar.gz -C restore-test
~~~

Inspect the restored files and compare a known practice file:

~~~bash
cmp linux-file-practice/sample.txt restore-test/linux-file-practice/sample.txt
~~~

Never restore over the only copy during practice. List an unfamiliar archive before extraction and inspect its paths.

## 5. Integrity and encryption

Checksums help detect changes:

~~~bash
sha256sum practice-backup.tar.gz
~~~

Store checksum information separately from the archive when using it for integrity checks. A checksum by itself does not authenticate who made the archive.

Backups containing personal or confidential information should be protected with appropriate encryption and access controls. Store encryption keys separately and test that authorized recovery is possible.

## 6. Retention and verification

A backup that has never been restored is unproven. Schedule restore tests, record results, and update procedures after system changes. Ensure backup jobs report failures and monitor destination capacity.

Retention should balance recovery needs, legal and organizational rules, and storage limits. Do not delete older backups without confirming the policy and recovery coverage.

## 7. Exercises

1. What does the 3-2-1 guideline suggest?
2. Why might a file copy on the same disk not be enough?
3. Why restore into a separate directory during practice?
4. Does a checksum prove who created a backup?
5. Why should backup encryption keys be stored separately?
6. Why test restores?
7. Is copying a live database file always a valid backup?

### Answers

1. Three copies, two kinds of storage, and one off-site or isolated copy.
2. A disk failure, compromise, or destructive event could affect both the original and the copy.
3. It avoids overwriting the source and allows comparison.
4. No; it helps detect byte changes but does not establish publisher identity.
5. If the archive and key are stolen together, encryption may not protect the data.
6. To verify that the data and documented procedure actually recover what is needed.
7. No. The database may be changing; use application-consistent backup procedures.

## 8. Hands-on challenge

Archive the practice directory, list the archive contents, extract into a new directory, and compare a sample file. Do not include secrets or personal data.

### Example solution

~~~bash
tar -czf practice-backup.tar.gz linux-file-practice
tar -tzf practice-backup.tar.gz
mkdir restore-test
tar -xzf practice-backup.tar.gz -C restore-test
cmp linux-file-practice/sample.txt restore-test/linux-file-practice/sample.txt
~~~

Review the paths before extraction and keep the original intact.

## Key takeaways

- Backups reduce recovery risk when they are separate, protected, and tested.
- The 3-2-1 guideline is a useful starting point.
- Use application-consistent procedures for live services.
- Inspect archives and restore to a separate location.
- Verify recovery and protect encryption keys.

## Further reading

- [GNU tar manual](https://www.gnu.org/software/tar/manual/)
- [NIST contingency planning guidance](https://csrc.nist.gov/publications/detail/sp/800-34/rev-1/final)
- [CISA ransomware guide](https://www.cisa.gov/stopransomware/ransomware-guide)
