# The Git Blog

A modern, responsive blog for Git fundamentals. Created for educational purposes to demonstrate On branch main
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   index.html
	modified:   style.css

no changes added to commit (use "git add" and/or "git commit -a"), commit 920ec7e649090dddb76cbdb1c8aef6ee077f6dd1
Author: Octavio Lara <octavioasapchi@gmail.com>
Date:   Fri Feb 27 17:40:06 2026 -0300

    feat: add definitions section with modern glossary layout

commit d8b068d55d2c1824f91f71e78e143f17e6c008dc
Author: Octavio Lara <octavioasapchi@gmail.com>
Date:   Fri Feb 27 17:39:59 2026 -0300

    feat: add Git's history and creator section

commit fab9f8c436fd4f15d6e534b438cd03c2c3bb7420
Author: Octavio Lara <octavioasapchi@gmail.com>
Date:   Fri Feb 27 17:39:51 2026 -0300

    feat: initial commit with modern layout and introduction, and diff --git a/index.html b/index.html
index 80105f7..18f2114 100644
--- a/index.html
+++ b/index.html
@@ -34,4 +34,10 @@
                 <dt class='definitions__term'>Staging Area</dt>
                 <dd class='definitions__description'>The space where you gather changes before committing them. It acts as a draft area for your next save point.</dd>
             </dl>
-        </section>
\ No newline at end of file
+        </section></div>
+    </main>
+    <footer class='footer'>
+        <p class='footer__copy'>&copy; 2026 The Git Blog. All rights reserved.</p>
+    </footer>
+</body>
+</html>
\ No newline at end of file
diff --git a/style.css b/style.css
index 750235b..2cd219d 100644
--- a/style.css
+++ b/style.css
@@ -78,4 +78,11 @@
     color: #666;
     border-bottom: 1px solid #eee;
     padding-bottom: 15px;
+}
+
+.footer {
+    text-align: center;
+    padding: 40px 20px;
+    color: #999;
+    font-size: 0.875rem;
 }
\ No newline at end of file.

## Features
- BEM-compliant CSS naming convention.
- Responsive design for mobile and desktop.
- Clean and semantic HTML structure.
- Interactive Git terminology glossary.

## Usage
Download the project as a ZIP file to practice version control commands.