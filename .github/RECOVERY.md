# nakaya-world recovery

From a new machine with Git and repository access, use a fresh directory.

    git clone https://github.com/davidhjlindbergab/nakaya-world.git
    cd nakaya-world
    bash .github/verify.sh

Use Node 24 and npm. The check installs the locked dependencies and builds dist. Run npm run dev for the README smoke test. Use a disposable Supabase project for database work. Review supabase-schema.sql before applying it to an empty database and enable anonymous authentication. Check the client target before testing writes. Keep service role credentials in the password vault. Back up database records, authentication configuration and storage objects separately from Git. Test restoration in a separate project before any cutover.

## Release and rollback

Record the verified commit and archive checksums. Review CI on the target OS before approving a release. Retain the previous artifact and a dated backup of mutable data. Rehearse restoring a known good tag in a separate checkout. Use a reviewed revert for code changes. Check schema compatibility before rolling back services. Never overwrite live data during a drill.
