先造福后人，提供这样的一个 AI 写的方便做题的东西：

:::info[小东西]
```html
<!DOCTYPE html>
<html lang="zh">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>N*N 棋盘翻转游戏</title>
<style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
        font-family: 'Segoe UI', sans-serif;
        display: flex; flex-direction: column; align-items: center;
        padding: 30px; background: #f0f2f5; min-height: 100vh;
    }
    h1 { margin-bottom: 20px; color: #333; font-size: 24px; }
    .controls {
        display: flex; gap: 15px; align-items: center;
        margin-bottom: 25px; background: #fff; padding: 15px 25px;
        border-radius: 10px; box-shadow: 0 2px 8px rgba(0,0,0,0.1);
    }
    label { font-weight: bold; color: #555; }
    input[type="number"] {
        width: 60px; padding: 6px; border: 1px solid #ccc;
        border-radius: 5px; text-align: center; font-size: 16px;
    }
    button {
        padding: 8px 20px; border: none; border-radius: 5px;
        cursor: pointer; font-size: 15px; font-weight: bold; transition: 0.2s;
    }
    .btn-init { background: #4CAF50; color: white; }
    .btn-init:hover { background: #45a049; }
    .btn-reset { background: #f44336; color: white; }
    .btn-reset:hover { background: #da190b; }
    
    #board {
        display: inline-grid; gap: 2px; background: #333;
        padding: 2px; border-radius: 6px; box-shadow: 0 4px 15px rgba(0,0,0,0.2);
    }
    .cell {
        width: 50px; height: 50px; display: flex;
        justify-content: center; align-items: center;
        cursor: pointer; transition: background-color 0.2s;
    }
    .cell:hover { filter: brightness(0.85); }
    .white { background-color: #ffffff; }
    .black { background-color: #2c3e50; }
    
    .piece {
        width: 34px; height: 34px; border-radius: 50%;
        background: radial-gradient(circle at 30% 30%, #ff5252, #b71c1c);
        box-shadow: 0 3px 6px rgba(0,0,0,0.4), inset 0 -2px 4px rgba(0,0,0,0.3);
        pointer-events: none;
    }
    .info {
        margin-top: 20px; color: #666; font-size: 14px; text-align: center; line-height: 1.6;
    }
</style>
</head>
<body>

<h1>♟ 棋盘翻转游戏</h1>

<div class="controls">
    <label for="nInput">棋盘大小 N:</label>
    <input type="number" id="nInput" value="8" min="1" max="20">
    <button class="btn-init" onclick="initBoard()">生成棋盘</button>
    <button class="btn-reset" onclick="resetBoard()">重置</button>
</div>

<div id="board"></div>

<div class="info">
    规则：点击空白格子放置棋子，点击已有棋子将其移除。<br>
    每次操作后，该格子所在<b>行、列、两条对角线</b>上的所有格子颜色都会反转（白↔黑）。
</div>

<script>
let n = 8;
// state: 0 = 白无子, 1 = 黑无子, 2 = 白有子, 3 = 黑有子
// 颜色: 0,2为白; 1,3为黑
let grid = [];

function initBoard() {
    const inputVal = parseInt(document.getElementById('nInput').value);
    if (isNaN(inputVal) || inputVal < 1 || inputVal > 20) {
        alert("请输入 1 到 20 之间的数字！");
        return;
    }
    n = inputVal;
    resetBoard();
}

function resetBoard() {
    grid = Array.from({ length: n }, () => Array(n).fill(0));
    render();
}

function hasPiece(state) { return state >= 2; }
function getColor(state) { return state % 2 === 0 ? 'white' : 'black'; }

function toggleColor(r, c) {
    // 0->1, 1->0, 2->3, 3->2
    grid[r][c] = grid[r][c] % 2 === 0 ? grid[r][c] + 1 : grid[r][c] - 1;
}

function handleClick(r, c) {
    if (hasPiece(grid[r][c])) {
        // 移除棋子，颜色不变
        grid[r][c] -= 2;
    } else {
        // 放置棋子，颜色不变
        grid[r][c] += 2;
    }

    // 同行、同列反色
    for (let i = 0; i < n; i++) {
        if (i !== c) toggleColor(r, i);
        if (i !== r) toggleColor(i, c);
    }

    // 对角线反色
    for (let i = 1; i < n; i++) {
        // 左上
        if (r - i >= 0 && c - i >= 0) toggleColor(r - i, c - i);
        // 右上
        if (r - i >= 0 && c + i < n) toggleColor(r - i, c + i);
        // 左下
        if (r + i < n && c - i >= 0) toggleColor(r + i, c - i);
        // 右下
        if (r + i < n && c + i < n) toggleColor(r + i, c + i);
    }

    render();
}

function render() {
    const board = document.getElementById('board');
    board.style.gridTemplateColumns = `repeat(${n}, 50px)`;
    board.innerHTML = '';

    for (let r = 0; r < n; r++) {
        for (let c = 0; c < n; c++) {
            const cell = document.createElement('div');
            cell.className = `cell ${getColor(grid[r][c])}`;
            cell.onclick = () => handleClick(r, c);

            if (hasPiece(grid[r][c])) {
                const piece = document.createElement('div');
                piece.className = 'piece';
                cell.appendChild(piece);
            }
            board.appendChild(cell);
        }
    }
}

window.onload = initBoard;
</script>
</body>
</html>
```
:::

