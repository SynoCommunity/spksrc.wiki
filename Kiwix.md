# Quick Start for Kiwix package

1. **Installation with the default settings**<br/>
   This will create a shared folder `/volume1/kiwix-share` and create an empty library file `/volume1/kiwix-share/library.xml`. After sucessful installation, the state of kiwix is `Running`.

2. **Open the kiwix page** on your diskstation in the web browser with the url `http://<ip-of-your-diskstation>:8092`. It will show an empty kiwix page.

3. **Download a zim file** to the shared folder<br/>
   Download content from kiwix wiki page with [Content in all languages](https://wiki.kiwix.org/wiki/Content_in_all_languages) in your prefered language.<br/>
For example download the gutenberg project in german and save the file `gutenberg_de_all_2021-10.zim` in the `kiwix-share` folder.<br/>
You can use the direct download or download with bittorrent protocol.

4. **Add the ZIM File to the library**
   login into your diskstation with `ssh` and execute the following command:
   ```
   $ kiwix-manage /volume1/kiwix-share/library.xml add /volume1/kiwix-share/gutenberg_de_all_2021-10.zim
   ```

5. Open the Content on your kiwix page - refresh page of pos. 2 and navigate into Project Gutenberg.




