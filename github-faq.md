# Github FAQ

__Q1:__ How do I find rendered pages?

__A1:__ 
You can open the URL, navigate there from the settings or type the URL manually;
If your repository has URL `https://github.com/rubigdata/bigdata-blog-2021-NoxDecima/` your `index.md` rendered as `index.html` can be found at `https://rubigdata.github.io/bigdata-blog-2021-NoxDecima/`.

Settings screenshot (click on the little wheel icon to get there):

![Screenshot from chat](https://matrix-client.matrix.org/_matrix/media/r0/download/matrix.org/RJNoHevSlFhgcengLrgrGyzx)

---

__Q2:__ How do I link between pages on my rendered HTML blog?

__A2:__ 
Use `[anchor text](page.html)` to link to a page rendered from `page.md`. Use relative paths. Do not include `/docs/` (unless you modified the Github repo settings to use a branch).

---

__Q3:__ How do I show images on my rendered HTML blog?

__A3:__ 
Use `[anchor text](image.png)` just like linking to a page. Do not include `/docs/` (unless you modified the Github repo settings to use a branch). You put the image `image.png` in your docs folder.
For assignment 2 and later, you still put the image in your big-data-2021-name docs folder (do not link from other repositories since it is error prone).

---

__Q4:__ How do I know if rendering has completed?

__A4:__
After a commit has been pushed, you see the commit hash in the git UI:

![Not done screenshot](https://matrix-client.matrix.org/_matrix/media/r0/download/matrix.org/IztvSwpyHxMJCpwpLqgHBjyf?width=800&height=600)

When rendering by Jekyll has completed, you see a green checkmark in front of the commit hash:

![Done screenshot](https://matrix-client.matrix.org/_matrix/media/r0/thumbnail/matrix.org/dutCeGQvLHxPFNBCHhnhbRdt?width=800&height=600)

---

__Q5:__ How do I run Jekyll?

__A5:__
While you _can_ run Jekyll locally, this is not covered in the course, and not necessary either - Github pages runs Jekyll for you, and also puts the HTML files in the right place. See also FAQ __Q1__ above.

_Feel free to add Q&A pairs_