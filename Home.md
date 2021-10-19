AWS studying notes

# Aurora vs RDS

Reference:

* [1] https://aws.amazon.com/blogs/database/is-amazon-rds-for-postgresql-or-amazon-aurora-postgresql-a-better-choice-for-me/
* [2] https://www.lastweekinaws.com/blog/aurora-vs-rds-an-engineers-guide-to-choosing-a-database/
* [3] https://blog.thundra.io/aws-aurora-vs-rds
* [4] https://aws.amazon.com/rds/aurora/faqs/?nc1=h_ls

Some points to be noticed:

## Pricing

Scope for studying

* RDS: free tier

* Aurora: not free. Check: https://aws.amazon.com/rds/aurora/pricing/

![image](https://user-images.githubusercontent.com/37680968/137829208-e39dc25c-029b-458e-bcdb-e46d012897a2.png)

## Database Engine

![image](https://user-images.githubusercontent.com/37680968/137829527-af754099-bc08-4811-b0c8-58a764d4ef15.png)

* RDS: Support MySQL, MariaDB, PostgreSQL, Oracle, Microsoft SQL Server and can use new version of DB engine

![image](https://user-images.githubusercontent.com/37680968/137829771-83fe99e9-840b-4fca-ac1f-02b5a37d762a.png)

* Aurora: MySQL-Compatible and PostgreSQL-Compatible, and the version that compatible maybe low.

![image](https://user-images.githubusercontent.com/37680968/137829980-2b65ab94-068c-432a-87b5-fae341849fac.png)

Different in multi AZs solution, Scalability, Crash recovery, Failover, Storage, High availability and disaster recovery, Backup, Database instance classes, Additional features: refer to [1]

Conclusion from [1]

> Amazon RDS for PostgreSQL is ideal when you have a small-to-medium intense workload. It works best when you have limited concurrent connections to your database. If you’re moving from commercial database engines such as Oracle or Microsoft SQL Server, Aurora PostgreSQL is a better choice because it provides matching performance with a lower price.

Q&A for more information: [4]



