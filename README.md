<div align="center">
  <img src="./assets/header.svg" width="100%" alt="Aman Panchal — Data Engineer | Databricks, PySpark, Cloud &amp; DWH" />
</div>

<br />

<div align="center">
  <a href="https://www.linkedin.com/in/amanpanchal83">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:panchalaman@hotmail.com">
    <img src="https://img.shields.io/badge/Email-Say_Hello-FF3621?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <a href="https://www.virsic.com">
    <img src="https://img.shields.io/badge/Portfolio-Virsic.com-161b22?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" />
  </a>
  <img src="https://komarev.com/ghpvc/?username=panchalaman&color=FF3621&style=for-the-badge&label=Profile+Views" alt="Profile Views" />
</div>

<br />

<table>
  <tr>
    <td width="52%" valign="top">
      <h3>About Me</h3>
      <p>
        I studied <strong>Data Science, AI &amp; Digital Business (B.Sc., GISMA)</strong> and moved into Data Engineering for a simple reason: good models and dashboards fail when the data underneath is late, duplicated, or undocumented.
      </p>
      <p>
        I work on the layer that makes analytics and AI usable — ingesting messy raw files (including Python lists stuffed inside CSV columns), enforcing quality checks, and modelling clean Lakehouse and DWH tables in <strong>Databricks, Snowflake, and PostgreSQL</strong>.
      </p>
      <p>
        Before going full-time into engineering, I led operations shifts at BER Airport and advised clients in insurance &amp; finance. That taught me to ask what the business actually needs before writing the first query.
      </p>
    </td>
    <td width="48%" valign="top">
      <h3>What I'm Looking For &amp; How I Help</h3>
      <ul>
        <li><strong>Target Roles:</strong> Data Engineer, Analytics Engineer, DWH / BI Developer</li>
        <li><strong>Location:</strong> Berlin, Germany — open to hybrid, remote, or relocation across Germany</li>
        <li><strong>Languages:</strong> English (fluent), German (B2)</li>
      </ul>
      <p><strong>Where I add value from day one:</strong></p>
      <ul>
        <li>Build and stabilize Bronze -&gt; Silver -&gt; Gold pipelines in <strong>Databricks, PySpark, SQL, and dbt</strong></li>
        <li>Catch schema drift, duplicate timestamps, and null traps before they reach stakeholders</li>
        <li>Translate business questions into clear star schemas and <strong>Power BI</strong> models</li>
        <li>Document logic cleanly so anyone on the team can debug or extend it</li>
      </ul>
    </td>
  </tr>
</table>

---

## Where I Come Into Play

<div align="center">
  <img src="./assets/pipeline-flow.svg" width="100%" alt="Production Data Pipeline and Data Modelling Animation" />
</div>

<br />

## How I Work With Teams

<div align="center">
  <img src="./assets/team-bridge.svg" width="100%" alt="Cross-Functional Team Collaboration Animation" />
</div>

---

## Featured Projects

