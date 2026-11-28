# YUN-NO-cross
그래프 구현
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Math Graph - 3D 입체 그래프</title>

    <script src="https://cdn.plot.ly/plotly-2.35.2.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/mathjs/13.2.0/math.min.js"></script>

    <style>
        body {
            font-family: Arial, sans-serif;
            background: #f4f6fb;
            text-align: center;
            padding: 30px;
            margin: 0;
        }

        .container {
            max-width: 850px;
            margin: auto;
            background: white;
            padding: 30px;
            border-radius: 15px;
        }

        .nav {
            margin-bottom: 20px;
            padding-bottom: 12px;
            border-bottom: 1px solid #e5e7eb;
        }

        .nav a {
            text-decoration: none;
            color: #3478f6;
            font-weight: bold;
            margin: 0 12px;
            padding: 6px 12px;
            border-radius: 6px;
        }

        .nav a.active {
            background: #3478f6;
            color: white;
        }

        .input-group {
            margin-bottom: 12px;
        }

        input {
            padding: 12px;
            width: 60%;
            font-size: 17px;
            border: 1px solid #ccc;
            border-radius: 6px;
        }

        button {
            padding: 12px 20px;
            background: #3478f6;
            color: white;
            border: none;
            border-radius: 6px;
            font-size: 16px;
            cursor: pointer;
        }

        button:hover {
            background: #2563eb;
        }

        .presets {
            margin-bottom: 15px;
        }

        .preset-btn {
            background: #eef2ff;
            color: #3478f6;
            padding: 6px 12px;
            font-size: 13px;
            margin: 3px;
        }

        .preset-btn:hover {
            background: #dbeafe;
        }

        #graph3d {
            width: 100%;
            height: 520px;
        }
    </style>
</head>

<body>

<div class="container">
    <nav class="nav">
        <a href="index.html">2D 그래프</a>
        <a href="graph3d.html" class="active">3D 입체 그래프</a>
    </nav>

    <h1>3D Surface Graph</h1>
    <p>x, y가 포함된 수식(z = f(x, y))을 입력하면 마우스로 회전할 수 있는 3D 그래프가 나타납니다.</p>

    <div class="input-group">
        <input id="equation3d" type="text" value="sin(x) * cos(y)"
               placeholder="예: sin(x) * cos(y), x^2 - y^2">
        <button onclick="draw3DGraph()">3D 그래프 생성</button>
    </div>

    <div class="presets">
        <button class="preset-btn" onclick="setPreset('sin(x) * cos(y)')">물결 (sin(x)*cos(y))</button>
        <button class="preset-btn" onclick="setPreset('x^2 - y^2')">안장면 (x^2 - y^2)</button>
        <button class="preset-btn" onclick="setPreset('sin(sqrt(x^2 + y^2))')">동심원 파동</button>
        <button class="preset-btn" onclick="setPreset('exp(-(x^2 + y^2) / 20) * 5')">가우시안 봉우리</button>
    </div>

    <div id="graph3d"></div>
</div>

<script>
const input3d = document.getElementById("equation3d");

input3d.addEventListener("keydown", function(e) {
    if (e.key === "Enter") {
        draw3DGraph();
    }
});

function setPreset(expr) {
    input3d.value = expr;
    draw3DGraph();
}

function draw3DGraph() {
    const raw = input3d.value.trim();
    if (!raw) {
        alert("수식을 입력해 주세요.");
        return;
    }

    const equation = raw.replace(/^z\s*=\s*/i, "");
    const axisValues = [];
    const zMatrix = [];

    try {
        const compiled = math.compile(equation);

        for (let i = -20; i <= 20; i++) {
            axisValues.push(i / 2);
        }

        for (let yi = 0; yi < axisValues.length; yi++) {
            const y = axisValues[yi];
            const row = [];
            for (let xi = 0; xi < axisValues.length; xi++) {
                const x = axisValues[xi];
                const z = compiled.evaluate({ x: x, y: y });
                row.push(typeof z === "number" && Number.isFinite(z) ? z : null);
            }
            zMatrix.push(row);
        }

        Plotly.newPlot("graph3d", [{
            x: axisValues,
            y: axisValues,
            z: zMatrix,
            type: "surface",
            colorscale: "Viridis"
        }], {
            title: "z = " + equation,
            scene: {
                xaxis: { title: "X" },
                yaxis: { title: "Y" },
                zaxis: { title: "Z" }
            },
            margin: { t: 50, r: 20, b: 20, l: 20 }
        }, { responsive: true });

    } catch (error) {
        alert("수식이 올바르지 않습니다. 변수 x와 y를 사용해 주세요. (예: sin(x) * cos(y))");
    }
}

draw3DGraph();
</script>

</body>
</html>


