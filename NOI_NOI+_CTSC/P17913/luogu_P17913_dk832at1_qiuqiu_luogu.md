出题人题解。

建议搭配末尾的可视化网页食用。

# 题意

我们用 $0$ 和 $1$ 表示一个格子的状态，分别代表该格子是否可以存在虫。

然后题意被转化为：有一个全 $1$ 矩阵，每次可以把 $k$ 个 $3 \times 3$ 矩阵赋为 $0$，之后若一个为 $0$ 的格子其上下左右有一个格子为 $1$，那么这个格子又被赋为 $1$。

设计一种方案，在 $k \leq 31$ 且操作次数 $t \leq 2 \times 10^5$ 的情况下将矩阵转化为全 $0$ 矩阵。

## Subtask 1

我们可以让人排成一列然后扫过去。

一个人可以检查 $3 \times 3$ 的矩阵，所以我们将棋盘每三行划分为一组，一个人负责一组。

需要 $\lceil \frac{n}{3} \rceil$ 个人，$m$ 天。

## Subtask 2

我们没有对应的算法，想看看有没有人比赛中能写出 $\lceil \frac{n}{4} \rceil$ 的做法。

## Subtask 3

考虑优化算法 2。我们发现一个人其实可以维护 $5$ 行。

具体的，我们将棋盘每五行划分为一组，然后又将其内部划分为三行的大组和二行的小组。我们按“大小小大大小”的方式划分。

之后先安排人清理所有的大组，再安排人清理所有小组，之后向前推进。重复操作。

需要 $\lceil \frac{n}{5} \rceil$ 个人，$2\times m$ 天。

## Subtask 4

注意到我们在构造过程中遇到的一个问题，当我们派人清理一个区域时，如果区域旁边有一行未被清理的 $1$，那么操作结束时就又会被“污染”回来。不难想到我们可以派一个人专门负责把区域“隔开”，即负责在每次操作时清理两组的边界。

具体来讲，我们将棋盘平均划为两组，每次操作时派 $\lceil \frac{n}{6} \rceil$ 个人清理其中一组，并再派一个人清理边界，下一次操作清理另一组，之后向前推进。

需要 $\lceil \frac{n}{6} \rceil+1$ 个人，$2\times m$ 天。

## Subtask 6

补全 $n$ 到 $9$ 的倍数，这不会影响可行性。

设 $a = \frac{n}{9}$。

按三列为一个单位处理。

如果我们保持像之前一样从左到右扫描。

考虑中间的一个过程，发现只需要 $a$ 个人就可以保持当前的区域不扩散。

然后我们将区域分成上中下三块，按照上中下这样处理。

然后派一个人从上到下扩展（这个人清理过的 $3$ 列中的人以后全部向右移动一格）。

当我们在处理其中一块时，这一块的高度就会小一点（因为多了扩展的一个人），于是需要使空闲的块在维护时宽一点以清扫这一块少清扫的。

需要 $\lfloor \frac{n}{9} \rfloor+1$ 个人，$nm$ 天，精细实现可能会好一点。

## Subtask 5

如果你 Subtask 6 实现不好，那么就有这档分。

以下是可能的原因：

1. $3a$、$3a+1$、$6a$、$6a+1$ 行单独用一个或两个人清理。

2. 向下一列扩展使用了多个人。


## 正解

当前算法的人数最小即为 $\lceil \frac{n+6}{9} \rceil$，后面会分析。

所以现在要压缩时间，注意到之前的策略浪费时间有点多，而且感觉没有什么优化空间，所以考虑更换根本策略。

定义 $h_i$ 表示第 $i$ 行中，仍可能存在虫的区域在水平方向上的最右端坐标。

- 该行的第 $1$ 到第 $h_i$ 列均视为危险区域。

- 第 $h_i+1$ 到第 $m$ 列均已安全。

- $h_i=0$ 表示整行安全。

如果我们清扫永远清扫危险区域的最右边，那么每次清扫之后按照题意模拟就可以完全得到当前的清扫状态。

这种清扫方式也是不劣的，可以感性理解一下，如果出现中间安全、两边危险的情况会使一个时刻扩散的格子数超出我们的处理范围。

按三行为一个单位处理，此处补全 $n$ 到 $3$ 的倍数。

我们每次操作一定会操作一个三行块的中心行，操作的列即为保证不向已完全清洁部分扩散更多的最大列，即操作位置为 $\max(h_{x-1},h_x,h_{x+1})-1$。

每次处理一段连续的块，即从操作起始点开始将所有人的 $x$ 坐标依次递增 $3$，如果超过 $n$ 就从开头循环。

这就是一个时刻内所有操作的安排方式。

于是可以滑动窗口，将操作起始点从第一个块开始向右移动，每次使用所有的人，然后将操作起始点循环移位到下一个块，这样是非常优的。

为什么这样十分优秀，因为其切口平滑，每次新增危险区域是至多 $n+1$ 的，且其每次清扫效果十分好，即几乎没有清扫已经清扫过后的格子，因为只有最左边和最右边的块当中 $h$ 不全相等。

