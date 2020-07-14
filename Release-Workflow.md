# Start a release

1. **_Create a release branch like _release/1.0__**

   This is the release branch where we commit fixes occurring during acceptance testing.

2. **_Build and Deploy_**

   Ensure the branch is built an deploy the application to the staging environment
 
3. **_Define the new next version in the _pom.xml_ on the main branch_**

   From now we work on the main branch for the next release

# Fix for a release branch

1. **_Create branch fix/*_**

   This type of branch is similar to the feature/* branches. Here you commit your  fix

2. **_Create a Merge/Pull Request_**
   
   It will be reviewed and merged by a maintainer to the release/* branch the fix is for

3. **_Delete the branch_**

   Don't leave garbage behind

# Finish a release

1. **_Merge_**

   Merge the release branch to _develop_ and _master_ branch

2. **_Tag_**

   Create a tag of the commit we want to release and name it like _v1.0_. The version is part of the release branch name.

3. **_Delete branch_**

   Again, don't lave garbage behind

# No Go's

Never add feature to an existing release branch, here we only perform fixes nothing else.

