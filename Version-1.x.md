While no longer actively supported, v1.x can be found on its [own branch](https://github.com/VisualPHPUnit/VisualPHPUnit/tree/1.x).
## Upgrading From v1.x to v2.x

VPU underwent a complete rewrite in v2.0.  Users who are looking to upgrade from v1.x are encouraged to follow the installation instructions for v2.x.

## What About My Data?

Because the UI has been changed, snapshots from v1.x will not render correctly in v2.x.

Test statistics generated in v1.x, however, can still be used.  When installing, ignore the migration and run the following commands against your old VPU database instead:

```sql
alter table SuiteResult change success succeeded int(11) not null;
alter table TestResult change success succeeded int(11) not null;
```