:::info[此处可以优化]

以上只是人类的想法。

gpt 6.2 astra 指出，不必循环移位，可以碰到边界之后反弹，这样可以更快触底，使增长量更少。

:::

这里切口平滑指被污染格子的列数比较齐，相邻列数只差 $0$ 或 $1$，但是在新处理的一处可能差 $2$ 所以为 $n+1$。

当然，这个策略的时间如下。

$$
\frac{nm}{9k-n-3}\pm O(n+m)
$$


此处所有 $n$ 都补全到 $3$。

:::info[为什么时间是这个]

设 $q=\frac{n}{3}$。

对于一个列，第 $i$ 行，看其 $h_i$ 变化。

每次被清扫时，如果是当前块中最高之一，则本列的效果发挥完全，没有浪费（即对于本列的清扫，没有清扫空格子的情况）。

否则就是清扫到了空格子，浪费了一些清扫。

如果没有浪费，一轮就可以清扫 $r=\frac{9k-n}{3}$ 列。

但是实际上有不可避免的浪费。

最左边的清扫会不可避免地造成这个区域与旁边区域的差值增大到 $2$，导致扩散增加 $1$，因为区间本来是平滑的。

所以一轮的总清扫量是 $9kq$，总增加量是 $q(n+1)$。

差值即为 $nr-q$。

然后计算浪费将其计入。

每一次整体清扫都会浪费 $2$ 个。

因为每次清扫未在本轮被清扫的侧边的块内形状由于之前的清扫，变成半阶梯状，即为 $h_{i-1}=h_{i}+1=h_{i+1}+1$，其中 $i$ 是中心行。

这一点看图也可以知道。

所以每轮浪费 $2q$ 个。

最后每轮只能推进 $r-1$ 行。

注意这里是对中间状态分析，在开始时，时间更少，因为最上方无法增加。

在结束时，时间更少，因为有的列被清空，导致总增加量会减少。

这两部分至多 $O(n+m)$。

:::

:::info[为什么人数是这个]

从前文可以得出，有解的充要条件是 $r\geq 1$，即我们一轮推进的列数 $r$ 大于等于 $1$。

$$
r= \dfrac{9k-n}{3}  -1 \geq 1
$$

所以就有 $n\leq 9k-6$。

:::

:::info[code]

```cpp
#include<bits/stdc++.h>
using namespace std;

const int N=500,K=31;

int h[N];
int h_[N];
int n,m,cn;
void update(){
	for(int i=1;i<=n;i++){
		h_[i]=max({h[i-1],h[i]+(h[i]!=0),h[i+1]});
		h_[i]=min(m,h_[i]);
	}
	for(int i=1;i<=n;i++){
		h[i]=h_[i];
	}
}
bool check(){
	for(int i=1;i<=n;i++){
		if(h[i]!=0)return 0;
	}
	return 1;
}
vector<vector<pair<int,int> > >ans;
vector<pair<int,int> >now;
void pt(int x){
	if(x<=1)x=2;
	if(x>=n)x=n-1;
	if(n==1)x=1;
	int v=max({h[x-1],h[x],h[x+1]});
	int y=v-1;
	if(y<=1)y=2;
	if(y>=m)y=m-1;
	if(m==1)y=1;
	h[x-1]=min(h[x-1],max(v-3,0));
	h[x]=min(h[x],max(v-3,0));
	h[x+1]=min(h[x+1],max(v-3,0));
	now.push_back(make_pair(x,y));
}
void doing(int l,int cnt=K){
	for(int i=l+1;i<=cn;i+=3){
		if(cnt==0)break;
		int v=max({h[i-1],h[i],h[i+1]});
		if(v==0)continue;
		pt(i);
		cnt--;
	}
	while(1){
		for(int i=2;i<=cn;i+=3){
			if(cnt==0)return;
			int v=max({h[i-1],h[i],h[i+1]});
			if(v==0)continue;
			pt(i);
			cnt--;
		}
		if(check()){
			while(cnt--)now.push_back(make_pair(1,1));
			return;
		}
	}
}

signed main(){
	cin>>n>>m;
	cn=3*((n+2)/3);
	for(int i=1;i<=n;i++)h[i]=m;
	
	int l=6*K-5-3*((9*K-6-cn)/3+((9*K-6-cn)/3+1)/2);//此处填写1也可通过，这是打表得出的公式。
	if(l<1||l>cn||l%3!=1)l=1;
	while(1){
		now.clear();
		doing(l);
		ans.push_back(now);
		if(check())break;
		update();
		l+=3;
		if(l>cn)l-=cn;
	}
	cout<<ans.size()<<" "<<K<<"\n";
	for(vector<pair<int,int> >vec:ans){
		for(pair<int,int>p:vec){
			cout<<p.first<<" "<<p.second<<"\n";
		}
	}
	return 0;
}
```

:::

如果有不理解之处可以使用可视化工具。

:::info[可视化工具 by DS]

