---
id: database-restore
title: The control plane's database - archive, restore, and handover at a release
applies_to:
  alerts: []
  jobs: []
  events: []
  dashboards: [spin-db-performance]
severity: info
owner: operator
last_reviewed: 2027-01-01
---

## Symptoms

Read this when a release replaces the control plane's machine, when a new control plane machine
waits a long time before it serves, when the database will not start, or when a bad write (a
lockout, a destructive change) has to be undone by restoring the database to before it.

How it works, so the logs make sense:

- The database is PostgreSQL on the control plane's machine (`spin-postgres.service`, which runs
  `controlplane database exec`). Every WAL segment, and a base backup a day
  (`spin-postgres-backup.timer`), go sealed to the installation's archive bucket
  (`database.archive` in the installation's document). Seven base backups are kept: daily ones,
  one before every handover and one after every restore, once the restored database has let
  people in.
- **Handover, at a release.** The new machine asks, in the handover bucket
  (`database.handover`), for the database. The machine that holds it stops, takes a base backup,
  archives what it wrote and lets go; the new machine lays that backup and replays the archive.
  The old machine's unit exits and stays down, and its data stays on its disk.
- **Opening.** The new machine's copy is the installation's from the moment its control plane is
  about to let people in, which it records in the handover bucket under the next number, once and
  for good. Until then nothing it does goes to the archive. If the update does not work, the new
  machine gives the database back (`spin-database give-back`), and the old one starts again with
  its own data within seconds. Once it has opened, nothing goes back by itself.
- **Restore.** A machine with no database of its own restores the newest base backup and replays
  every WAL segment after it once the holder is gone: it said that it let go, or it has said
  nothing for the three minutes in which the new machine asked it.
- **A handover bucket that does not answer.** The machine that holds the database goes on for as
  long as the installation's name points at it, says so, and goes on archiving what it writes.
  Where the name points at another machine, or cannot be looked up, or nobody was let in yet, it
  stops the database after two and a half minutes, before another may take over, and starts it
  again when the bucket answers, unless another opened it.
- **Restore to a point.** An operator on the control plane's machine can restore the database
  to a time, a place in the WAL or a chosen base backup (`spin-database restore`, below). It
  replays to that point and starts a new history there: the writes after it are left out, and
  every later restore follows the new history.
- **What a restored database does not know.** Runners that joined after the point have no row in
  it, a disk made since is in none, and every runner reads as silent since the point. The control
  plane therefore gives back no machine of an autoscaling group that was started before the
  restore was noticed, until its runner is heard again or an administrator removes it. It sees a
  restore by itself where more than a minute of writes was left out, by a mark that it keeps in
  the database and in the volumes' bucket. `spin-database restore` tells it of every one.

## Impact

While the new machine hands over or restores, the control plane does not start: the API and the
dashboard are down. Running workspaces keep running. A restore after a machine died loses what
that machine wrote and had not archived: at most about five minutes of writes, the archive's
timeout. A restore to a point loses every write after that point, the bad one and every good one
since: pick the latest point before the bad write.

After a restore to a point the machines of the autoscaling groups are kept, and paid for, as said
above. Those of runners not heard again take no work, and count among the most runners their kind
may have.

## Diagnose

1. From anywhere:

   ```
   spin admin health
   ```

   The *database* and *database archive* parts say whether it answers and whether WAL is waiting.
   [Admin → Metrics](/admin/metrics?dashboard=spin-db-performance), section *The archive*, shows
   WAL waiting, time since the last archived WAL and archive failures.
2. On the control plane's machine (its Session Manager shell, or however the installation reaches
   it):

   ```
   sudo systemctl status spin-postgres.service
   sudo journalctl -u spin-postgres.service --since -1h
   ```

   The log lines say what it is doing:
   - `asked the machine that holds it to hand it over`, then `handed over`: a normal release.
   - `the machine that held it stopped saying so and did not hand it over`: the old holder is gone,
     and a restore follows. `last_said` is when it was last heard, and `archived_at` when the
     archive got its last file: what the installation accepted after that may be missing.
   - `another machine holds the database and does not hand it over`: the holder says that it is
     there and does not answer, or could not archive what the line names. This machine takes
     nothing from under it: look at that one.
   - `another machine asked for it; keeping it, since the archive does not take what it wrote last`:
     an update asked for the database, and this machine keeps it, since those writes are on its disk
     alone. It did not stop. Make the archive take files
     ([database-archive-behind](database-archive-behind.md)), wait until `spin admin health` shows it
     healthy, then update again. If nothing makes it take them, see *The archive cannot be made to
     take files* below.
   - `the database is not handed over: what it wrote last could not be archived`: the same, found out
     only once it had stopped. It starts again by itself.
   - `laid the archive's newest base backup`: replaying; this can take minutes.
   - `ready; it is the installation's once its control plane opens it`, then `opened; serving`:
     the database is up, and then the control plane has let people in.
   - `cannot start yet; trying again` or `waiting for the handover bucket`: a bucket or a key does
     not answer. It goes on by itself when it does; `systemctl status` says what it waits for.
   - `the handover bucket has not taken this machine's word that it holds it`: this machine is cut
     off from the bucket. The line says whether it goes on, since the installation's name is its
     own, or stopped its database because another may have taken over.
   - `a machine asks for it in words this one cannot read; it is not answered`: a request in the
     handover bucket is damaged, or sealed under a key this machine does not hold. It keeps no
     other from being answered.
   - `there is an opening in the handover bucket that this machine cannot read`: the line names the
     object, `handover/<number>/opened`. It is sealed under a version of the key this machine does
     not hold. See *An opening that cannot be read* below.
   - `the installation's is another copy; stopping this one`: another machine opened the database,
     or this one gave it back. Its unit stays down.
   - `the machine it was taken from holds it again; stopping this copy`: the update went back before
     this machine let anybody in. Its unit stays down.
   - `handed over without WAL the other machine could not archive`: the old machine runs an earlier
     release, and some writes are only on its disk.
   - In the boot's log (`journalctl -u spin-boot`), `It is not known whether this machine let people
     in`: an update did not work, and the handover bucket or this machine's document does not say
     whether anybody was let in here. Nothing is handed back, so that no write is lost, and it asks
     again until it is answered. The old machine takes the installation back after fifteen minutes.
   - `the archive holds WAL and no complete base backup`: the database refuses to start empty.
3. What the archive holds, to choose a point to restore to (on the control plane's machine):

   ```
   sudo spin-database bases
   ```

   One line per complete base backup: its id, when it was taken (UTC), its timeline and the WAL
   segment it starts in. Each restores to any time from when it was taken to the end of the WAL,
   whose last segment and the time the bucket says it was stored are printed below the list.

## Fix

- **Before a release**, make sure the archive is current: `spin admin health` shows the archive
  healthy, and [database-archive-behind](database-archive-behind.md) is not firing. To take a
  fresh base backup now, on the control plane's machine:

  ```
  sudo systemctl start spin-postgres-backup.service
  ```

- **A handover is slow**: the new machine waits as long as the old one keeps saying it holds the
  database. Let it finish; do not stop the old machine mid-handover.
- **The database waits for a bucket**: see that the machine reaches both buckets and that its role
  may still read and write them. Nothing has to be started by hand afterwards.
- **The old machine is gone**: nothing to do; the new machine restores from the archive on its
  own. Keep both buckets and the installation's encryption key: the archive is sealed under keys
  derived from it, and a machine without every version of the key cannot read it.
- **An opening that cannot be read**. While this machine is the one that says it holds the database,
  it goes on, but it does not start again and nobody is handed the database until the object is
  dealt with. If an update that added a version of the key is running or ran, its machine opened the
  database: that one is the installation's, and the object stays. If no machine of the installation
  has that version, something else put it there: find out who can write to the handover bucket, then
  delete the one object the line names, and nothing else in the bucket.
- **The archive cannot be made to take files**, and the machine has to be replaced all the same (its
  disk or its role is what is broken). This loses writes: everything accepted after the archive's
  last file, whose time `sudo spin-database bases` prints below its list. On the machine that holds
  the database, stop the watch first, which would start the others again within a minute:

  ```
  sudo systemctl stop spin-controlplane-watch.service
  sudo systemctl stop spin-controlplane.service spin-postgres.service
  ```

  The database's journal says `stopped with WAL it could not archive` and names the files, which are
  on this disk alone: keep the disk if those writes matter. The next machine takes the database at
  once, from the archive. To go back instead, start the three units again.
- **WAL left on the old machine** or **no complete base backup**: stop and escalate. Do not delete
  anything in the archive or handover buckets, and do not start a database by hand.

- **Undo a bad write** by restoring to a time before it. On the control plane's machine:

  1. Find when the bad write happened (the audit log, the control plane's journal) and pick a
     time just before it, in UTC: `2026-11-12T09:30:00Z`.
  2. Stop the watch first, which would start the others again within a minute, then the control
     plane and the database. Stopping the database archives its last segment; its log says
     `stopped with everything it wrote archived`.

     ```
     sudo systemctl stop spin-controlplane-watch.service
     sudo systemctl stop spin-controlplane.service spin-postgres.service
     ```

  3. Restore. The newest base backup taken before the time is laid and replayed to it:

     ```
     sudo spin-database restore --to 2026-11-12T09:30:00Z
     ```

     `--base <id>` (from `spin-database bases`) lays that base backup instead, and with no `--to`
     replays it to the end. `--to-lsn <lsn>` (like `0/16B3748`) ends at a place in the WAL
     instead of a time. The restore is laid beside the machine's database, which is replaced
     only once the restore has come up: a refused or failed restore leaves it as it was. It
     ends with `restored; start spin-postgres.service to serve it`.
  4. Start them again; the database serves the restored copy:

     ```
     sudo systemctl start spin-postgres.service spin-controlplane.service
     sudo systemctl start spin-controlplane-watch.service
     ```

  5. Have the storage collection delete nothing for now (*The storage collection after a restore*, below).
  6. See to the machines that are kept and to the runners (*Machines kept after a restore* and
     *Runners after a restore*, below). A revoke is not undone.

  **A disk that was given to a runner after that point** goes to no other runner until that one has said what it has of
  it: it may have writes that the store has not. Bring that runner back, and start the workspace once it is. The runner that
  the restored database names does not write over what came after either: it refuses the disk as `lease_lost`
  ([volume-not-served](volume-not-served.md)). Nothing lists such workspaces. A refused start, recovery or `controlplane
  storage attach-volume` tells of one, as does a workspace that waits for room, and one held on a silent runner
  ([workspace-held](workspace-held.md)):
  - `a runner that had the workspace's disk after that backup has yet to say what it has of it` or `a backup that does not
    have the runner with the workspace's disk`: in the first ten minutes after the restore was seen or declared, that runner
    may be on its way, and nobody can give up what it has.
  - `a runner that was given the workspace's disk after that backup may have newer writes of it`, or `published nothing of it
    since`: those ten minutes are over, or the runner is revoked. The workspace still waits for it, however long that takes.
    The workspace's owner runs `spin workspace recover <workspace>`, which changes nothing and says what a recovery does:
    - Where that runner is connected and has room, the disk goes back to it, with all that it has. Nothing is given up. The
      question says so once that runner has said that it has the disk. It does not say so where the bucket was put back to before
      that runner was given the disk: the disk may then go on without what the runner published, which it keeps and does not
      serve.
    - Where it is gone for good, the workspace starts from the last commit in the store, and what that runner had not
      published is given up. The command that goes ahead names what the question was of (`--lost-grant`), so
      nobody can type it ahead. Neither a drain nor `rehome_after_seconds` does this by itself. A runner that had the disk
      before that one is not waited for, whether it was removed or not.
    - Where the bucket was put back too, two runners may each have the newest writes, and the question names both. One of them
      can be the one that the restored database has the disk on. One recovery answers for both: the disk goes back to the one
      that is connected, and what the other has is given up, or both are gone and what both have is. To revoke or remove a
      runner does not answer for it. An administrator does it for the owner with `spin admin workspace recover` ([workspace-held](workspace-held.md)).
    - `this workspace's runner has yet to find that another was given its disk after that backup`: the workspace's own runner is
      connected, and lets go of the disk by itself. Run the command again in a minute.

  A workspace that was suspended, or being resumed, at the point keeps what it was suspended with as a snapshot, with its
  memory. The question names it, and `spin workspace restore` goes back to it.

  Where the message says that an administrator can have the runner join again, it joined after that point, and the restored
  database does not have it. See *Have to join again*, below.

  **Which disk each workspace goes on from.** A start of a suspended workspace and a restore of a snapshot put it on another
  disk, and the restored database names the one before. So as the control plane starts, it reads in the bucket which disks
  were made since that point. Until it has read them, no workspace starts, stops or is deleted, and `spin admin health`
  says so. That takes minutes. Where it takes longer, [Admin → Jobs](/admin/jobs?job=put-back-disks) says why:
  - `whether the database was put back to an earlier moment is not known yet`: see *The control plane does not know whether
    the database was restored*, below.
  - The bucket does not answer: it goes on by itself once it does.
  - `descriptor: it does not read as this volume's`: nobody can tell whose disk that one is, so none of them starts. Give
    the bucket back the object that it had there, or, where nobody needs that volume,
    `spin admin storage remove <volume_id>`. It may be the newest disk of a workspace, which then goes on from an older one:
    the storage list says so of it until the disks are read.

  A run of that job also names each disk that a workspace is on and whose descriptor does not read. That holds up nothing, and
  the workspace goes on from that disk. After an earlier restore it may have gone on from another one, which only that
  descriptor said: before it is started, see in `spin admin storage list` whether the bucket has a newer disk of it. The list
  says `with no readable descriptor` of such a disk for as long as that is so.

  Then it puts each workspace on the last disk that it ran on, stopped. Its history says so, and its owner starts it. It waits
  first for the runner of every other disk that the workspace had since that point, and of the one that the restored database
  names, to say that it has nothing more of it. The last disk itself is not waited for where its runner is known and away: the
  workspace is put on it, and starts once that runner is back. **These wait for a person**, for nothing says which disk is the
  last:
  - One with a disk of before the last on a runner that is away, or that left the installation since. Only that runner can
    say that it has nothing more of it. Where the autoscaler changed machines since that point, that can be most of those
    that were started since.
  - One whose newest disk is on a runner that joined since that point, until that runner has joined again. See *Have to join
    again*, below.
  - One with nothing published of its newest disk. It was started so shortly before that nothing of it was uploaded, or a
    restore of a snapshot was not followed by a start: both look the same.
  - One with two disks that were made within minutes of each other, one whose earlier disk was written to after the last
    one was made, and one that was given a disk while its project was another team's.
  - One whose runner of before has a machine of it up, and does not say on which disk.
  - One that was suspended at that point and whose owner chose the disk of before already, after an earlier restore, until
    the runner of that disk is back.
  - One with a disk that cannot be recorded. [Admin → Jobs](/admin/jobs?job=put-back-disks) names each such disk and its
    workspace, and says why: most often its key is of another key service than the installation has now. Give the installation
    that key service again, and the disk is recorded within a minute. Or have the owner choose another disk, which gives up
    what is on this one. No other workspace waits for it. The storage page lists such a disk, and that it stays for its
    workspace.
  - One with a disk of a team that the database does not have, as its project was moved to a team that was made since that
    point too, or that was deleted since. The disk cannot be recorded, and [Admin → Jobs](/admin/jobs?job=put-back-disks)
    names both. A team that is made again under the same name is another one, and no command gives the disk to a workspace.
    Where the team was made since that point, the way to have the disk back is to restore the database again, to a moment
    after the team was made, which gives up what the database took in since this restore. Decide that before the owner
    chooses another disk: the choice is kept in the bucket, and a later restore goes by it. Where the team was deleted,
    nothing brings the disk back, and the owner chooses another. The disk stays in the bucket meanwhile, and after the choice
    until somebody removes it.
  - One with a disk whose descriptor in the bucket does not read any more. [Admin → Jobs](/admin/jobs?job=put-back-disks)
    names that disk. Give the bucket back the object that it had there, and the workspace goes on within a minute. Or have the
    owner choose another disk.

  **A workspace whose project was moved to another team since that point** is the team's of before again, and the disk that it
  has is that other team's: a workspace goes on from disks of its own team. So nothing starts it, and no snapshot is taken of
  that disk. One that is suspended, and did not run since, is not held: the bucket or its runner says so. `put-back-disks` stops
  each that runs once it has read whose its disk is, also where another disk does not read, and the workspace's history says why.
  Do not wait for that where one runs: `spin workspace quarantine <workspace-id> --reason "<why>"`, a security administrator's
  command, stops it at once, while any other stop of it and a move of its project are refused until the disks are read. That is
  **by force**: what its guest had not written to the disk yet is lost. `spin workspace unquarantine <workspace-id> --reason "<why>"`
  lets go of it once its project is where it belongs.

  Once the disks are read, move each such project there again (`spin project move <project> --team <team>`), and its workspaces
  go on by themselves, with what was written there. `spin admin workspace recover <workspace-id> --reason "<why>"` says which team
  that is. Its owner is told to ask you, and not whose the disk is. Where that is not to be:
  - They go back to what their own team had, by the command that the refusal names:
    `spin workspace restore <workspace> <snapshot-id>`. After that, no move of the project brings the other disk back to the
    workspace.
  - Where there is no such snapshot, `spin workspace restore <workspace>` goes back to what the workspace was created from. **All
    that its own team had is given up** with it.
  - Where that recover says that the disk is of a team that this installation does not have, no move brings it back. The team was
    made since that point, or deleted. With `--accept-data-loss --gives-up team` the recover takes the disk from that team for
    good, and gives it to the team that the workspace is of now: **its people read from then on all that was written to it**. The
    audit log says who did it. Where the team was made since that point and is to have its disk back, restore the database again instead, to a
    moment after the team was made.

  Some disks that an earlier release made do not say whose they are. As soon as the disks are read, move the projects of those that
  were moved since that point again. Quarantine first, as above, each workspace of theirs whose people are not to start it before
  that. `put-back-disks` names those disks, each with its workspace, in the control plane's log, a hundred to a line:

  ```
  journalctl -u spin-controlplane.service --since "1 hour ago" | grep 'does not say whose'
  ```

  The page of each of these says that it waits to be given its disk, and nothing starts it. `spin admin health` says how many
  wait. Have a runner that is only away come back first: most of them are then settled by themselves. For the others, ask
  each owner to say which disk it is:

  ```
  spin workspace recover <workspace>
  spin workspace recover <workspace> --from <disk> --accept-data-loss --gives-up <what it names>
  ```

  The first changes nothing, and lists the disks with when each was made, by whom, from which snapshot, when it was published
  last, and what its runner has that is not published. The page's Recover shows the same. **What was written to any other
  disk is given up**, and stays in no workspace. Where the runner of such a disk is not connected, the disk is taken off it
  at once, and what it had not published is lost. A start waits 90 seconds then, as that runner may still have the workspace
  up. The newest that was published after the others is nearly always the one. Whoever chooses the disk that the workspace
  was suspended with has it start from what is on that disk, once its runner is back. The memory that it was suspended with
  is kept only where that runner says that nothing was written since. Where the list says of every disk why it cannot be
  chosen, the workspace waits until one of those reasons is gone.

  The list says of a disk that the bucket no longer has all of it. Such a disk opens only on a runner that has it. Chosen there,
  all of it is lost where that runner does not come back. Where no runner has it, it opens nowhere and cannot be chosen. The one that
  the database names can, to restore one of its snapshots: nothing starts from it before that. Before anybody gives such a disk
  up, give the bucket back what it lacks: `controlplane storage gc` names each object under `LOST`
  ([volume-not-served](volume-not-served.md)). Then ask again. What the bucket does not answer within a few seconds, the list
  says is not known. Ask again then too, before you choose.

  Where it was given a disk while its project was another team's, the owner cannot choose, and is told only that. An administrator
  sees that disk, and which team that is: `spin admin workspace recover <workspace-id> --reason "<why>"`. Nobody can give a
  workspace a disk of another team that is there, not even an administrator. Have the project moved there again
  (`spin project move <project> --team <team>`), and the workspace is then settled by itself, or its owner asked. To give up
  what the other team's disk has instead, choose the other one for the owner, with `--from <disk> --accept-data-loss`.

  **The database can be restored again**, to an earlier or to a later moment. What was chosen before is kept in the bucket: a
  workspace goes on from the disk that was chosen, also where the database names another by then, and its owner is asked again
  only of disks that it was given since.

  **An earlier release does none of that**: a start there goes on from the disk of before, and what was written since is
  given up. Before step 2, see on the control plane's machine that `spin-controlplane serve --help` names `put-back-disks`. If
  it does not, update the control plane first. That your own `spin` is new says nothing of it.

  **A workspace that was suspended at that point**, and was started since on the disk that it had, is suspended there again.
  Started now, it goes on from that disk with what was written since: its runner says that it ran. What it was suspended
  with stays as a snapshot, and its history says why. That takes its runner:
  - While its runner is away, the bucket may say it: where it has more of that disk than the workspace was suspended with, a
    start goes on from that, and where it still has the memory, the workspace did not run there, and resumes. In any other
    case nobody knows, and a start is refused: `its runner, which may have newer writes of its disk, is not connected to say
    so`. Have that runner come back, and start the workspace then. Where it never will, `spin workspace recover <workspace>`
    says what that gives up, and with `--accept-data-loss` the workspace starts elsewhere, from what it was suspended with.
  - A control plane of an earlier release does not refuse it. There, see that the runner is back before anybody starts a
    suspended workspace: while it is away, a start goes back to the old memory, on another runner, and **what was written
    since that point is given up**.
  - A recover goes by the bucket as a start does, whichever comes first. Where the bucket has more of that disk, the workspace
    goes on from it and resumes no memory, and the question says so before anybody accepts.
  - The memory proves nothing where the workspace had gone on from its disk before, after an earlier restore, as it is kept for
    its owner then. What it published since is found all the same. What it had not is on its runner alone: where the recover
    says that this is not known, have that runner come back first. A start does not ask, and resumes the old memory.
  - Where the bucket was put back too, it has the memory of then again, and that says nothing of what came after. Have that
    runner come back before anybody starts or recovers the workspace: what it wrote since is there alone.
  - Where a start or a recover says that it was another team's since, which has its disk, have the project moved there again, as
    above. What the refusal has its owner restore instead is what it was suspended with. Its memory is gone, so the restore is
    without it.
  - `the memory that this workspace was suspended with is being deleted, and the object store still has it`: its owner deleted
    that snapshot, and the bucket refuses the delete. See why it does. Until then `spin workspace start --from-disk <workspace>`
    starts it, from the disk that it was suspended with.
  - A start waits while the runner is connected and has yet to say what it has. That takes a minute. A drain of that
    runner waits for it too, before it moves the workspace.
  - `its runner refuses its disk, so nobody can say whether it has newer writes there`: nothing waits for a runner that
    refuses the disk. See why it does ([volume-not-served](volume-not-served.md)), and start the workspace once it serves
    the disk again. Where it never will, `spin workspace recover <workspace>` starts it elsewhere, from the store, and says
    first what that gives up.
  - Where the runner is of an earlier release still, or the control plane was as the database was put back, the run may not
    be known, and the start goes back to the old memory too. Where what was written since matters, do not start the workspace, and
    escalate.

  **A workspace made after that point** is not in the restored database. Its machine is stopped, and no command gives
  the workspace back to its owner. Its disk stays: what it had published is in the bucket, and what it had not is on
  its runner alone. Before anybody removes anything:
  - Note what was made since the point (the audit log from before the restore, or its owners), and what of it matters.
  - Remove nothing that the storage page or `spin admin storage list` calls an orphan with `--accept-data-loss`. That
    deletes the disk in the bucket and on its runner. Without it a removal is refused, until every runner has said what
    it keeps since the restore, and after that where one has the disk.
  - Its runner's machine is kept. A runner that is heard after a restore says all that it keeps, within minutes, and
    until then no machine of its own goes. From then on its page in [Admin → Runners](/admin/runners) names each disk
    that only it may have, and an update, the autoscaler and a plain removal leave it
    ([disk-only-on-its-runner](disk-only-on-its-runner.md)).
  - A later restore changes nothing of this, however long after: what an earlier one lost keeps its runner's machine too.
    **An earlier release goes by the last restore alone**, and gives back the machine of a disk that the one before lost:
    if you restore a second time on one, account for those workspaces first.
  - Do not remove or revoke such a runner with `--leave-workspaces` until each of those workspaces is accounted for: that
    gives up every disk on it.
  - What such a disk was made from stays in the bucket too. On an earlier release it does so only while the storage
    collection deletes nothing (*The storage collection after a restore*, below).
  - A runner of a release that does not say what it keeps is kept too, and its page names *disks that it has not named*.
    No update replaces it, and the autoscaler does not give it back. Remove it by hand once nothing on it is wanted.
  - A runner that you registered with a token, and whose machine is gone, never says what it keeps. Until
    `spin admin runner revoke <runner-id> --leave-workspaces`, which gives that up, each removal of an orphan waits for it.

  **A workspace that was in the trash at that point** is there again, though its owner may have taken it back since and
  worked on. Look there first: ask the owners to run `spin workspace trash`, and `spin workspace undelete <workspace>`
  for each that they still use. Where a runner may have the only copy of its disk, it is not erased when its days are
  over, and can still be taken back then. [Admin → Storage](/admin/storage) says so of the disk. Where nobody wants it,
  `spin admin storage remove <volume_id> --accept-data-loss` ends it with its workspace.

  The same holds of a disk that was given to a runner after that point, also where the restored database does not have that
  runner: the bucket says which one it was. Once the days of such a workspace are over, [Admin](/admin) names its disk as a
  problem of the database, with the runner and the command that ends it. Have that runner back (*Have to join
  again*, below), or the workspace undeleted by its owner. A runner that has the disk of such a workspace is kept, and its
  page names the disk, until it says that all of it is published. Where the problem says that the runner is gone for good,
  what it alone had is lost already: the owner takes back what the store has, or you end it. **An earlier release waits for
  no runner that joined after that point**, and erases the workspace with its disk when its days are over.

  **A runner that joined after that point** is not in the restored database either. Where autoscaling is on, its machine
  is kept (*Machines kept after a restore*, below). An earlier release does not keep it: it may give the machine back as
  soon as the control plane starts, with every disk on it, and `autoscaling_idle_minutes` does not hold it. Before step 2,
  see that `spin-controlplane serve --help` names `SPIN_CP_DATABASE_PUT_BACK_TO`. If it does not, compare when each runner
  joined with the point. If a runner joined after it, do not restore: note which ones, and escalate.

  **Start the control plane of the release that last ran here**, not an earlier one. The runners refuse what an earlier one
  asks, and no workspace starts or stops. Where you go back to an earlier release all the same, do this once the database
  is restored and before its control plane starts. If it was started already, do the same.

  1. Start the restored database alone. Where your cloud runs the database, leave out the last line:

     ```
     sudo systemctl stop spin-controlplane-watch.service
     sudo systemctl stop spin-controlplane.service
     sudo systemctl start spin-postgres.service
     ```

  2. Read the highest name under `control-plane/terms/` in the volumes' bucket, which is a number of 20 digits:

     ```
     aws s3 ls "s3://<volumes bucket>/control-plane/terms/" | awk '{print $NF}' | sort | tail -n 1
     ```

  3. Put it in the place of `<highest>`, or `0` where there is none. Where your cloud runs the database, give it the
     `UPDATE` by its own client:

     ```
     sudo /usr/libexec/postgresql18/psql -h /run/spin-postgres -U spin spin -c "UPDATE control_plane_leader
       SET term = GREATEST(<highest> + 1, (extract(epoch FROM now()) * 1000)::bigint)"
     ```

     It prints `UPDATE 1`.
  4. Start the control plane:

     ```
     sudo systemctl start spin-controlplane.service spin-controlplane-watch.service
     ```

  This procedure puts back the database alone, and **leaves the installation's bucket as it is**. Do not put the bucket
  back to an older day beside it: what was published since is then on the runners alone. They keep it, and say so
  ([disk-only-on-its-runner](disk-only-on-its-runner.md)), but no command puts it back into a workspace. Where the bucket
  was put back by deleting what is newer, a disk made since looks deleted. Its runner keeps it all the same. **An earlier
  release has the runner remove it within seconds**: if both were put back already, do not start its control plane. Stop
  the runners first, and escalate.

  What a restore refuses, and what to do instead:
  - `the database is serving: on this machine`: step 2 was skipped; stop the database first.
  - `the database is serving: on <machine>`: another machine holds the database. Restore there,
    or stop its database first.
  - `has not happened yet`: the time is in the future. For the newest state there is nothing to
    restore; leave out `--to` to replay to the end.
  - `its oldest base backup ... was taken at ..., after ...` or `base backup ... was taken at
    ..., after ...`: the archive holds nothing that far back (seven base backups are kept), or
    the base named is newer than the time. Choose a later time or an older base backup.
  - `its WAL ends before ...`: the time is after the last write the archive holds. Leave out
    `--to` to replay to the end.
  - `holds no complete base backup <id>`: copy the id from `spin-database bases`.