---
当把最后两行和最后两列都填满的时候，我们可以发现前面的格子构成了一个子问题。所以考虑如何把最后两行两列填满。

:::info[$N$ 为奇数]{open}
![图片炸了](https://cdn.luogu.com.cn/upload/image_hosting/gwlqmha6.webp)
:::

:::info[$N$ 为偶数]{open}
![图片炸了](https://cdn.luogu.com.cn/upload/image_hosting/2amjmanq.webp)
:::

按照这样一直递归下去，好像就做完了？

如果只把 $N\leq3$ 作为边界情况考虑，在 $N$ 为奇数时可以放满，$N$ 为偶数时可以放 $N^2 -3$ 个。

然后交上去，就错了......

其实在 $N=4$ 时，可以放 $14$ 个！

:::info[$N=4$]{open}
![图片炸了](https://cdn.luogu.com.cn/upload/image_hosting/juzvp91y.webp)
:::

把 $N=4$ 也当作边界情况考虑，就可以过了。

:::success[代码]
```cpp
#include <iostream>
using namespace std;

int n;

void zfz(int x,int y){
    cout<<x<<' '<<y<<'\n';
}

void solve(int n){
    if(n==1){
        zfz(1,1);
        return;
    }
    if(n==2){
        zfz(2,2);
        return;
    }
    if(n==3){
        zfz(1,1);
        zfz(2,3);
        zfz(3,3);
        zfz(3,1);
        zfz(1,2);
        zfz(2,1);
        zfz(2,2);
        zfz(1,3);
        zfz(3,2);
        return;
    }
    if(n==4){
        zfz(1,3);
        zfz(2,1);
        zfz(4,2);
        zfz(3,4);
        zfz(1,2);
        zfz(2,4);
        zfz(4,3);
        zfz(3,1);
        zfz(4,4);
        zfz(3,2);
        zfz(2,2);
        zfz(2,3);
        zfz(1,1);
        zfz(1,4);
        return;
    }
    zfz(n,n);
    zfz(n-1,n-2);
    zfz(n,n-2);
    zfz(n-1,n);
    zfz(n,n-1);
    for(int i=n-3;i>=1;i--){
        if((n-i)&1){
            zfz(n,i);
            zfz(n-1,i);
        }else{
            zfz(n-1,i);
            zfz(n,i);
        }
    }
    for(int i=n-2;i>=2;i--){
        if((n-i)&1){
            zfz(i,n);
            zfz(i,n-1);
        }else{
            zfz(i,n-1);
            zfz(i,n);
        }
    }
    if(!(n&1)){
        zfz(1,n);
    }
    zfz(n-1,n-1);
    zfz(1,n-1);
    if(n&1){
        zfz(1,n);
    }
    solve(n-2);
}

int main(){
    cin>>n;
    if(n&1){
        cout<<n*n<<'\n';
    }else{
        cout<<(n==2?1:n*n-2)<<'\n';
    }
    solve(n);
    return 0;
}
```
:::
