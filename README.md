# vprsdweathercertification.github.io

<!doctype html>
<html>
<head>
  <meta charset="utf-8" />
  <title>Weather Certification Request</title>
  <meta name="viewport" content="width=device-width,initial-scale=1"/>
  <style>
    body { font-family: Arial, sans-serif; max-width: 820px; margin: 24px auto; padding: 0 16px; }
    label { display:block; margin-top:12px; font-weight:600; }
    input, select, textarea { width:100%; padding:8px; margin-top:6px; box-sizing:border-box; }
    .row { display:flex; gap:12px; }
    .col { flex:1; }
    button { margin-top:14px; padding:10px 16px; }
    .note { font-size:90%; color:#444; margin-top:6px; }
    .success { color: green; margin-top: 12px; }
    .error { color: red; margin-top: 12px; }
    .checkbox-row { display:flex; gap:8px; flex-wrap:wrap; margin-top:6px; }
  </style>
</head>
<body>
  <h1>Weather Certification Request</h1>
  <p id="intro">Loading form options...</p>

  <form id="requestForm" enctype="multipart/form-data">
    <h3>Company</h3>
    <label>COMPANY *</label>
    <input name="company" required />
    <label>COMPANY'S ADDRESS *</label>
    <input name="company_address" required />

    <h3>Personal Information</h3>
    <label>Name *</label>
    <input name="contact_name" required />
    <label>Position / Designation *</label>
    <input name="position" required />
    <label>Contact Number *</label>
    <input name="contact_number" required />

    <h3>Request Details</h3>
    <label>TITLE OF THE PROJECT *</label>
    <input name="title_of_project" required />
    <label>PURPOSE OF THE PROJECT</label>
    <input name="purpose" placeholder="Project time extension, Legal purposes, Insurance Claims, etc." />
    <label>Project time extension (optional)</label>
    <input name="project_time_extension" placeholder="e.g. 3 months" />

    <label>LOCATION OF PROJECT *</label>
    <input name="location" required />

    <label>Parameters *</label>
    <div id="parameters" class="checkbox-row"></div>

    <label>Periodicity *</label>
    <select name="periodicity" id="periodicity" required></select>

    <div class="row">
      <div class="col">
        <label>Start date of Data Requests: *</label>
        <input type="date" name="start_date" required />
      </div>
      <div class="col">
        <label>End date of Data Requests: *</label>
        <input type="date" name="end_date" required />
      </div>
    </div>

    <label>Preferred Pickup Location: *</label>
    <select name="pickup_location" id="pickup_location" required></select>
    <p class="note">Note: If your pickup location is not included in the choices, kindly return to the main selection. Link: <a id="vprsdLink" href="#" target="_blank">VPRSD SYNOP STATIONS</a></p>

    <h3>LETTER REQUEST</h3>
    <p class="note">Letter must have company heading and signature. Supported file types: PDF, JPG, PNG, DOC, DOCX. Max 100 MB.</p>
    <label>Upload letter (one file) *</label>
    <input type="file" name="letter" id="letter" accept=".pdf,.png,.jpg,.jpeg,.doc,.docx,application/msword,application/vnd.openxmlformats-officedocument.wordprocessingml.document" required />

    <button type="submit">Submit Request</button>
  </form>

  <div id="result"></div>

  <script>
    async function loadData() {
      try {
        const res = await fetch('/api/data');
        const json = await res.json();
        document.getElementById('intro').textContent = json.message || 'Fill the form below';
        document.getElementById('vprsdLink').href = json.vprsd_synop_link || '#';

        // populate parameters checkboxes
        const paramsDiv = document.getElementById('parameters');
        paramsDiv.innerHTML = '';
        (json.parameters || []).forEach(p => {
          const id = 'param_' + p.id;
          const wrapper = document.createElement('label');
          wrapper.style.fontWeight = 'normal';
          wrapper.innerHTML = `<input type="checkbox" name="parameters" value="${p.label}" id="${id}" /> ${p.label}`;
          paramsDiv.appendChild(wrapper);
        });

        // populate periodicity select
        const perSel = document.getElementById('periodicity');
        perSel.innerHTML = '';
        (json.periodicities || []).forEach(p => {
          const opt = document.createElement('option');
          opt.value = p;
          opt.textContent = p;
          perSel.appendChild(opt);
        });

        // pickup locations
        const pickSel = document.getElementById('pickup_location');
        pickSel.innerHTML = '';
        (json.pickupLocations || []).forEach(loc => {
          const opt = document.createElement('option');
          opt.value = loc;
          opt.textContent = loc;
          pickSel.appendChild(opt);
        });
      } catch (err) {
        document.getElementById('intro').textContent = 'Could not load form options';
        console.error(err);
      }
    }

    document.getElementById('requestForm').addEventListener('submit', async (e) => {
      e.preventDefault();
      const form = e.target;
      const fd = new FormData();

      // text fields
      const fields = [
        'company','company_address','contact_name','position','contact_number',
        'title_of_project','purpose','project_time_extension','location',
        'periodicity','start_date','end_date','pickup_location'
      ];
      fields.forEach(k => {
        const el = form[k];
        if (el) fd.append(k, el.value || '');
      });

      // parameters (checkboxes) -> append as repeated fields
      const paramEls = document.querySelectorAll('input[name="parameters"]:checked');
      if (paramEls.length === 0) {
        document.getElementById('result').innerHTML = '<div class="error">Please select at least one parameter.</div>';
        return;
      }
      paramEls.forEach(p => fd.append('parameters', p.value));

      // file
      const fileEl = document.getElementById('letter');
      if (!fileEl.files || fileEl.files.length === 0) {
        document.getElementById('result').innerHTML = '<div class="error">Please upload the required letter file.</div>';
        return;
      }
      fd.append('letter', fileEl.files[0]);

      document.getElementById('result').textContent = 'Submitting...';

      try {
        const res = await fetch('/api/submit', {
          method: 'POST',
          body: fd
        });
        const json = await res.json();
        if (res.ok) {
          document.getElementById('result').innerHTML = '<div class="success">Saved! ID: ' + json.id + '</div>';
          form.reset();
        } else {
          document.getElementById('result').innerHTML = '<div class="error">Error: ' + (json.error || 'unknown') + '</div>';
        }
      } catch (err) {
        document.getElementById('result').innerHTML = '<div class="error">Network error</div>';
        console.error(err);
      }
    });

    loadData();
  </script>
</body>
</html>