Every repository below contains runnable code, tested SQL/Python, and a README explaining why each architectural decision was made.

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/panchalaman/crm-lakehouse-databricks">CRM &amp; ERP Lakehouse on Databricks</a></h4>
      <p>
        Took messy, real-world-style CRM and ERP extracts (<strong>$29.4M in sales, 27.6K orders</strong>) and built an automated, governed, and AI-ready BI Lakehouse using Medallion architecture on Databricks.
      </p>
      <p><code>Databricks</code> <code>PySpark</code> <code>Delta Lake</code> <code>Unity Catalog</code> <code>SQL</code></p>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/panchalaman/snowflake-portfolio">Snowflake Advanced DE Portfolio</a></h4>
      <p>
        Six-module reference platform covering real-time streaming (Snowpipe, Streams, Serverless Tasks), declarative Dynamic Tables, tag-based masking &amp; row access policies, Snowpark Python, secure data sharing, FinOps monitoring, and GitHub Actions CI/CD.
      </p>
      <p><code>Snowflake</code> <code>Snowpark</code> <code>SQL</code> <code>RBAC</code> <code>GitHub Actions</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/panchalaman/Data-Engineering-Journey/tree/main/Projects/ecom-analytics">E-Commerce Analytics (Olist 100k+ Orders)</a></h4>
      <p>
        Local-first batch pipeline joining 9 raw CSV sources in PySpark, loading into partitioned PostgreSQL, transforming through 10 dbt models, orchestrated with Airflow DAGs, and surfaced in a Streamlit app.
      </p>
      <p><code>PySpark</code> <code>PostgreSQL</code> <code>dbt</code> <code>Airflow</code> <code>Docker</code></p>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/panchalaman/Data-Engineering-Journey/tree/main/Data-Engineering/SQL_COURSE/Projects/2_WH_Mart_Build">Data Warehouse &amp; Mart Build</a></h4>
      <p>
        Extracts raw files from cloud storage into a dimensional star schema and 4 business data marts using idempotent <code>MERGE</code> upserts, bridge tables, and strict layer contracts.
      </p>
      <p><code>SQL</code> <code>Star Schema</code> <code>MERGE Upserts</code> <code>GCS</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/panchalaman/Data-Engineering-Journey/tree/main/Data-Engineering/SQL_COURSE/Projects/3_Flat_to_WH_Build">Messy CSV to Normalized Star Schema</a></h4>
      <p>
        Self-directed parsing project that unpacks semi-structured Python list strings embedded inside raw CSV columns into surrogate-keyed dimension and bridge tables with foreign-key enforcement.
      </p>
      <p><code>SQL</code> <code>DuckDB</code> <code>String Parsing</code> <code>Data Modelling</code></p>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/panchalaman/RosterAI">RosterAI (B.Sc. Thesis — Grade 1.0)</a></h4>
      <p>
        Automated shift-rostering engine built from real hospitality operations experience. Combines Google OR-Tools CP-SAT constraint programming with Python to enforce German labor law rules automatically.
      </p>
      <p><code>Python</code> <code>OR-Tools CP-SAT</code> <code>Rule Engine</code> <code>Automation</code></p>
    </td>
  </tr>
</table>

---

## Core Tech Stack

<div align="center">
  <img src="https://skillicons.dev/icons?i=python,postgres,azure,aws,docker,linux,git,github,bash,vscode" alt="Core Engineering Icons" />
</div>

<br />

<div align="center">
  <img src="https://img.shields.io/badge/Databricks-FF3621?style=for-the-badge&logo=databricks&logoColor=white" alt="Databricks" />
  <img src="https://img.shields.io/badge/PySpark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white" alt="PySpark" />
  <img src="https://img.shields.io/badge/Snowflake-29B5E8?style=for-the-badge&logo=snowflake&logoColor=white" alt="Snowflake" />
  <img src="https://img.shields.io/badge/dbt-FF694B?style=for-the-badge&logo=dbt&logoColor=white" alt="dbt" />
  <img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white" alt="SQL" />
  <img src="https://img.shields.io/badge/Azure_Data_Factory-0078D4?style=for-the-badge" alt="Azure Data Factory" />
  <img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge" alt="AWS" />
  <img src="https://img.shields.io/badge/Apache_Airflow-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white" alt="Apache Airflow" />
  <img src="https://img.shields.io/badge/DuckDB-FFF000?style=for-the-badge&logo=duckdb&logoColor=black" alt="DuckDB" />
  <img src="https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logoColor=black" alt="Power BI" />
</div>

<br />