```html

<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<title>grid</title>
<style>
html,body { height:100%; margin:0; }
body { position:relative; font-family:monospace; font-size:12px; background:#ffffff; color:#000000; }
#side { position:absolute; left:0; top:0; bottom:0; width:300px;
        border-right:1px solid #000000; overflow-y:auto; padding:6px; }
#right { position:absolute; left:301px; top:0; right:0; bottom:0; }
#canvasWrap { position:absolute; left:0; top:0; right:0; bottom:32px;
              overflow:auto; padding:8px; }
#controls { position:absolute; left:0; right:0; bottom:0; height:32px;
            border-top:1px solid #000000; padding:4px 6px; }
h3 { font-size:12px; margin:8px 0 4px 0; }
button { font-family:monospace; font-size:12px; padding:2px 8px;
         border:1px solid #000000; background:#e0e0e0; color:#000000; cursor:pointer; }
button:active { background:#a0a0a0; }
input[type=number] { font-family:monospace; font-size:12px; width:52px;
                     border:1px solid #000000; padding:1px 3px; }
input[type=range] { vertical-align:middle; }
.sw { display:inline-block; width:12px; height:12px;
      border:1px solid #000000; vertical-align:-2px; margin-right:4px; }
#msg { min-height:14px; margin-top:4px; }
#msg.err { color:#c00000; }
#msg.ok  { color:#006000; }
#hoverInfo { min-height:14px; color:#004080; }
#dayLabel { font-variant-numeric:tabular-nums; }
.tip { color:#666666; line-height:1.4; margin-bottom:4px; }
</style>
</head>
<body>

<div id="side">

<h3>参数</h3>
<div>n <input type="number" id="inpN" min="1" max="305" value="20"></div>
<div>m <input type="number" id="inpM" min="1" max="305" value="20"></div>
<div>k <input type="number" id="inpK" min="1" max="31" value="31"></div>
<div style="margin-top:4px;"><button id="btnCalc">计算</button></div>

<div id="msg"></div>

<h3>说明</h3>
<div class="tip">
原点在左上角，坐标 <b>(x, y)</b> 与程序输出完全一致：<br>
<b>x</b> = 第一维（行，向下），范围 1..n；<br>
<b>y</b> = 第二维（列，向右），范围 1..m。<br>
h[i] 表示第 i 行（即 x=i）中未清理的格子数。<br>
无解时步数显示为 ∞。
</div>

<h3>悬停</h3>
<div id="hoverInfo">悬停: -</div>

<h3>图例</h3>
<div><span class="sw" style="background:#000000"></span>黑格：未清理</div>
<div><span class="sw" style="background:#ffffff"></span>白格：已清理</div>
<div><span class="sw" style="background:#d0d0d0"></span>本回合新变黑 · 原为已清理（浅灰）</div>
<div><span class="sw" style="background:#707070"></span>本回合新变白 · 原为未清理（深灰）</div>
<div><span class="sw" style="background:#ffffff; border:2px solid #ff0000"></span>本次消除的 3×3 区块</div>

<h3>操作</h3>
<div>← → 单步</div>
<div>空格 播放 / 暂停</div>
<div>Home / End 回到首 / 末回合</div>
<div>Ctrl + 滚轮 缩放</div>

</div>

<div id="right">
<div id="canvasWrap"><canvas id="cv"></canvas></div>
<div id="controls">
<button id="btnFirst">|&lt;</button>
<button id="btnPrev">&lt;</button>
<button id="btnPlay">play</button>
<button id="btnNext">&gt;</button>
<button id="btnLast">&gt;|</button>
<input type="range" id="slider" min="0" max="0" value="0" step="1" style="width:180px;">
<span id="dayLabel">0 / 0</span>
speed <input type="range" id="speed" min="1" max="30" value="6" style="width:70px;">
</div>
</div>

<script>
var $ = function (id) { return document.getElementById(id); };
function clamp(v, a, b) { return v < a ? a : (v > b ? b : v); }
function cdiv(a, b) { return Math.trunc(a / b); }

var COL_WHITE    = '#ffffff';
var COL_BLACK    = '#000000';
var COL_GRAY_NEW = '#d0d0d0';
var COL_GRAY_OLD = '#707070';
var COL_GRID     = '#0000ff';
var COL_CAT      = '#ff0000';
var COL_AXIS     = '#000000';
var COL_TICK     = '#222222';
var COL_BG       = '#f5f5f5';

/* 画布内边距：为坐标轴、刻度和轴标签留空间 */
var PAD_L = 48, PAD_T = 40, PAD_R = 34, PAD_B = 40;

/* 全局状态 */
var N = 0;         /* 行数（x 方向） */
var M = 0;         /* 列数（y 方向） */
var K = 31;
var days = [];     /* days[d] = { heights: Uint16Array(N), cats: [[x,y],...] } */
var initialHeights = null;
var infinite = false;
var hasResult = false;
var curDay = 0;
var zoom = 1, baseCell = 20, cellSize = 20;
var playing = false, playTimer = null;

/* ================================================================
 * 求解器：C++ 代码逻辑的直接移植
 * h[i] = 第 i 行（x=i）未清理的格子数（沿 y 从左往右数，0..m）
 * 输出 (x, y) 与 C++ 输出完全相同：x = 行、y = 列
 * ================================================================ */
function solve(n, m, K) {
  var CN = 3 * Math.floor((n + 2) / 3);
  var arrLen = Math.max(n + 2, CN + 4);
  var h = new Array(arrLen).fill(0);
  var h_ = new Array(arrLen).fill(0);
  for (var i = 1; i <= n; i++) h[i] = m;

  function update() {
    for (var i = 1; i <= n; i++) {
      var left  = h[i - 1] || 0;
      var right = h[i + 1] || 0;
      var mid   = h[i] + (h[i] !== 0 ? 1 : 0);
      var v = left > mid ? left : mid;
      if (right > v) v = right;
      if (v > m) v = m;
      h_[i] = v;
    }
    for (var i2 = 1; i2 <= n; i2++) h[i2] = h_[i2];
  }

  function check() {
    for (var i = 1; i <= n; i++) if (h[i] !== 0) return false;
    return true;
  }

  var outDays = [];
  var MAX_STEPS = 30000;

  var base = cdiv(9 * K - 6 - CN, 3);
  var l = 6 * K - 5 - 3 * (base + cdiv(base + 1, 2));
  if (l < 1 || l > CN || l % 3 !== 1) l = 1;

  var seen = new Set();
  seen.add(l + '|' + h.slice(1, n + 1).join(','));

  function snapshot() {
    var s = new Uint16Array(n);
    for (var i = 0; i < n; i++) s[i] = h[i + 1];
    return s;
  }

  while (true) {
    if (outDays.length >= MAX_STEPS) return { infinite: true, days: outDays };

    var now = [];

    function pt(x) {
      if (x <= 1) x = 2;
      if (x >= n) x = n - 1;
      if (n === 1) x = 1;
      var v = h[x - 1] || 0;
      if ((h[x] || 0) > v) v = h[x];
      if ((h[x + 1] || 0) > v) v = h[x + 1];
      var y = v - 1;
      if (y <= 1) y = 2;
      if (y >= m) y = m - 1;
      if (m === 1) y = 1;
      var nv = v - 3;
      if (nv < 0) nv = 0;
      if ((h[x - 1] || 0) > nv) h[x - 1] = nv;
      if (h[x] > nv) h[x] = nv;
      if ((h[x + 1] || 0) > nv) h[x + 1] = nv;
      now.push([x, y]);  /* 严格按 C++ make_pair(x, y) 的顺序 */
    }

    function doing(l0, cnt) {
      for (var i = l0 + 1; i <= CN; i += 3) {
        if (cnt === 0) break;
        var v = h[i - 1] || 0;
        if ((h[i] || 0) > v) v = h[i];
        if ((h[i + 1] || 0) > v) v = h[i + 1];
        if (v === 0) continue;
        pt(i);
        cnt--;
      }
      while (true) {
        for (var i2 = 2; i2 <= CN; i2 += 3) {
          if (cnt === 0) return;
          var v2 = h[i2 - 1] || 0;
          if ((h[i2] || 0) > v2) v2 = h[i2];
          if ((h[i2 + 1] || 0) > v2) v2 = h[i2 + 1];
          if (v2 === 0) continue;
          pt(i2);
          cnt--;
        }
        if (check()) {
          while (cnt-- > 0) now.push([1, 1]);
          return;
        }
      }
    }

    doing(l, K);
    outDays.push({ heights: snapshot(), cats: now });

    if (check()) return { infinite: false, days: outDays };

    update();
    l += 3;
    if (l > CN) l -= CN;

    var key = l + '|' + h.slice(1, n + 1).join(',');
    if (seen.has(key)) return { infinite: true, days: outDays };
    seen.add(key);
  }
}

/* ================================================================
 * 计算入口
 * ================================================================ */
function calculate() {
  var nRaw = parseInt($('inpN').value, 10);
  var mRaw = parseInt($('inpM').value, 10);
  var kRaw = parseInt($('inpK').value, 10);

  if (!(nRaw >= 1 && nRaw <= 305)) { msg('n 必须在 1~305', true); return; }
  if (!(mRaw >= 1 && mRaw <= 305)) { msg('m 必须在 1~305', true); return; }
  if (!(kRaw >= 1 && kRaw <= 31))  { msg('k 必须在 1~31',  true); return; }

  N = nRaw; M = mRaw; K = kRaw;

  msg('计算中…', false);
  var res = solve(N, M, K);
  days = res.days;
  infinite = res.infinite;
  hasResult = true;
  curDay = 0;

  initialHeights = new Uint16Array(N);
  for (var i = 0; i < N; i++) initialHeights[i] = M;

  zoom = 1;
  updateCellSize();

  $('slider').max = days.length;
  $('slider').value = 0;
  syncUI();
  render();

  if (infinite) {
    msg('无解（循环节检测触发），步数 = ∞；已计算 ' + days.length + ' 步', true);
  } else {
    msg('n=' + N + '  m=' + M + '  k=' + K + '  步数 = ' + days.length, false);
  }
}

/* ================================================================
 * 时间轴
 * ================================================================ */
function gotoDay(target) {
  if (!hasResult) return;
  target = clamp(target | 0, 0, days.length);
  curDay = target;
  syncUI();
  scheduleRender();
}

/* ================================================================
 * 渲染
 * ================================================================ */
var pendingRender = false;
function scheduleRender() {
  if (pendingRender) return;
  pendingRender = true;
  setTimeout(function () { pendingRender = false; render(); }, 0);
}

function updateCellSize() {
  var wrap = $('canvasWrap');
  var availW = wrap.clientWidth - 16 - PAD_L - PAD_R;
  var availH = wrap.clientHeight - 16 - PAD_T - PAD_B;
  if (availW < 40) availW = 40;
  if (availH < 40) availH = 40;
  if (N < 1 || M < 1) { baseCell = 20; cellSize = 20; return; }
  /* 水平方向 = M 列（y），垂直方向 = N 行（x） */
  var b = Math.floor(Math.min(availW / M, availH / N));
  if (!isFinite(b) || b < 1) b = 1;
  if (b > 60) b = 60;
  baseCell = b;
  cellSize = Math.max(1, Math.round(b * zoom));
}

function render() {
  var cv = $('cv');
  if (!hasResult) {
    cv.width = 0; cv.height = 0;
    cv.style.width = '0px'; cv.style.height = '0px';
    return;
  }

  var cs = cellSize;
  var gridW = M * cs;   /* 宽度 = 列数（y） */
  var gridH = N * cs;   /* 高度 = 行数（x） */
  var cw  = PAD_L + gridW + PAD_R;
  var chh = PAD_T + gridH + PAD_B;
  var dpr = Math.min(window.devicePixelRatio || 1, 2);
  var needW = Math.max(1, Math.round(cw * dpr));
  var needH = Math.max(1, Math.round(chh * dpr));
  if (cv.width !== needW || cv.height !== needH) { cv.width = needW; cv.height = needH; }
  cv.style.width  = cw  + 'px';
  cv.style.height = chh + 'px';

  var ctx = cv.getContext('2d');
  ctx.setTransform(dpr, 0, 0, dpr, 0, 0);

  ctx.fillStyle = COL_BG;
  ctx.fillRect(0, 0, cw, chh);
  ctx.fillStyle = COL_WHITE;
  ctx.fillRect(PAD_L, PAD_T, gridW, gridH);

  /* 当天变化前后的高度数组 */
  var hAfter, hBefore;
  if (curDay === 0) {
    hAfter  = initialHeights;
    hBefore = initialHeights;
  } else {
    hAfter  = days[curDay - 1].heights;
    hBefore = (curDay === 1) ? initialHeights : days[curDay - 2].heights;
  }

  var dayCats = (curDay > 0 && curDay <= days.length) ? days[curDay - 1].cats : null;

  /* 逐行渲染：行 x，前 h[x-1] 个 y 为黑（未清理）
     颜色编码：0=白 1=黑 2=浅灰（新变黑） 3=深灰（新变白） */
  for (var x = 1; x <= N; x++) {
    var py = PAD_T + (x - 1) * cs;
    var hb = hBefore[x - 1];
    var ha = hAfter[x - 1];
    var runStart = 1, runColor = 0;
    for (var y = 1; y <= M + 1; y++) {
      var c = 0;
      if (y <= M) {
        var beforeBlack = y <= hb;
        var afterBlack  = y <= ha;
        if (!beforeBlack && afterBlack)       c = 2;
        else if (beforeBlack && !afterBlack)  c = 3;
        else if (afterBlack)                  c = 1;
        else                                  c = 0;
      }
      if (c !== runColor) {
        if (runColor !== 0) {
          ctx.fillStyle = (runColor === 1) ? COL_BLACK
                        : (runColor === 2) ? COL_GRAY_NEW
                                           : COL_GRAY_OLD;
          ctx.fillRect(PAD_L + (runStart - 1) * cs, py, (y - runStart) * cs, cs);
        }
        runStart = y;
        runColor = c;
      }
    }
  }

  /* 网格线 */
  if (cs >= 3) {
    ctx.beginPath();
    for (var r = 0; r <= N; r++) {
      var yy = PAD_T + r * cs + 0.5;
      ctx.moveTo(PAD_L, yy); ctx.lineTo(PAD_L + gridW, yy);
    }
    for (var c2 = 0; c2 <= M; c2++) {
      var xx = PAD_L + c2 * cs + 0.5;
      ctx.moveTo(xx, PAD_T); ctx.lineTo(xx, PAD_T + gridH);
    }
    ctx.lineWidth = 1;
    ctx.strokeStyle = COL_GRID;
    ctx.stroke();
  }

  /* 本回合 3×3 红色边框 + 中心标注 (x, y)
     严格按 C++ 输出：dayCats[k] = [x, y]，x 是行，y 是列 */
  if (dayCats && dayCats.length) {
    ctx.lineWidth = 2;
    ctx.strokeStyle = COL_CAT;

    var showDot   = (cs >= 6);
    var showLabel = (cs >= 16);

    for (var k = 0; k < dayCats.length; k++) {
      var cx = dayCats[k][0];   /* x = 行 */
      var cy = dayCats[k][1];   /* y = 列 */
      var r0 = Math.max(1, cx - 1), r1 = Math.min(N, cx + 1);
      var c0 = Math.max(1, cy - 1), c1 = Math.min(M, cy + 1);
      if (r1 < r0 || c1 < c0) continue;

      var px0 = PAD_L + (c0 - 1) * cs + 0.5;
      var py0 = PAD_T + (r0 - 1) * cs + 0.5;
      var pw  = (c1 - c0 + 1) * cs - 1;
      var ph  = (r1 - r0 + 1) * cs - 1;
      ctx.strokeRect(px0, py0, pw, ph);

      /* 中心点严格落在代码坐标 (x, y) 的中心 */
      var centerX = PAD_L + (cy - 0.5) * cs;
      var centerY = PAD_T + (cx - 0.5) * cs;

      if (showDot) {
        ctx.fillStyle = COL_CAT;
        ctx.beginPath();
        ctx.arc(centerX, centerY, Math.max(1.5, cs * 0.08), 0, Math.PI * 2);
        ctx.fill();
      }

      if (showLabel) {
        var fs = Math.min(11, Math.floor(cs * 0.42));
        ctx.font = 'bold ' + fs + 'px monospace';
        ctx.textAlign = 'center';
        ctx.textBaseline = 'middle';
        ctx.fillStyle = '#cc0000';
        ctx.fillText('(' + cx + ',' + cy + ')', centerX, centerY - cs * 0.32);
      }
    }
  }

  drawAxes(ctx, cs, gridW, gridH);
}

/* ================================================================
 * 坐标轴绘制
 * 原点在左上角；x 轴 = 第一维（行，向下），y 轴 = 第二维（列，向右）
 * ================================================================ */
function drawAxes(ctx, cs, gridW, gridH) {
  var axisX = PAD_L - 0.5;   /* x 轴（行轴）竖线位置 */
  var axisY = PAD_T - 0.5;   /* y 轴（列轴）横线位置 */

  var xTop    = PAD_T - 16;
  var xBottom = PAD_T + gridH + 16;
  var yLeft   = PAD_L - 16;
  var yRight  = PAD_L + gridW + 16;

  ctx.strokeStyle = COL_AXIS;
  ctx.fillStyle   = COL_AXIS;
  ctx.lineWidth = 1.5;

  /* x 轴：竖线 + 向下箭头 */
  ctx.beginPath();
  ctx.moveTo(axisX, xTop);
  ctx.lineTo(axisX, xBottom - 9);
  ctx.stroke();
  ctx.beginPath();
  ctx.moveTo(axisX - 4, xBottom - 10);
  ctx.lineTo(axisX,     xBottom - 1);
  ctx.lineTo(axisX + 4, xBottom - 10);
  ctx.closePath();
  ctx.fill();

  /* y 轴：横线 + 向右箭头 */
  ctx.beginPath();
  ctx.moveTo(yLeft, axisY);
  ctx.lineTo(yRight - 9, axisY);
  ctx.stroke();
  ctx.beginPath();
  ctx.moveTo(yRight - 10, axisY - 4);
  ctx.lineTo(yRight - 1,  axisY);
  ctx.lineTo(yRight - 10, axisY + 4);
  ctx.closePath();
  ctx.fill();

  /* 轴标签：x 在竖轴下方，y 在横轴右侧 */
  ctx.font = 'bold 12px monospace';
  ctx.fillStyle = COL_AXIS;
  ctx.textAlign = 'center';
  ctx.textBaseline = 'middle';
  ctx.fillText('x', axisX, xBottom + 9);
  ctx.fillText('y', yRight + 10, axisY);

  /* 刻度数字 */
  if (cs >= 5) {
    var step = Math.max(1, Math.ceil(18 / cs));
    ctx.font = '10px monospace';
    ctx.fillStyle = COL_TICK;

    /* x 轴刻度（行号）：竖轴左侧，右对齐，垂直居中 */
    ctx.textAlign = 'right';
    ctx.textBaseline = 'middle';
    for (var i = 1; i <= N; i += step) {
      var yy = PAD_T + (i - 0.5) * cs;
      ctx.fillText(String(i), axisX - 5, yy);
    }

    /* y 轴刻度（列号）：横轴上方，水平居中，底对齐 */
    ctx.textAlign = 'center';
    ctx.textBaseline = 'bottom';
    for (var j = 1; j <= M; j += step) {
      var xx = PAD_L + (j - 0.5) * cs;
      ctx.fillText(String(j), xx, axisY - 5);
    }
  }
}

/* ================================================================
 * UI
 * ================================================================ */
function msg(text, isErr) {
  var m = $('msg');
  m.innerHTML = text ? text : '';
  m.className = isErr ? 'err' : 'ok';
}

function syncUI() {
  var totalLabel = infinite ? '∞' : String(days.length);
  $('slider').max = days.length;
  $('slider').value = curDay;
  $('dayLabel').innerHTML = curDay + ' / ' + totalLabel;
}

/* ================================================================
 * 悬停坐标显示（便于与程序输出核对）
 * ================================================================ */
function onCanvasMove(e) {
  if (!hasResult || N < 1 || M < 1) {
    $('hoverInfo').textContent = '悬停: -';
    return;
  }
  var rect = $('cv').getBoundingClientRect();
  var mx = e.clientX - rect.left;
  var my = e.clientY - rect.top;
  var yCol = Math.floor((mx - PAD_L) / cellSize) + 1;
  var xRow = Math.floor((my - PAD_T) / cellSize) + 1;
  if (xRow < 1 || xRow > N || yCol < 1 || yCol > M) {
    $('hoverInfo').textContent = '悬停: -';
    return;
  }
  var hA;
  if (curDay === 0) hA = initialHeights;
  else              hA = days[curDay - 1].heights;
  var isBlack = (yCol <= hA[xRow - 1]);
  $('hoverInfo').textContent =
    '悬停: (x=' + xRow + ', y=' + yCol + ') ' +
    (isBlack ? '黑（未清理）' : '白（已清理）');
}

/* ================================================================
 * 播放控制
 * ================================================================ */
function setPlaying(v) {
  if (v && days.length === 0) return;
  playing = v;
  $('btnPlay').innerHTML = v ? 'pause' : 'play';
  if (playTimer) { clearInterval(playTimer); playTimer = null; }
  if (v) {
    if (curDay >= days.length) gotoDay(0);
    var speed = parseInt($('speed').value, 10) || 6;
    var delay = Math.max(20, Math.round(1400 / speed));
    playTimer = setInterval(function () {
      if (curDay >= days.length) { setPlaying(false); return; }
      gotoDay(curDay + 1);
    }, delay);
  }
}

/* ================================================================
 * 初始化
 * ================================================================ */
function init() {
  $('btnCalc').onclick = calculate;

  $('btnPlay').onclick  = function () { setPlaying(!playing); };
  $('btnFirst').onclick = function () { setPlaying(false); gotoDay(0); };
  $('btnPrev').onclick  = function () { setPlaying(false); gotoDay(curDay - 1); };
  $('btnNext').onclick  = function () { setPlaying(false); gotoDay(curDay + 1); };
  $('btnLast').onclick  = function () { setPlaying(false); gotoDay(days.length); };

  $('slider').oninput = function () { setPlaying(false); gotoDay(parseInt(this.value, 10)); };
  $('speed').oninput  = function () { if (playing) { setPlaying(false); setPlaying(true); } };

  document.onkeydown = function (e) {
    var tag = (e.target && e.target.tagName) || '';
    if (tag === 'INPUT' || tag === 'TEXTAREA') return;
    if (!hasResult) return;
    if (e.key === ' ')               { e.preventDefault(); setPlaying(!playing); }
    else if (e.key === 'ArrowRight') { e.preventDefault(); setPlaying(false); gotoDay(curDay + 1); }
    else if (e.key === 'ArrowLeft')  { e.preventDefault(); setPlaying(false); gotoDay(curDay - 1); }
    else if (e.key === 'Home')       { e.preventDefault(); setPlaying(false); gotoDay(0); }
    else if (e.key === 'End')        { e.preventDefault(); setPlaying(false); gotoDay(days.length); }
  };

  $('cv').addEventListener('mousemove', onCanvasMove);
  $('cv').addEventListener('mouseleave', function () {
    $('hoverInfo').textContent = '悬停: -';
  });

  $('canvasWrap').addEventListener('wheel', function (e) {
    if (!(e.ctrlKey || e.metaKey)) return;
    if (!hasResult) return;
    e.preventDefault();
    zoom = clamp(zoom * (e.deltaY < 0 ? 1.15 : 1 / 1.15), 0.4, 10);
    updateCellSize();
    scheduleRender();
  }, false);

  var rzTimer = null;
  window.addEventListener('resize', function () {
    if (rzTimer) clearTimeout(rzTimer);
    rzTimer = setTimeout(function () { updateCellSize(); scheduleRender(); }, 80);
  });

  $('inpN').addEventListener('keydown', function (e) { if (e.key === 'Enter') calculate(); });
  $('inpM').addEventListener('keydown', function (e) { if (e.key === 'Enter') calculate(); });
  $('inpK').addEventListener('keydown', function (e) { if (e.key === 'Enter') calculate(); });

  hasResult = false;
  N = 0; M = 0;
  updateCellSize();
  syncUI();
  render();
  msg('请输入 n、m、k 后点击“计算”', false);
}

init();
</script>
</body>
</html>


```

