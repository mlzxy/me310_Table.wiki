```shell
git clone https://github.com/BenBBear/me310_Table/  me310_Table   ## Download
cd ./me310_Table  
git checkout dev ## optional 
npm run-script deps  ## Install Dependencies
npm run-script run  ## run program with node-webkit-builder
npm run-script package  ## package the program for mac
npm run-script package-mac ## same as above
npm run-script package-windows ## as you can see, for windows, 
# and we have to run the program inside win8
# because of the touch screen system support.
npm run-script package-linux ## for linux
npm run-script package-all ## pack for all three platforms
```