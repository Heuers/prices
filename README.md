# prices
Prices 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta http-equiv="refresh" content="300">
<title>LIVE PRICES</title>
<style>
  body {
    background: #ffffff;
    color: #000000;
    font-family: monospace;
    font-size: 15px;
    padding: 12px;
    margin: 0;
  }
  .row {
    padding: 3px 0;
    border-bottom: 1px solid #cccccc;
    word-break: break-all;
  }
  .label {
    font-weight: bold;
    color: #333333;
  }
  .val {
    color: #000000;
  }
  .up   { color: #007700; }
  .down { color: #cc0000; }
  .err  { color: #cc0000; font-style: italic; }
  h2 {
    font-size: 13px;
    margin: 10px 0 2px 0;
    background: #000000;
    color: #ffffff;
    padding: 3px 6px;
  }
  #status {
    font-size: 11px;
    color: #555555;
    margin-bottom: 8px;
  }
</style>
</head>
<body>

<div id="status">Loading prices... (auto-refreshes every 5 min)</div>

<h2>COMMODITIES</h2>
<div class="row"><span class="label">GOLD USD/oz: </span><span id="gold_usd" class="val">--</span></div>
<div class="row"><span class="label">GOLD GBP/oz: </span><span id="gold_gbp" class="val">--</span></div>
<div class="row"><span class="label">SILVER USD/oz: </span><span id="silver_usd" class="val">--</span></div>
<div class="row"><span class="label">SILVER GBP/oz: </span><span id="silver_gbp" class="val">--</span></div>
<div class="row"><span class="label">BRENT CRUDE USD/bbl: </span><span id="brent" class="val">--</span></div>

<h2>FOREX + RATES</h2>
<div class="row"><span class="label">GBP/USD: </span><span id="gbpusd" class="val">--</span></div>
<div class="row"><span class="label">US 10Y YIELD %: </span><span id="us10y" class="val">--</span></div>

<h2>MINING STOCKS (USD)</h2>
<div class="row"><span class="label">AEM (Agnico Eagle): </span><span id="AEM" class="val">--</span></div>
<div class="row"><span class="label">WPM (Wheaton PM): </span><span id="WPM" class="val">--</span></div>
<div class="row"><span class="label">NEM (Newmont): </span><span id="NEM" class="val">--</span></div>
<div class="row"><span class="label">GOLD (Barrick): </span><span id="GOLD" class="val">--</span></div>
<div class="row"><span class="label">PAAS (Pan American): </span><span id="PAAS" class="val">--</span></div>
<div class="row"><span class="label">OR (Osisko): </span><span id="OR" class="val">--</span></div>
<div class="row"><span class="label">ARIS (Aris Mining): </span><span id="ARIS" class="val">--</span></div>
<div class="row"><span class="label">EQX (Equinox): </span><span id="EQX" class="val">--</span></div>
<div class="row"><span class="label">UUUU (Energy Fuels): </span><span id="UUUU" class="val">--</span></div>
<div class="row"><span class="label">GMIN (G Mining): </span><span id="GMIN" class="val">--</span></div>
<div class="row"><span class="label">SNWGF (Snowline Gold): </span><span id="SNWGF" class="val">--</span></div>

<h2>LAST UPDATED</h2>
<div class="row"><span id="updated" class="val">--</span></div>

<script>
// ============================================================
// FREE DATA SOURCES — NO API KEY REQUIRED
// Uses Yahoo Finance JSON endpoint (public, no key needed)
// Uses open.er-api.com for forex (free, no key needed)
// ============================================================

var gbpusd = 1.27; // fallback rate

function n2(n){ return isNaN(n) ? "--" : Number(n).toFixed(2); }
function n3(n){ return isNaN(n) ? "--" : Number(n).toFixed(3); }

function setVal(id, text, cssClass){
  var el = document.getElementById(id);
  if(!el) return;
  el.textContent = text;
  if(cssClass) el.className = "val " + cssClass;
}

// ── Yahoo Finance quote (JSONP-style via query URL) ──────────
// Yahoo's public endpoint — no key required
function yahooQuote(symbol, callback){
  var url = "https://query1.finance.yahoo.com/v8/finance/chart/" +
            encodeURIComponent(symbol) +
            "?interval=1d&range=2d";
  fetch(url)
    .then(function(r){ return r.json(); })
    .then(function(d){
      try {
        var meta  = d.chart.result[0].meta;
        var price = meta.regularMarketPrice;
        var prev  = meta.previousClose || meta.chartPreviousClose;
        var chg   = prev ? ((price - prev) / prev) * 100 : null;
        callback(null, price, chg);
      } catch(e){ callback("parse error", null, null); }
    })
    .catch(function(e){ callback(e.toString(), null, null); });
}

// ── GBP/USD via open.er-api.com (free, no key) ───────────────
function fetchGBPUSD(done){
  fetch("https://open.er-api.com/v6/latest/GBP")
    .then(function(r){ return r.json(); })
    .then(function(d){
      if(d && d.rates && d.rates.USD){
        gbpusd = d.rates.USD;
        var pct = null;
        setVal("gbpusd", n3(gbpusd), null);
      }
      done();
    })
    .catch(function(){ done(); });
}

// ── Load all prices ───────────────────────────────────────────
function loadAll(){
  document.getElementById("status").textContent =
    "Refreshing prices...";

  // 1. GBP/USD first — needed for GBP conversions
  fetchGBPUSD(function(){

    // 2. Gold — Yahoo symbol GC=F (Gold Futures, close enough)
    yahooQuote("GC=F", function(err, price, chg){
      if(err || !price){
        setVal("gold_usd","fetch error","err");
        setVal("gold_gbp","--","err");
      } else {
        var cls = chg > 0 ? "up" : chg < 0 ? "down" : "";
        var arrow = chg > 0 ? "▲" : chg < 0 ? "▼" : "";
        setVal("gold_usd",
          "$" + n2(price) + " " + arrow + n2(chg) + "%", cls);
        setVal("gold_gbp",
          "£" + n2(price / gbpusd), cls);
      }
    });

    // 3. Silver — Yahoo symbol SI=F
    yahooQuote("SI=F", function(err, price, chg){
      if(err || !price){
        setVal("silver_usd","fetch error","err");
        setVal("silver_gbp","--","err");
      } else {
        var cls = chg > 0 ? "up" : chg < 0 ? "down" : "";
        var arrow = chg > 0 ? "▲" : chg < 0 ? "▼" : "";
        setVal("silver_usd",
          "$" + n2(price) + " " + arrow + n2(chg) + "%", cls);
        setVal("silver_gbp",
          "£" + n2(price / gbpusd), cls);
      }
    });

    // 4. Brent Crude — Yahoo symbol BZ=F
    yahooQuote("BZ=F", function(err, price, chg){
      if(err || !price){
        setVal("brent","fetch error","err");
      } else {
        var cls = chg > 0 ? "up" : chg < 0 ? "down" : "";
        var arrow = chg > 0 ? "▲" : chg < 0 ? "▼" : "";
        setVal("brent",
          "$" + n2(price) + " " + arrow + n2(chg) + "%", cls);
      }
    });

    // 5. US 10Y Yield — Yahoo symbol ^TNX
    yahooQuote("^TNX", function(err, price, chg){
      if(err || !price){
        setVal("us10y","fetch error","err");
      } else {
        var cls = chg > 0 ? "up" : chg < 0 ? "down" : "";
        var arrow = chg > 0 ? "▲" : chg < 0 ? "▼" : "";
        setVal("us10y",
          n3(price) + "% " + arrow + n2(chg) + "%", cls);
      }
    });

    // 6. Mining stocks
    var stocks = [
      "AEM","WPM","NEM","GOLD","PAAS","OR","ARIS",
      "EQX","UUUU","GMIN","SNWGF"
    ];

    stocks.forEach(function(sym){
      yahooQuote(sym, function(err, price, chg){
        if(err || !price){
          setVal(sym, "n/a", "err");
        } else {
          var cls = chg > 0 ? "up" : chg < 0 ? "down" : "";
          var arrow = chg > 0 ? "▲" : chg < 0 ? "▼" : "";
          setVal(sym,
            "$" + n2(price) + " " + arrow + n2(chg) + "%", cls);
        }
      });
    });

  }); // end fetchGBPUSD

  // Update timestamp
  var now = new Date();
  var ts  = now.toLocaleString("en-GB",{
    timeZone: "Europe/London",
    day:"2-digit", month:"2-digit", year:"numeric",
    hour:"2-digit", minute:"2-digit", second:"2-digit"
  });
  setVal("updated", ts + " London time", null);
  document.getElementById("status").textContent =
    "Live prices — auto-refreshes every 5 minutes";
}

// Run on load
loadAll();

// Auto-refresh every 5 minutes
setInterval(loadAll, 300000);
</script>

</body>
</html>
