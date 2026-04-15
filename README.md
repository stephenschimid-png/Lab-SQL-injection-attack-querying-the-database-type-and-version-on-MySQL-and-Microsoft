# Lab: SQL Injection Attack – Querying the Database Type and Version (MySQL & Microsoft SQL Server)

## Lab Overview

This lab demonstrates a UNION-based SQL injection vulnerability in a product category filter. The objective was to determine the database type and retrieve the database version string.

The application failed to properly sanitize user input in the `category` parameter, allowing SQL query manipulation.

---

## Objective

Identify the database type and retrieve the database version string using a UNION-based SQL injection attack.

---

## Step 1: Identify the Injection Point

The vulnerable parameter:

```
/filter?category=Gifts
```

Testing with a single quote:

```
'
```

Result:

* The application returned a server error.
* This confirmed that the input was being interpreted inside a SQL query.

---

## Step 2: Determine the Number of Columns

To perform a UNION attack, the number of columns in the original query must match the injected query.

Payloads used:

```
' ORDER BY 1-- -
' ORDER BY 2-- -
' ORDER BY 3-- -
```

Observations:

* `ORDER BY 1` → Successful
* `ORDER BY 2` → Successful
* `ORDER BY 3` → Generated an error

Conclusion:

The original query contains **2 columns**.

---

## Step 3: Test UNION Injection

Since the query has 2 columns, the UNION statement must also return 2 columns.

Test payload:

```
' UNION SELECT NULL,NULL-- -
```

Result:

* No error occurred.
* UNION injection confirmed.

---

## Step 4: Identify Database Type and Version

Both MySQL and Microsoft SQL Server support the `@@version` variable, which returns the database version string.

Final exploit payload:

```
' UNION SELECT @@version, NULL-- -
```

Explanation:

* `@@version` retrieves the database version.
* `NULL` is used to match the second column.
* The column count matches the original query (2 columns).
* The comment sequence (`-- -`) prevents the rest of the original query from executing.

Result:

The database version string was successfully displayed in the application response, confirming the database type and version.

---

## Key Concepts Learned

* Identifying SQL injection through error-based testing
* Determining column count using ORDER BY
* Matching column count for UNION-based injection
* Using NULL to prevent datatype mismatch
* Extracting database version information using @@version
* Understanding cross-database differences (Oracle vs MySQL/MSSQL)

---

## Screenshot Evidence

Below is the captured evidence showing successful retrieval of the database version string:

![Database Version Output](Screenshot_2026-04-14_09-18-57.png)

---

## Conclusion

This lab demonstrated how improper input validation allows attackers to manipulate backend SQL queries using UNION-based injection techniques. By identifying the correct number of columns and leveraging built-in database variables such as `@@version`, sensitive system-level information can be extracted.

This highlights the importance of:

* Parameterized queries (Prepared Statements)
* Proper input validation
* Principle of least privilege
* Secure database configuration

---
