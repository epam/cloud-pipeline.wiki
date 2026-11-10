This document describes how to update a credential secret for Cloud Pipeline deployment on Azure.

1. Open `portal.azure.com`
2. Navigate to: **App registrations** --> **\<app-name\>** --> **Certificates & secrets** (in the **Manage** menu section).
3. Above the secrets list, click the **New client secret** button.
4. In the appeared form, specify:
   - Description: `<secret-name>`
   - Expires: `730 days (24 months)`  
   Click the **Add** button to confirm.
5. Copy Value and ID of the new secret.

Then, SSH to the Core instance:

1. Create a backup of the current secret:
   ```
   cp /opt/root/az/secret.json /opt/root/az/secret.json_yyyyMMdd
   ```
2. Open the `secret.json` file and update the old `clientSecret` value to the copied secret Value from step 5 of the section above:
   ```
   vi /opt/root/az/secret.json
   ...
   ```
3. Change current credentials file:
   ```
   cp /opt/root/az/secret.json /opt/root/az/credentials
   ```
4. Navigate to `cd /opt/root/az` and update credentials within `kubectl`:
   ```
   kubectl delete secret cp-cloud-credentials
   kubectl create secret generic cp-cloud-credentials --from-file credentials
   ```
5. Restart deployment:
   ```
   kubectl rollout restart deployment/cp-api-srv
   ```
6. Wait until all `cp-api-srv` pods become ready 2/2:
   ```
   kubectl get po | grep api-srv
   ```