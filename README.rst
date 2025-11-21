=========================
Books Catalog (List View)
=========================

This page is a structured index of all books in ``books/files`` (and optionally
``books/tatter``), designed for quick scanning and simple text search.

You can search this page with ``Ctrl+F`` using:

- book title or author name
- category tags (e.g. ``[mlops]``, ``[nlp]``, ``[statistics]``)
- status keywords (e.g. ``[unread]``, ``[in-progress]``, ``[finished]``)

-------------
Column Legend
-------------

- **SNo.**: Serial number (1, 2, 3, …)
- **Book Name**: Exact human-readable book title
- **Published date**: Official publication date, or ``-`` if unknown (e.g. ``2021-05-01``)
- **Edition**: Edition string (e.g. ``1st``, ``2nd``, ``3rd``, or ``-``)
- **Author Names**: List of authors (bullets inside the cell)
- **Publisher**: Publisher name, or ``-``
- **Useful Links**: Git repositories, official sites, digital links, etc.
- **Table of Content / Index**: Link or note to where you store ToC/Index (or ``-``)
- **Category**: Tags like ``[mlops] [nlp] [statistics]``
- **Is Physical Copy Available / Offline available**:
  - e.g. ``Yes (physical)``, ``Yes (Kindle)``, ``No``
- **Read Status**:
  - e.g. ``[unread]``, ``[in-progress]``, ``[finished]``
- **Book Feedback**:
  - Your short notes on content, interest, style, etc.
- **Book review by AI**:
  - AI’s assessment of quality and importance for AI/ML/data/architecture careers

-------------------------
Books with [unread] Status
-------------------------

.. list-table::
   :header-rows: 1
   :widths: 4 18 10 6 16 10 16 12 10 10 8 18 18

   * - SNo.
     - Book Name
     - Published date
     - Edition
     - Author Names
     - Publisher
     - Useful Links
     - Table of Content / Index
     - Category
     - Is Physical Copy Available / Offline available
     - Read Status
     - Book Feedback
     - Book review by AI

   * - 1
     - Practical MLOps – Operationalizing Machine Learning Models
     - -
     - 1st
     - 

       - Noah Gift
       - Alfredo Deza

     - O'Reilly (assumed)
     - 

       - `Official site (if any) <https://example.com/practical-mlops>`_
       - `GitHub examples (if any) <https://github.com/example/practical-mlops>`_

     - -
     - [mlops] [deployment] [ml-engineering]
     - No
     - [unread]
     - High-priority MLOps book focusing on production workflows and tooling.
     - Strong practical reference for ML engineers; very relevant if you want to
       ship and maintain models in production.

   * - 2
     - TEMPLATE – Copy this row and edit fields
     - -
     - -
     - 

       - Author 1
       - Author 2

     - -
     - 

       - `Link label <https://example.com>`_

     - -
     - [tag1] [tag2]
     - No
     - [unread]
     - Short 1–2 sentence personal feedback here.
     - 1–2 sentence AI review on content quality and relevance for AI/ML/data careers.

------------------------------
Books with [in-progress] Status
------------------------------

.. list-table::
   :header-rows: 1
   :widths: 4 18 10 6 16 10 16 12 10 10 8 18 18

   * - SNo.
     - Book Name
     - Published date
     - Edition
     - Author Names
     - Publisher
     - Useful Links
     - Table of Content / Index
     - Category
     - Is Physical Copy Available / Offline available
     - Read Status
     - Book Feedback
     - Book review by AI

   * - 1
     - TEMPLATE – Copy this row and edit fields
     - -
     - -
     - 

       - Author 1
       - Author 2

     - -
     - 

       - `Link label <https://example.com>`_

     - -
     - [tag1] [tag2]
     - No
     - [in-progress]
     - Short 1–2 sentence personal feedback here.
     - 1–2 sentence AI review on content quality and relevance for AI/ML/data careers.

-------------------------
Books with [finished] Status
-------------------------

.. list-table::
   :header-rows: 1
   :widths: 4 18 10 6 16 10 16 12 10 10 8 18 18

   * - SNo.
     - Book Name
     - Published date
     - Edition
     - Author Names
     - Publisher
     - Useful Links
     - Table of Content / Index
     - Category
     - Is Physical Copy Available / Offline available
     - Read Status
     - Book Feedback
     - Book review by AI

   * - 1
     - TEMPLATE – Copy this row and edit fields
     - -
     - -
     - 

       - Author 1
       - Author 2

     - -
     - 

       - `Link label <https://example.com>`_

     - -
     - [tag1] [tag2]
     - Yes (physical)
     - [finished]
     - Short 1–2 sentence personal feedback here.
     - 1–2 sentence AI review on content quality and relevance for AI/ML/data careers.

-----------------------
How to Maintain This Page
-----------------------

- When you add a new book file to ``books/files``:

  1. Ensure the PDF is properly named (e.g. ``YYYYMM-<edition>-<book-name>.pdf``).
  2. Decide its current read status: ``[unread]``, ``[in-progress]``, or ``[finished]``.
  3. Add a new row to the corresponding list-table above by copying the TEMPLATE row.
  4. Fill in the metadata you know; leave ``-`` where you don't.
  5. Update **Read Status**, **Book Feedback**, and **Book review by AI** over time.

- Periodically:

  - Move rows between the three tables as your read status changes.
  - Update statuses from ``[unread]`` → ``[in-progress]`` → ``[finished]``.
  - Refine categories and feedback as you read more.

# books
a collection of purchased books in (digital) format for myself, for digital notes making