:::

本题 gpt 6.2 astra 给出了更好的构造方法，但是并没有将其作为唯一可通过方案。

:::info[AI 做法]

注意：代码只是演示验证代码，并非本题 AC 代码。

目前最显著的成果是：

$$
\boxed{273\times273:\quad k^*=31,\qquad t\le13427}
$$

相比你调整起点后的 **22813 轮**，减少 **9386 轮，约 41.14%**。新构造已通过独立逐格模拟。

**31 人已证明最少；13427 轮尚未证明最短。一般尺寸的完整最优人数、最短时间问题仍未全部解决。**

目前已经确定的结果如下：

| 尺寸 | 最少人数 | 已得到的时间结果 |
|---|---:|---|
| $n\le3$ | 1 | **最短** $t=\max(1,\lfloor m/2\rfloor)$ |
| $n=4,m\ge5$ | 1 | 构造 $t=2m-6$ |
| $n=5$ | 1 | 构造 $t=2m-4$ |
| $n=6$ | 1 | 构造 $t=5m-14$，部分小尺寸有更短精确方案 |
| $7\le n\le14$ | 2 | 已有一般可行构造；14 行为 $t=8m-44$ |
| $273\times273$ | 31 | 新构造 **13427 轮** |

**核心优化有两步。**

第一步，保留三行分块，改变两种扫描方向的关系：

