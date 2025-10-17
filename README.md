
# -2400030865-SkillInsemExam1
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Sortable Employee Table</title>
  <style>
    body {
      font-family: Arial, Helvetica, sans-serif;
      background: #f7f9fb;
      padding: 32px;
      display: flex;
      justify-content: center;
    }
    .container {
      width: 820px;
      background: #ffffff;
      border-radius: 8px;
      box-shadow: 0 6px 18px rgba(20, 30, 40, 0.06);
      padding: 18px;
    }
    h1 {
      text-align: center;
      margin: 6px 0 16px;
      font-size: 20px;
    }
    table {
      width: 100%;
      border-collapse: collapse;
      table-layout: fixed;
      font-size: 14px;
    }
    thead th {
      background: #eef2f6;
      padding: 10px;
      border: 1px solid #d6dbe0;
      text-align: left;
      user-select: none;
      cursor: pointer;
      position: relative;
    }
    thead th .sort-ind {
      margin-left: 8px;
      font-size: 12px;
      color: #333;
    }
    tbody td {
      padding: 10px;
      border: 1px solid #eef2f6;
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
    }
    tbody tr:nth-child(even) {
      background: #fafbfc;
    }
    tbody tr:hover {
      background: #e8f3ff;
    }
    @media (max-width: 640px) {
      .container { width: 100%; padding: 12px; }
      thead th, tbody td { padding: 8px; font-size: 13px; }
    }
  </style>
</head>
<body>
  <div class="container">
    <h1>Employee Table</h1>
    <table id="employeeTable">
      <thead>
        <tr>
          <th data-key="name">Name <span class="sort-ind"></span></th>
          <th data-key="department">Department <span class="sort-ind"></span></th>
          <th data-key="salary">Salary <span class="sort-ind"></span></th>
        </tr>
      </thead>
      <tbody id="tableBody"></tbody>
    </table>
  </div>

  <script>
    const initialEmployees = [
      { name: "Alice", department: "HR", salary: 45000 },
      { name: "Bob", department: "Engineering", salary: 70000 },
      { name: "Charlie", department: "Finance", salary: 55000 },
      { name: "David", department: "Marketing", salary: 50000 },
      { name: "Eve", department: "Engineering", salary: 72000 }
    ];
    let employees = [...initialEmployees];
    let sortConfig = { key: null, direction: "asc" };
    const tableBody = document.getElementById("tableBody");
    const headerCells = document.querySelectorAll("thead th");

    function renderTable() {
      tableBody.innerHTML = employees
        .map(emp => `
          <tr>
            <td>${escapeHtml(emp.name)}</td>
            <td>${escapeHtml(emp.department)}</td>
            <td>${emp.salary}</td>
          </tr>
        `)
        .join("");
      headerCells.forEach(th => {
        const key = th.dataset.key;
        const ind = th.querySelector(".sort-ind");
        if (sortConfig.key === key) {
          ind.textContent = sortConfig.direction === "asc" ? "▲" : "▼";
        } else {
          ind.textContent = "";
        }
      });
    }

    function sortBy(key) {
      let direction = "asc";
      if (sortConfig.key === key) {
        direction = sortConfig.direction === "asc" ? "desc" : "asc";
      }
      employees = [...employees].sort((a, b) => {
        const va = a[key], vb = b[key];
        if (typeof va === "string" && typeof vb === "string") {
          const sa = va.toLowerCase(), sb = vb.toLowerCase();
          if (sa < sb) return direction === "asc" ? -1 : 1;
          if (sa > sb) return direction === "asc" ? 1 : -1;
          return 0;
        }
        return direction === "asc" ? va - vb : vb - va;
      });
      sortConfig = { key, direction };
      renderTable();
    }

    headerCells.forEach(th => {
      th.addEventListener("click", () => sortBy(th.dataset.key));
    });

    function escapeHtml(text) {
      return String(text)
        .replaceAll("&", "&amp;")
        .replaceAll("<", "&lt;")
        .replaceAll(">", "&gt;")
        .replaceAll('"', "&quot;")
        .replaceAll("'", "&#039;");
    }

    renderTable();
  </script>
</body>
</html>