<details>
  <summary><strong>More Repositories, Notes &amp; Learning Guides</strong> (click to expand)</summary>
  <br />
  <table>
    <tr>
      <th>Repository / Guide</th>
      <th>What's Inside</th>
    </tr>
    <tr>
      <td><a href="https://github.com/panchalaman/databricks-medallion-prod">Databricks Medallion Architecture Notes</a></td>
      <td>Hands-on Databricks engineering notebooks and documentation covering Bronze -&gt; Silver -&gt; Gold production patterns.</td>
    </tr>
    <tr>
      <td><a href="https://github.com/panchalaman/PII-Anonymization-System">PII Anonymization System</a></td>
      <td>Privacy-preserving text anonymization tool built for regulatory compliance and safe downstream data usage.</td>
    </tr>
    <tr>
      <td><a href="https://github.com/panchalaman/Data-Engineering-Journey/tree/main/advanced-data-engineering-snowflake">Snowflake Advanced DE Modules</a></td>
      <td>5 hands-on modules (APIs, Snowpipe, Streams &amp; Tasks CDC, Dynamic Tables, Snowpark, Native Apps) with architecture notes.</td>
    </tr>
    <tr>
      <td><a href="https://github.com/panchalaman/Data-Engineering-Journey/tree/main/Data-Engineering/SQL_COURSE/Lessons">SQL for Data Engineering</a></td>
      <td>15 runnable DuckDB lessons covering JOINs, window functions, CTEs, star schema design, ETL patterns, and query tuning.</td>
    </tr>
    <tr>
      <td><a href="https://github.com/panchalaman/Data-Engineering-Journey/tree/main/Learn%20Docker">Docker for Data Engineering</a></td>
      <td>15 lessons on containers, Compose, networking, volumes, Postgres, Airflow, and CI/CD with 3 mini-projects.</td>
    </tr>
    <tr>
      <td><a href="https://github.com/panchalaman/Data-Engineering-Journey/tree/main/Learn%20Linux">Linux &amp; Git Fundamentals</a></td>
      <td>Shell scripting, grep/awk/sed, pipes, permissions, and everyday Git workflows.</td>
    </tr>
  </table>
</details>

<details>
  <summary><strong>Education &amp; Certifications</strong> (click to expand)</summary>
  <br />
  <ul>
    <li><strong>B.Sc. in Data Science, AI &amp; Digital Business</strong> — GISMA University of Applied Sciences (Thesis grade: 1.0)</li>
    <li><strong>Snowflake Data Engineering Professional Certificate</strong> — Medallion design, Snowpipe, Streams/Tasks, Snowpark, RBAC &amp; FinOps</li>
    <li><strong>Google Project Management Professional Certificate</strong> — Agile delivery, stakeholder alignment &amp; scope control</li>
    <li><strong>In Progress:</strong> Microsoft Azure Data Certifications (DP-900 / Databricks Lakehouse tracks)</li>
  </ul>
</details>

---

## GitHub Activity

<div align="center">
  <img src="https://ghchart.rshah.org/FF3621/panchalaman" width="95%" alt="Aman Panchal GitHub Contribution Chart" />
</div>

<br />

<div align="center">
  <img src="https://streak-stats.demolab.com/?user=panchalaman&theme=github-dark-blue&hide_border=true&ring=FF3621&fire=FF3621&currStreakLabel=FF7A45" alt="GitHub Streak" />
</div>

---

## Let's Connect

If you're hiring for Data Engineering, Analytics Engineering, or DWH roles — or just want to talk Databricks, data modelling, or pipelines — feel free to reach out.

<div align="center">
  <a href="https://www.linkedin.com/in/amanpanchal83">
    <img src="https://img.shields.io/badge/LinkedIn-amanpanchal83-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:panchalaman@hotmail.com">
    <img src="https://img.shields.io/badge/Email-panchalaman@hotmail.com-FF3621?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <a href="https://www.virsic.com">
    <img src="https://img.shields.io/badge/Website-virsic.com-161b22?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website" />
  </a>
  <a href="https://www.planyourfinance.de">
    <img src="https://img.shields.io/badge/Side_Project-PlanYourFinance-10B981?style=for-the-badge&logo=googlechrome&logoColor=white" alt="PlanYourFinance" />
  </a>
</div>

<br />

<div align="center">
  <img src="./assets/footer.svg" width="100%" alt="Aman Panchal Footer" />
</div>