1: Make a zip file from your current folder. (Datalink) 
  + zip -r Datalink.zip Datalink

2: Copy and paste the zip file into server.
  + scp Datalink.zip mbapp@10.148.81.79:/apps/mbaas/RA11_V3 (Ask Selva/Behnam for password)

3: Connect to server
  + ssh mbapp@10.148.81.79 (Ask Selva/Behnam for password)

4: `cd /apps/mbaas/RA11_V3`