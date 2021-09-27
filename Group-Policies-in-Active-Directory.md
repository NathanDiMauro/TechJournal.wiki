## Creating
1. In windows server manager click tools -> Group Policy Management
2. Right click on OU you want to add GP to (SYS255) -> create a GRPO in this domain

If for users 

3. Add group you want to apply GP to in security filtering
4. Add Domain Computers in security filtering
5. Delegation tab -> Advanced -> Apply group policy -> Deny
6. Remove Authenticated Users from security filtering

If for Domain computers 

3. Add Domain Computers in security filtering
4. Remove Authenticated Users from security filtering

## Editing
1. right click the GP -> edit
2. Choose policy from left menu
3. Double click policy in right menu
4. Enable policy 
5. Adjust any policy setting
6. Click apply
7. May need to run `gpupdate /force` for computer policies
