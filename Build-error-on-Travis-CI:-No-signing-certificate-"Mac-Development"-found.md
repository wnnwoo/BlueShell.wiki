Travis CI build flow show the error:

❌  error: No signing certificate "Mac Development" found: No "Mac Development" signing certificate matching team ID "27PSKW9MUQ" with a private key was found. (in target 'BlueShell')

**Solution**:
open .xcodeproj file -> Build Settings -> Code Signing Identity -> **Sign to Run Locally**

