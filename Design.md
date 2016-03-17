### Motivating Features:
 - Track the books you've read.
 - Track the books you want to read.
 - Track the books you own.
 - Write about the books you've read.

### Design Outline:
 - Books are files in a `/books` directory.
 - Books are categorized by creating a symlink in the `/<category-name>` directory to the `/books/<bookname>` file.
 - Book definition files tell us:
   - Title
   - Author(s)
   - Page(s)
   - Series
   - Publisher
   - Editor
   - Publication Year
   - Cover Image
   - Review(s)

Alternatively, offload as much of that to a third-party API. Sounds finicky.