- **A database that your cloud runs** (`database.external`), put back from its backup, from a
  snapshot, to a point in time or from a dump. What is said above of disks, runners and the bucket
  holds here too. The control plane sees such a restore by itself, except where the backup is from
  a release without the mark, where less than a minute was left out, where the volumes' bucket was
  put back with it, or where the installation has no such bucket. Say it in each of these cases, and wherever you do not know: said twice, it
  is one restore. **Where the database was restored once before and this time is not said**, a runner may be told that a
  disk is deleted which was brought back since, and erase the only copy. Say it **before the control plane starts on the restored database**, since its
  first pass over the machines comes within seconds of that.

  1. On the control plane's machine, stop the watch and the control plane:

     ```
     sudo systemctl stop spin-controlplane-watch.service
     sudo systemctl stop spin-controlplane.service
     ```

  2. Put the database back, and wait until it takes connections.
  3. Give the control plane the moment the database is at now, in UTC. `/run` is emptied when the
     machine starts again, and by then the database has it.

     ```
     sudo mkdir -p /run/systemd/system/spin-controlplane.service.d
     printf '[Service]\nEnvironment=SPIN_CP_DATABASE_PUT_BACK_TO=2026-11-12T09:30:00Z\n' |
       sudo tee /run/systemd/system/spin-controlplane.service.d/put-back.conf
     sudo systemctl daemon-reload
     ```

     Where the control plane runs in another way, set that variable, or `put_back_to` under
     `database` in its document.

     Where you do not know it to the minute, say an earlier moment and not a later one: what was made between the two
     is taken for deleted otherwise. **Was the database restored before?** `spin admin audit --action database_put_back
     --since 0` says when, if you ask before step 1. Then never say a moment from before that, unless the backup is from
     before it: the control plane takes the two for one restore, and no longer keeps the machines of what the first lost.

  4. Start them again. The control plane's journal says `The database was put back to an earlier
     moment, as was declared`.

     ```
     sudo systemctl start spin-controlplane.service spin-controlplane-watch.service
     ```

  5. Go on as after any other restore, with *The storage collection after a restore*, *Machines kept after a restore* and
     *Runners after a restore*, all below.

- **The storage collection after a restore.** From a day after the restore was noticed, it deletes from the bucket what no
  row of the database needs. Until then each of its runs says `Waits 1` in [Admin → Jobs](/admin/jobs), and the run's log
  says from when it deletes. Something that was made after that point has no row, as a snapshot that somebody took then.
  If you restore again to a later moment, its row is back and what it needs is not. So right after the start have the
  collection only report:

  ```
  spin admin settings set storage_gc_report_only true
  ```

  Do so even if you had set it before: the restored database may have it off. Leave it on for some days, until you know
  that you keep this database and nobody misses anything, and then set it to `false`. The bucket grows meanwhile.
  **On an earlier release leave it on until you update.** Its collection does not wait for that day. It also deletes what
  the disk of a workspace made after that point stands on, and that disk then opens only on the runner that has it.
- **Machines kept after a restore.** `spin admin health` names each, and so does
  [Admin → Runners](/admin/runners) under *Machines kept for their disks*, with when it was started
  and when its runner was last heard.
  - Its runner is back by itself: it leaves the list within five minutes of the restore. A workspace
    made since the point may be on it all the same, and it is kept for that disk once it says so
    (*A workspace made after that point*, above).
  - Its runner does not come back: a restart of the machine from its cloud's console has it join
    again. **What runs on it stops.** From then on the machine is kept only for the disks that its
    runner says it has. That the runner joins is read from how a machine starts, and was not tried
    after a restore: try one machine first.
  - The reason says that its runner is revoked: no restart brings it back, and a revoke gives up
    nothing that is on its disks. The machine is kept until somebody removes it.
  - Nobody needs what may be on its disks: `spin admin runner remove <runner-id>`, or with the
    machine's id (`i-…`) where no runner is registered from it. Its disks go with it. Where the
    installation sizes no fleet, Remove only takes the runner off the list: the machine and its
    disks stay until you end it in its cloud.
  - All of them are kept, and the reason says that the volumes' store has not said whether the database was put back
    (that it has not answered, on an earlier release), or that what the bucket has at `control-plane/mark` is not what the
    control plane writes there: nothing was restored that anybody knows of. The next part says what to do. The list then
    empties by itself.

- **The control plane does not know whether the database was restored.** As it starts, it reads that in the volumes'
  bucket, in the object `control-plane/mark`. Until it has, no workspace starts, stops or is deleted, as it may have been on
  another disk than the database says. No runner joins with a registration token, and no machine is given back. What runs
  goes on running. That is so whether or not anything was restored. The bucket answered as the control plane came up, and
  then did not give that object: it is slow, or it went away since, or it refuses that object alone. `spin admin health` says
  which of these to look at:
  - `the volumes' store has not said (the control plane's log says why)`: on its machine,
    `journalctl -u spin-controlplane.service --since "10 minutes ago"` has the reason beside `Could not mark the database and
    its store`. The control plane asks again every ten seconds. Where nothing was restored, workspaces start again as soon as
    it is told. Where something was, go on as after any restore.
    - The bucket is slow, or does not answer: make it answer.
    - Access is denied: the bucket answers, and refuses that object. Have the control plane's credential read and write
      `control-plane/*` and list the bucket (`s3:ListBucket`). Without the second, S3 says of an object that is not there yet
      that access to it is denied.
  - `what the volumes' bucket has at control-plane/mark is not what the control plane writes there`: if the database was
    put back, say so first (*A database that your cloud runs*, above). Then delete that object from the volumes' bucket:
    the control plane makes it anew within a minute.

  Where the bucket does not answer at all as the control plane starts, it does not come up, and `spin admin health` answers
  nobody. The same log says why, and it comes up by itself once the bucket answers.

- **Runners after a restore.** What runs on them goes on. The restored database does not know what
  token a runner was given after that point.
  - **Back by themselves**: the runners that were in the installation at that point and have not
    booted since, once the volumes' bucket answers. The audit log says of each whose token was not
    known: `The database was put back to before runner <runner-id>'s last token, and the runner was
    let in with it`.

    ```
    spin admin audit --action runner_let_back_in --since 0
    ```

    **The revokes of after that point are made again by themselves**, as the volumes' bucket has them.
    The audit log says of each that the runner `was revoked after the moment that the database was
    put back to, and the bucket says so`. Of a runner on whose host a root shell was opened after that
    point it says that instead. It is revoked too, as it is once the shell is over.

    ```
    spin admin audit --action runner_revoked --since 0
    ```

    Once the job `mark-ended-boot-keys` succeeds ([job-failing](job-failing.md)), see that each revoke
    made since that point is there: ask whoever may have revoked a runner. Make one that is not there
    again (`spin admin runner revoke <runner-id>`). It may be missing where it was made in the last
    minute before the database was lost or while the bucket did not answer, where the bucket was put
    back as well, where the database was restored more than once since, or on an earlier release.

    **A restore does not undo a revoke**: not one that was a mistake, and not that of a runner that
    was registered again since. To have a runner back that you added with a token, register it once
    more. Any other, as a machine of an autoscaling group, does not join again once it is revoked. See
    first whether anything on its disks is wanted. Then remove it (`spin admin runner remove <runner-id>`),
    which ends the machine, and its group starts another when it needs one. Where the installation sizes
    no fleet, end the machine in its cloud as well. Where the removal is refused for disks that only the
    runner may have, [disk-only-on-its-runner](disk-only-on-its-runner.md) says how to copy them, and how
    to remove the runner with them.

    **End the machine of each runner that first joined after that point and was revoked since.** The
    restored database has no row of it, so there is nothing to revoke: ask whoever may have revoked a
    runner. See first whether a workspace made since that point is on the machine (*A workspace made
    after that point*, above), as its disks go with it. Then end it in its cloud, or where it runs.

    **Make new registration tokens**, after the restore is declared where it has to be (*A database
    that your cloud runs*, above), as that ends every token that is open then. The restored database
    has those of that point, whatever became of them since, so each that was open ended as the control
    plane recorded the restore. So it is after a failover to a copy of the database that lacked its
    last minute. `spin admin health` names them. Make another for whoever still needs one
    (`spin admin token create`), and take the old one off that list
    (`spin admin token revoke <token-id>`). A pool's token is re-minted on the control plane's machine
    ([key-rotation](key-rotation.md)): until then none of the pool's new machines joins.

    ```
    spin admin audit --action database_put_back --since 0
    ```

    That says when it was recorded, and how many tokens ended. Where it says nothing of this restore,
    or on an earlier release, no token ended: end each that is open yourself (`spin admin token list`).

    **Look at how many runners each class has against its maximum**, on [Admin → Runners](/admin/runners), half
    an hour after the control plane started: *3 of up to 2 asked for* is one too many. An administrator may have
    had one started above the maximum for an update after that point ([runners-not-joining](runners-not-joining.md)).
    The restored database does not know it, so nobody is asked about that runner. It is paid for until a runner of
    the class holds nothing for `autoscaling_idle_minutes`, which then goes.
  - **Have to join again**: the runners that booted or joined after that point, and were not revoked.
    Restart the machine from its cloud's console. **What runs on it stops.** Its runner joins again as
    the machine starts; one that was added with a token needs a new token.
  - A release that does not know `runner_let_back_in` lets none of them back by itself: each that was
    given a token after that point has to join again. So does a runner whose last token such a release
    gave, one whose last token came less than five minutes after the one in the database, and one
    whose last token is from before a rotation of the installation's encryption key, where the version
    before was removed. After a rotation, keep the version before for a day. And so does one that the
    volumes' bucket does not know, as where the bucket was put back to before the runner joined.

## Verify

`spin admin health` shows the database and its archive ok and exits 0, the dashboard loads, and
*Since the last archived WAL* on the database dashboard is under five minutes. After a restore to
a point, what the bad write changed is back as it was, and `spin-database bases` lists a new base
backup, on a timeline one higher, taken once the restored database let people in. No machine is
listed as kept for its disks, on [Admin → Runners](/admin/runners), that you did not mean to keep.

## Escalate

Stop at any error line above, at a restore that has not finished replaying after an hour, or
at anything that would mean deleting from the archive. Bring the `spin-postgres.service`
journal from both machines, `spin admin health` output, the release you moved from and to
(`spin admin versions` before and after), and open an issue at
https://github.com/spin-stack/spin/issues.