- **同一轮内**仍向下扫描非空块。
- **下一轮起点**向上移动一块，并继续向上跳过全空块。

在 $273^2$ 上，从第一块开始得到 **20425 轮**。这并非简单地将原方案上下翻转，因为同轮扫描方向保持不变。

第二步，也是最大改进，利用**时间反演和前后缀拼接**。

设 $R(P)$ 是执行攻击序列 $P$ 后、尚未移动的所有可能位置，$N[\cdot]$ 表示闭四联通邻域。前缀 $P$ 接后缀 $Q$ 必杀的充要条件是

$$
\boxed{N[R(P)]\cap R(\operatorname{reverse}(Q))=\varnothing.}
$$

证明很直接：移动关系对称，倒序执行后缀得到的存活轨迹可以反演。若交集非空，就能连接一条避开前缀和后缀的完整轨迹；反之，任何完整存活轨迹都会给出交点。

这个判据允许直接删除原构造中大量中间轮次，而且**不要求危险区域始终是行前缀**。

最终方案已经简化，不需要运行搜索。设上述 **20425 轮**基础序列为 $B$：

1. 取 $B$ 的最后 **951 轮**，倒序，并将每个攻击中心变成 $(274-x,274-y)$。
2. 接上 $B$ 的最后 **12476 轮**，保持原顺序。

