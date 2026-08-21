# coding
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Big Number Engine</title>
  <style>
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      margin: 0;
      padding: 16px;
      background: #f8f9fa;
      color: #212529;
    }
    .card {
      background: white;
      padding: 20px;
      border-radius: 8px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.1);
      max-width: 800px;
      margin: 0 auto;
    }
    h2 { margin-top: 0; color: #0d6efd; font-size: 1.3rem; }
    .input-group { margin-bottom: 15px; }
    label { display: block; font-weight: 600; margin-bottom: 5px; font-size: 0.9rem; }
    input[type="number"] {
      width: 100%;
      padding: 8px 12px;
      box-sizing: border-box;
      border: 1px solid #ced4da;
      border-radius: 4px;
      font-size: 1rem;
    }
    .actions { display: flex; gap: 10px; margin-top: 15px; }
    button {
      flex: 1;
      padding: 10px;
      border: none;
      border-radius: 4px;
      background: #0d6efd;
      color: white;
      font-weight: 600;
      cursor: pointer;
    }
    button:hover { background: #0b5ed7; }
    button:disabled { background: #6c757d; cursor: not-allowed; }
    .stats {
      margin-top: 15px;
      padding: 10px;
      background: #e9ecef;
      border-radius: 4px;
      font-size: 0.85rem;
      font-weight: 600;
    }
    #output {
      margin-top: 15px;
      width: 100%;
      height: 180px;
      font-family: monospace;
      font-size: 0.8rem;
      padding: 10px;
      box-sizing: border-box;
      border: 1px solid #ced4da;
      border-radius: 4px;
      background: #212529;
      color: #00ff66;
      resize: vertical;
      white-space: pre-wrap;
      word-break: break-all;
    }
  </style>
</head>
<body>

<div class="card">
  <h2>Mersenne Number & Power Generator (BigInt)</h2>
  
  <div class="input-group">
    <label for="exponent">Exponent (p) for 2<sup>p</sup> - 1:</label>
    <input type="number" id="exponent" value="44497" min="1" max="500000">
  </div>

  <div class="actions">
    <button id="calcBtn" onclick="runCalculation()">Compute 2<sup>p</sup> - 1</button>
    <button id="downloadBtn" onclick="downloadResult()" style="background:#198754; display:none;">Download .txt</button>
  </div>

  <div id="stats" class="stats" style="display:none;"></div>
  <textarea id="output" placeholder="Results will appear here..." readonly></textarea>
</div>

<script>
  let lastComputedResult = "";

  function runCalculation() {
    const p = parseInt(document.getElementById('exponent').value);
    const calcBtn = document.getElementById('calcBtn');
    const downloadBtn = document.getElementById('downloadBtn');
    const statsDiv = document.getElementById('stats');
    const output = document.getElementById('output');

    if (isNaN(p) || p < 1) {
      alert("Please enter a valid exponent.");
      return;
    }

    calcBtn.disabled = true;
    calcBtn.innerText = "Calculating in Worker Thread...";
    statsDiv.style.display = "block";
    statsDiv.innerText = "Computing BigInt powers...";
    output.value = "";
    downloadBtn.style.display = "none";

    // Create a Web Worker inline so the Google Sites iframe stays 100% responsive
    const workerCode = `
      self.onmessage = function(e) {
        const p = e.data;
        const start = performance.now();
        
        // Fast BigInt Exponentiation: (1n << BigInt(p)) - 1n
        const val = (1n << BigInt(p)) - 1n;
        const str = val.toString();
        
        const end = performance.now();
        self.postMessage({
          resultStr: str,
          digits: str.length,
          timeMs: (end - start).toFixed(2)
        });
      };
    `;

    const blob = new Blob([workerCode], { type: 'application/javascript' });
    const worker = new Worker(URL.createObjectURL(blob));

    worker.postMessage(p);

    worker.onmessage = function(e) {
      const { resultStr, digits, timeMs } = e.data;
      lastComputedResult = resultStr;

      statsDiv.innerHTML = `Calculation Complete! | Digits: <b>${digits.toLocaleString()}</b> | Execution Time: <b>${timeMs} ms</b>`;
      
      // Preview first and last 500 characters if text is massive to prevent UI lag
      if (digits > 10000) {
        const head = resultStr.substring(0, 500);
        const tail = resultStr.substring(digits - 500);
        output.value = `[Showing first and last 500 digits of ${digits.toLocaleString()} digits. Use 'Download .txt' for full number]\n\n` + head + "\n\n... [TRUNCATED] ...\n\n" + tail;
      } else {
        output.value = resultStr;
      }

      downloadBtn.style.display = "inline-block";
      calcBtn.disabled = false;
      calcBtn.innerText = "Compute 2p - 1";
      worker.terminate();
    };
  }

  function downloadResult() {
    if (!lastComputedResult) return;
    const blob = new Blob([lastComputedResult], { type: 'text/plain' });
    const a = document.createElement('a');
    a.href = URL.createObjectURL(blob);
    a.download = `Mersenne_Number_2_pow_${document.getElementById('exponent').value}.txt`;
    a.click();
  }
</script>

</body>
</html>
