# Flowers-of-the-heavens
A colorful layout of flowers
<html lang="en">
<head>
  <style>
    canvas { position: fixed; inset: 0; width: 100%; height: 100%; display: block; }
  </style>
</head>
<body>
  <canvas id="gl"></canvas>
  <script>
    const TAU = Math.PI * 2;
    const cv = document.getElementById('gl');
    const gl = cv.getContext('webgl', { antialias: true, alpha: false, preserveDrawingBuffer: true });

    let _s = 20261158;
    function rand() { _s = (_s * 1664525 + 1013904223) >>> 0; return _s / 4294967296; }
    const rnd = (a, b) => a + rand() * (b - a);
    const clamp = (x, a = 0, b = 1) => x < a ? a : x > b ? b : x;
    const smooth = (a, b, x) => { x = clamp((x - a) / (b - a)); return x * x * (3 - 2 * x); };
    const mix = (a, b, t) => [a[0] + (b[0] - a[0]) * t, a[1] + (b[1] - a[1]) * t, a[2] + (b[2] - a[2]) * t];
    const norm = v => { const l = Math.hypot(v[0], v[1], v[2]) || 1; return [v[0]/l, v[1]/l, v[2]/l]; };
    const cross = (a, b) => [a[1]*b[2] - a[2]*b[1], a[2]*b[0] - a[0]*b[2], a[0]*b[1] - a[1]*b[0]];
    const LIGHT = norm([-0.35, 0.55, 0.78]);

    const PTS = [], HAIR = [], CON = [];
    const surfsamples = [];
    function put(arr, p, v, n, seed, flag) { arr.push(p[0], p[1], p[2], v[0], v[1], v[2], n[0], n[1], n[2], seed, flag); }

    function frame(center, axis) {
      const z = norm(axis);
      let x = cross([0, 1, 0], z); if (Math.hypot(...x) < 1e-3) x = cross([1, 0, 0], z);
      x = norm(x);
      const y = cross(z, x);
      return {
        p: t => [center[0] + x[0]*t[0] + y[0]*t[1] + z[0]*t[2], center[1] + x[1]*t[0] + y[1]*t[1] + z[1]*t[2], center[2] + x[2]*t[0] + y[2]*t[1] + z[2]*t[2]],
        dir: p => [p[0]*x[0] + p[1]*y[0] + p[2]*z[0], p[0]*x[1] + p[1]*y[1] + p[2]*z[1], p[0]*x[2] + p[1]*y[2] + p[2]*z[2]]
      };
    }

    function metalSurface(

(bNote: Parts of the middle lines are covered by the audio/play overlays, and the rest of the file is cut off below line 44 in the screenshot.)
