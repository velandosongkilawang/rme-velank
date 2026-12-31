<!doctype html>
<html lang="id">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Input Data Pasien</title>
  <style>
    :root {
      color-scheme: light;
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      color: #18322c;
      background: #f3f7f5;
    }

    * { box-sizing: border-box; }

    body {
      min-height: 100vh;
      margin: 0;
      padding: 48px 20px;
      background:
        radial-gradient(ellipse at 12% 0%, #e1f2e9 0, transparent 34rem),
        #f3f7f5;
    }

    main {
      width: min(100%, 760px);
      margin: 0 auto;
    }

    .eyebrow {
      margin: 0 0 8px;
      color: #18805b;
      font-size: .78rem;
      font-weight: 750;
      letter-spacing: .11em;
      text-transform: uppercase;
    }

    h1 {
      margin: 0;
      font-size: clamp(1.7rem, 5vw, 2.25rem);
      letter-spacing: -.04em;
    }

    .intro {
      margin: 10px 0 26px;
      color: #60716b;
      line-height: 1.6;
    }

    .card {
      padding: clamp(22px, 5vw, 36px);
      border: 1px solid #e2ebe6;
      border-radius: 18px;
      background: #fff;
      box-shadow: 0 18px 50px #173c2b0c;
    }

    .form-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 22px 18px;
    }

    .field { min-width: 0; }
    .field-full { grid-column: 1 / -1; }

    label {
      display: block;
      margin-bottom: 8px;
      font-size: .9rem;
      font-weight: 650;
    }

    .required { color: #c34444; }

    input, textarea {
      width: 100%;
      border: 1px solid #d6e1db;
      border-radius: 9px;
      background: #fff;
      color: inherit;
      font: inherit;
      outline: none;
      transition: border-color .15s, box-shadow .15s;
    }

    input { min-height: 46px; padding: 10px 12px; }
    textarea { min-height: 100px; padding: 12px; resize: vertical; }

    input:focus, textarea:focus {
      border-color: #18805b;
      box-shadow: 0 0 0 3px #18805b1c;
    }

    input[readonly] {
      background: #f2f6f3;
      color: #486158;
      cursor: default;
    }

    .hint {
      display: block;
      margin-top: 6px;
      color: #71817a;
      font-size: .78rem;
    }

    .actions {
      display: flex;
      justify-content: flex-end;
      gap: 12px;
      margin-top: 28px;
    }

    button {
      min-height: 44px;
      padding: 0 18px;
      border: 0;
      border-radius: 9px;
      font: inherit;
      font-weight: 700;
      cursor: pointer;
    }

    .secondary { background: #edf3ef; color: #375148; }
    .primary { background: #167653; color: #fff; }
    button:hover { filter: brightness(.96); }

    #status {
      min-height: 1.4em;
      margin: 16px 0 0;
      color: #167653;
      font-size: .9rem;
    }

    @media (max-width: 560px) {
      body { padding: 30px 16px; }
      .form-grid { grid-template-columns: 1fr; gap: 18px; }
      .field-full { grid-column: auto; }
      .actions { flex-direction: column-reverse; }
      button { width: 100%; }
    }
  </style>
</head>
<body>
  <main>
    <p class="eyebrow">Administrasi</p>
    <h1>Input Data Pasien</h1>
    <p class="intro">Lengkapi informasi pasien. Umur akan dihitung otomatis dari tanggal lahir.</p>

    <section class="card" aria-label="Formulir data pasien">
      <form id="patient-form">
        <div class="form-grid">
          <div class="field field-full">
            <label for="nama">Nama pasien <span class="required" aria-hidden="true">*</span></label>
            <input id="nama" name="nama" type="text" autocomplete="name" placeholder="Masukkan nama lengkap" required>
          </div>

          <div class="field">
            <label for="rekam-medis">No. rekam medis <span class="required" aria-hidden="true">*</span></label>
            <input id="rekam-medis" name="rekamMedis" type="text" placeholder="Contoh: RM-000123" required>
          </div>

          <div class="field">
            <label for="nik">NIK <span class="required" aria-hidden="true">*</span></label>
            <input id="nik" name="nik" type="text" inputmode="numeric" autocomplete="off"
                   pattern="[0-9]{16}" maxlength="16" placeholder="16 digit NIK"
                   aria-describedby="nik-hint" required>
            <small class="hint" id="nik-hint">Masukkan 16 digit angka.</small>
          </div>

          <div class="field field-full">
            <label for="alamat">Alamat <span class="required" aria-hidden="true">*</span></label>
            <textarea id="alamat" name="alamat" autocomplete="street-address"
                      placeholder="Masukkan alamat lengkap" required></textarea>
          </div>

          <div class="field">
            <label for="tanggal-lahir">Tanggal lahir <span class="required" aria-hidden="true">*</span></label>
            <input id="tanggal-lahir" name="tanggalLahir" type="date" autocomplete="bday" required>
          </div>

          <div class="field">
            <label for="umur">Umur</label>
            <input id="umur" name="umur" type="text" value="" placeholder="Dihitung otomatis"
                   aria-live="polite" readonly>
            <small class="hint">Dalam tahun, bulan, dan hari.</small>
          </div>
        </div>

        <div class="actions">
          <button class="secondary" type="reset">Reset</button>
          <button class="primary" type="submit">Simpan data</button>
        </div>
        <p id="status" role="status" aria-live="polite"></p>
      </form>
    </section>
  </main>

  <script>
    const form = document.querySelector("#patient-form");
    const birthDateInput = document.querySelector("#tanggal-lahir");
    const ageInput = document.querySelector("#umur");
    const status = document.querySelector("#status");

    function calculateAge(value) {
      if (!value) return "";

      const [year, month, day] = value.split("-").map(Number);
      const today = new Date();
      const birth = new Date(year, month - 1, day);
      if (birth > today) return "";

      let years = today.getFullYear() - year;
      let months = today.getMonth() + 1 - month;
      let days = today.getDate() - day;

      if (days < 0) {
        months -= 1;
        days += new Date(today.getFullYear(), today.getMonth(), 0).getDate();
      }
      if (months < 0) {
        years -= 1;
        months += 12;
      }

      return `${years} tahun, ${months} bulan, ${days} hari`;
    }

    const today = new Date();
    birthDateInput.max = [
      today.getFullYear(),
      String(today.getMonth() + 1).padStart(2, "0"),
      String(today.getDate()).padStart(2, "0")
    ].join("-");

    birthDateInput.addEventListener("input", () => {
      ageInput.value = calculateAge(birthDateInput.value);
    });

    form.addEventListener("reset", () => {
      status.textContent = "";
      requestAnimationFrame(() => { ageInput.value = ""; });
    });

    form.addEventListener("submit", (event) => {
      event.preventDefault();
      if (!form.reportValidity()) return;
      ageInput.value = calculateAge(birthDateInput.value);
      status.textContent = "Data pasien siap disimpan.";
    });
  </script>
</body>
</html>
