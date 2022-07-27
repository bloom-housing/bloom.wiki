The general flow of syncing core to HBA and deploying is:
1. Create a branch from HBA dev
2. Merge the latest core master into the branch
3. Open a PR to merge into HBA dev
4. Once that's merged, create a branch from HBA main
5. Merge HBA dev into the new branch
6. Open a PR to merge into HBA main
7. Merge the branch
 - this will update the HBA staging environment in Heroku
 - this will update the HBA partners staging environment in Netlify
8. Follow a similar process as above to merge HBA main into the HBA site branches 0.3_alameda, 0.3_smc and san-jose
9. When you're ready, promote staging in Heroku to production and publish the corresponding sites in Netlify

TODO: add more detail