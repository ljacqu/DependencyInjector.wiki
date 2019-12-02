Note to self on how to release the project.

### Preconditions
- `gpg` command available on machine
- gpg + Github SSH key known
- Latest build successful
- Testmodule run successfully
- No local changes
- Dependencies branch merged (or intentionally not)

### Prepare release
- `mvn release:prepare -P release`

If fails, `mvn release:rollback -P release`

### Perform release
- `mvn release:perform -P release`

### Check release success
- Check on https://oss.sonatype.org/#nexus-search;quick~ch.jalu

### Project cleanup
- Close Github milestone
- Update version in README and add entry to changelog
- Adjust versions in testmodule

# Show new dependency versions
`mvn versions:display-dependency-updates`