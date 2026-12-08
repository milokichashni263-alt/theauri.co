AURI WEBSITE — LOCAL CODING PROJECT

FILES
- index.html: your Version 5 website.
- assets/: put your real product photos in this folder.

OPEN THE WEBSITE ON YOUR LAPTOP
1. Install Visual Studio Code (VS Code) from https://code.visualstudio.com/.
2. Extract the ZIP file.
3. In VS Code, choose File > Open Folder and select the extracted "auri-coding-project" folder.
4. Open index.html. To preview it, right-click index.html and choose "Open with Live Server" (install the Live Server extension if needed). You can also double-click index.html to open it in Chrome.

ADDING PRODUCT PHOTOS
1. Copy your photos into the assets folder. Use simple filenames, for example:
   ribbon-bouquet.jpg
   classic-ribbon.jpg
   pipecleaner-bouquet.jpg
   custom-bouquet.jpg
   crochet-keychains.jpg
   crochet-purses.jpg
   crochet-sweaters.jpg
   crochet-headbands.jpg
2. In index.html, find the product card's photo placeholder, for example:
   <div class="photo"><small>Ribbon</small></div>
3. Replace it with this (adjust the filename and alt text):
   <div class="photo"><img src="assets/ribbon-bouquet.jpg" alt="Ribbon bouquet"><small>Ribbon</small></div>
4. Add this CSS inside the existing <style> section:
   .photo img{position:absolute;inset:0;width:100%;height:100%;object-fit:cover;}
   .photo:has(img):before{display:none;}
5. Save the file and refresh the browser.

IMPORTANT
- Keep the assets folder beside index.html.
- Keep filenames and capitalization exactly the same in the HTML and assets folder.
- The Clash Display and DM Sans fonts load from the internet, so an internet connection is needed for those fonts.
- Instagram ordering is still a placeholder until your Instagram username/link is added in the HTML.