因此总轮数为

$$
\boxed{951+12476=13427}.
$$

这两个切片常数来自搜索，拼接后的可行性已通过完整状态递推验证；没有将它们宣称为全局最优常数。

下面是可独立编译的 $273^2$ 精简版：

```cpp
#include <bits/stdc++.h>
using namespace std;

using Point = pair<int, int>;
using Round = vector<Point>;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, m;
    cin >> n >> m;
    if (n != 273 || m != 273) return 1;

    constexpr int K = 31, Q = 91;
    vector<int> h(n + 2, m), g(n + 2);
    h[0] = h[n + 1] = 0;

    int remaining = n * m, start = 0;
    vector<Round> base;

    auto active = [&](int b) {
        return max({h[3*b+1], h[3*b+2], h[3*b+3]}) > 0;
    };

    while (remaining) {
        Round row;
        int b = start;

        // 同轮向下扫描。
        while ((int)row.size() < K && remaining) {
            int x = 3 * b + 2;
            b = (b + 1) % Q;

            int v = max({h[x-1], h[x], h[x+1]});
            if (!v) continue;

            row.push_back({x, clamp(v - 1, 2, m - 1)});
            for (int r = x - 1; r <= x + 1; ++r) {
                int z = min(h[r], max(v - 3, 0));
                remaining -= h[r] - z;
                h[r] = z;
            }
        }

        row.resize(K, {1, 1});
        base.push_back(move(row));
        if (!remaining) break;

        // 同时扩散，不能原地更新。
        remaining = 0;
        for (int r = 1; r <= n; ++r) {
            g[r] = min(m, max({
                h[r-1], h[r] + (h[r] != 0), h[r+1]
            }));
            remaining += g[r];
        }
        h.swap(g);

        // 下一轮起点向上移动，并跳过全空块。
        start = (start + Q - 1) % Q;
        while (!active(start))
            start = (start + Q - 1) % Q;
    }

    int T = (int)base.size();
    assert(T == 20425);

    cout << 13427 << ' ' << K << '\n';

    // 最后951轮：倒序 + 棋盘旋转180度。
    for (int i = T - 1; i >= T - 951; --i)
        for (auto [x, y] : base[i])
            cout << n + 1 - x << ' ' << m + 1 - y << '\n';

    // 最后12476轮：原顺序。
    for (int i = T - 12476; i < T; ++i)
        for (auto [x, y] : base[i])
            cout << x << ' ' << y << '\n';
}
```

生成基础序列的复杂度为 $O((n+k)T)$，存储为 $O(kT)$。最终程序直接构造并切片，**无需束搜索或拼接枚举**。

:::



期望有人可以做到更优。
