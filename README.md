# Survei-Kepuasaan-
Survei kepuasaan masyarakat umum terhadap kinerja layanan kementerian
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Survei Kepuasan Masyarakat - CCOE Kemendikdasmen</title>
<style>
  :root {
    --primary: #0d47a1;
    --secondary: #1565c0;
    --light-bg: #f4f7fc;
  }

  body {
    font-family: "Poppins", sans-serif;
    background: var(--light-bg);
    margin: 0;
    padding: 0;
  }

  header {
    background: var(--primary);
    color: white;
    text-align: center;
    padding: 25px 15px;
    box-shadow: 0 3px 8px rgba(0,0,0,0.2);
  }

  header h1 {
    margin: 0;
    font-size: 24px;
    letter-spacing: 1px;
  }

  header p {
    margin: 5px 0 0;
    font-size: 14px;
    opacity: 0.9;
  }

  main {
    max-width: 800px;
    margin: 30px auto;
    background: white;
    padding: 25px 30px;
    border-radius: 12px;
    box-shadow: 0 3px 10px rgba(0,0,0,0.1);
  }

  h2 {
    color: var(--primary);
    border-left: 5px solid var(--secondary);
    padding-left: 10px;
    font-size: 18px;
  }

  label {
    font-weight: 600;
    display: block;
    margin-top: 15px;
  }

  input, select, textarea {
    width: 100%;
    padding: 8px;
    border: 1px solid #ccc;
    border-radius: 6px;
    margin-top: 5px;
    font-size: 14px;
  }

  textarea {
    resize: vertical;
  }

  button {
    margin-top: 20px;
    background: var(--secondary);
    color: white;
    padding: 10px 20px;
    border: none;
    border-radius: 6px;
    cursor: pointer;
    font-size: 15px;
  }

  button:hover {
    background: #0c3f91;
  }

  table {
    width: 100%;
    border-collapse: collapse;
    margin-top: 25px;
    font-size: 14px;
    background: #fff;
    border-radius: 10px;
    overflow: hidden;
    box-shadow: 0 2px 10px rgba(0,0,0,0.1);
  }

  th, td {
    padding: 10px;
    border-bottom: 1px solid #eee;
  }

  th {
    background: var(--primary);
    color: white;
  }

  footer {
    text-align: center;
    font-size: 13px;
    color: #777;
    margin-top: 30px;
    padding: 15px;
  }

  #exportBtn {
    background: #4caf50;
  }

  #exportBtn:hover {
    background: #388e3c;
  }
</style>
</head>
<body>

<header>
  <h1>Survei Kepuasan Masyarakat</h1>
  <p>Center for Communication and Outreach Excellence (CCOE) – Kemendikdasmen</p>
</header>

<main>
  <h2>Formulir Survei</h2>
  <form id="surveyForm">
    <label>Kategori Responden:</label>
    <select id="kategori" required>
      <option value="">Pilih...</option>
      <option>Guru</option>
      <option>Siswa</option>
      <option>Orang Tua</option>
      <option>Masyarakat Umum</option>
    </select>

    <label>Wilayah / Unit Kerja:</label>
    <input type="text" id="wilayah" placeholder="Contoh: Dinas Pendidikan Provinsi Jawa Tengah" required>

    <label>1. Kualitas Pelayanan Informasi:</label>
    <select id="kualitas" required>
      <option value="">Pilih (1–5)</option>
      <option>1 - Sangat Tidak Puas</option>
      <option>2 - Tidak Puas</option>
      <option>3 - Cukup</option>
      <option>4 - Puas</option>
      <option>5 - Sangat Puas</option>
    </select>

    <label>2. Kecepatan Respon:</label>
    <select id="kecepatan" required>
      <option value="">Pilih (1–5)</option>
      <option>1 - Sangat Tidak Puas</option>
      <option>2 - Tidak Puas</option>
      <option>3 - Cukup</option>
      <option>4 - Puas</option>
      <option>5 - Sangat Puas</option>
    </select>

    <label>3. Keramahan Petugas:</label>
    <select id="keramahan" required>
      <option value="">Pilih (1–5)</option>
      <option>1 - Sangat Tidak Puas</option>
      <option>2 - Tidak Puas</option>
      <option>3 - Cukup</option>
      <option>4 - Puas</option>
      <option>5 - Sangat Puas</option>
    </select>

    <label>4. Kemudahan Akses Digital:</label>
    <select id="kemudahan" required>
      <option value="">Pilih (1–5)</option>
      <option>1 - Sangat Tidak Puas</option>
      <option>2 - Tidak Puas</option>
      <option>3 - Cukup</option>
      <option>4 - Puas</option>
      <option>5 - Sangat Puas</option>
    </select>

    <label>5. Transparansi dan Akuntabilitas:</label>
    <select id="transparansi" required>
      <option value="">Pilih (1–5)</option>
      <option>1 - Sangat Tidak Puas</option>
      <option>2 - Tidak Puas</option>
      <option>3 - Cukup</option>
      <option>4 - Puas</option>
      <option>5 - Sangat Puas</option>
    </select>

    <label>Komentar / Saran:</label>
    <textarea id="saran" rows="3" placeholder="Tuliskan masukan Anda..."></textarea>

    <button type="submit">Kirim Survei</button>
  </form>

  <h2>Data Terkumpul</h2>
  <table id="dataTable">
    <thead>
      <tr>
        <th>Kategori</th>
        <th>Wilayah</th>
        <th>Rata-rata Nilai</th>
        <th>Saran</th>
      </tr>
    </thead>
    <tbody></tbody>
  </table>

  <button id="exportBtn">Ekspor ke RTF</button>
</main>

<footer>
  © 2025 Center for Communication and Outreach Excellence (CCOE) – Kemendikdasmen
</footer>

<script>
  const form = document.getElementById("surveyForm");
  const tableBody = document.querySelector("#dataTable tbody");
  const exportBtn = document.getElementById("exportBtn");
  const results = [];

  form.addEventListener("submit", (e) => {
    e.preventDefault();
    const data = {
      kategori: kategori.value,
      wilayah: wilayah.value,
      kualitas: parseInt(kualitas.value),
      kecepatan: parseInt(kecepatan.value),
      keramahan: parseInt(keramahan.value),
      kemudahan: parseInt(kemudahan.value),
      transparansi: parseInt(transparansi.value),
      saran: saran.value
    };

    const rata = ((data.kualitas + data.kecepatan + data.keramahan + data.kemudahan + data.transparansi) / 5).toFixed(2);
    results.push({...data, rata});

    const row = `<tr>
      <td>${data.kategori}</td>
      <td>${data.wilayah}</td>
      <td>${rata}</td>
      <td>${data.saran || "-"}</td>
    </tr>`;
    tableBody.insertAdjacentHTML("beforeend", row);
    form.reset();
  });

  exportBtn.addEventListener("click", () => {
    let rtf = `
{\\rtf1\\ansi
{\\b LAPORAN SURVEI KEPUASAN MASYARAKAT}\\line
Center for Communication and Outreach Excellence (CCOE) - Kemendikdasmen\\line\\line
`;

    results.forEach((r, i) => {
      rtf += `${i + 1}. ${r.kategori} (${r.wilayah})\\line
Nilai rata-rata: ${r.rata}\\line
Saran: ${r.saran || "-"}\\line\\line`;
    });

    rtf += "}";

    const blob = new Blob([rtf], { type: "application/rtf" });
    const url = URL.createObjectURL(blob);
    const a = document.createElement("a");
    a.href = url;
    a.download = "Laporan_Survei_CCOE.rtf";
    a.click();
  });
</script>

</body>
</html>
