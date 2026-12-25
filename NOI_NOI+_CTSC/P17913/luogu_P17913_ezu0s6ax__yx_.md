# P17913 [CPOI R1] 冰火传说 题解

## 题意简述

给定一个 $n \times m$ 的网格，一只虫初始可能在任意格子。每个时刻：

1. 恶龙先喷射 $k$ 次龙息（$k \le 31$），每次龙息覆盖一个 $3 \times 3$ 的正方形区域，若虫在其中则被消灭，区域超出网格的部分忽略不计；
2. 随后虫可以移动到四连通相邻格子，或原地不动。

要求构造一种方案，使得在 $t \le \left\lceil \frac{nm}{3} \right\rceil$ 个时刻内，无论虫初始在哪、如何移动，都必被消灭。数据保证 $n < m$。

> 计分：$t \le \left\lceil \frac{nm}{3} \right\rceil$ 拿满分；$t \le nm$ 拿 $80\%$ 的分数；$t > nm$ 只能拿 $60\%$ 的分数。

## 部分分

### 朴素暴力（能过 $m \le 180$）

考虑暴力，直接从下往上一行一行堆墙。每次虫子向下吃掉一格，吃回原来的样子需要三步，所以一行只能喷两次，可以覆盖 $m \le 180$ 的情况。

### 矩形阵列平移（60 pts，能过 $m \le 230$）

进一步思考：每个时刻有 $31$ 个方块，如果横着摆 $x$ 个、竖着摆 $y$ 个，则需要 $d = \left\lceil \frac{n}{3x} \right\rceil$ 步排满，虫子会吃回 $d$ 行，所以平均每一步的贡献为 $\frac{3y-d}{d} = \frac{9xy-n}{n}$ 行，因此 $x = y$ 时贡献最大。既然 $k \le 31$，我们就选 $x = 6,\ y = 5$。假设 $n, m$ 同阶，总贡献为 $\frac{9xy-n}{n} \times \frac{nm}{3} = \frac{n(9xy-n)}{3}$，能过 $m \le 230$ 的点。

**注意：这样摆放两步之间要重叠一格，因为虫子会横向扩散。**

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=230;
int n,m,t,k;
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    cin>>n>>m;
    t=(n*m-1)/3+1;
    k=31;
    cout<<t<<' '<<k<<'\n';
    for(int i=0;i<t;i++){
        for(int y=0;y<5;y++){
            for(int x=0;x<6;x++){
                cout<<min(i/17+x*3+2,n)<<' '<<min(i%17*14+2+3*y,m)<<'\n';
            }
        }
        cout<<n<<' '<<m<<'\n';
    }
}
```

## 思路：把「虫的可能位置」压成一维

想象火从网格左边向右烧，用一个数组 $a_i$ 表示**第 $i$ 行已经被烧掉（安全、虫不可能再进入）的列数**，也就是这行「墙」的高度，虫只能活在墙的右边。

- 初始 $a_i = 0$，即每一行都完全危险，虫哪里都可能。
- **放龙息**（中心 $(x, y)$）：第 $x-1, x, x+1$ 三行的墙被抬到第 $y+1$ 列，即 $a_{x-1}, a_x, a_{x+1} \gets \max(\cdot,\ y+1)$。一次龙息能让三行各自向右推进。
- **虫移动**：虫把墙啃掉一格（未满的行 $a_i$ 减 $1$），并且虫会横向钻到相邻行最矮（最容易突破）的地方，于是

$$a_i \gets \max\big(0,\ \min(a_{i-1},\, a_i - [a_i < m],\, a_{i+1})\big).$$

- **虫死**：所有 $a_i = m$，即每一行都烧满，虫无处可逃。

这样就把二维状态压缩成了一维数组，模拟一个时刻只需 $O(n)$。

## 正解：滑动窗口 + 贪心补短板

每个时刻都用满 $31$ 个龙息：

1. 把行按 $3$ 个一组划分（$n$ 向上补全到 $3$ 的倍数，多出来的行视为满墙）。
2. 维护起点 $l$，从 $l$ 开始每 $3$ 行一个块，向下依次取 $31$ 个块，取满就循环回来。
3. 对每个选中的块（中心行 $x$），找三行墙高的**短板** $v = \min(a_{x-1}, a_x, a_{x+1})$，把龙息中心放在第 $v+2$ 列，让这三行的墙一起抬到 $v+3$，也就是把最矮的三行整体推进 $3$ 列。
4. 一轮放完后让虫移动（墙整体塌陷一格），再把起点 $l$ 右移 $3$ 格。

由于每次都是补最短的板，墙的轮廓会始终保持「山峰」形，相邻两行的墙高只差 $0$ 或 $1$，这样虫移动时每行最多只会被啃掉 $1$ 格。

## 正确性：为什么 $\left\lceil \frac{nm}{3} \right\rceil$ 够

设总危险格数（虫可能存在的格子数）为 $\Phi = \sum_{i=1}^{n} (m - a_i)$，初始 $\Phi = nm$，目标 $\Phi = 0$。

每个时刻：

| 过程 | 对 $\Phi$ 的影响 |
|---|---|
| 放 $31$ 个龙息（每个让 $3$ 行推进 $3$ 列） | 减少 $9 \times 31 = 279$ 格 |
| 虫移动（每行最多被啃 $1$ 格） | 增加至多 $n$ 格 |
| 切口处的一点浪费 | 增加至多约 $3$ 格 |

因此每个时刻 $\Phi$ 至少净减少 $279 - n - 3 \ge 3$（$n \le 273$）。$\Phi$ 每时刻至少减少 $3$，初始为 $nm$，所以最多 $\left\lceil \frac{nm}{3} \right\rceil$ 个时刻就能清空。

$n = m = 273$ 时实测 $22873$ 个时刻完成，比上界 $\left\lceil \frac{273^2}{3} \right\rceil = 24843$ 还少 $1970$ 个时刻。

**为什么 $k$ 恰好是 $31$（最少人数）**：每个时刻的净清理量必须为正，即 $9k - n - 3 > 0$，于是 $k > \frac{n+3}{9}$。当 $n \le 273$ 时 $k > 30.67$，故 $k \ge 31$。

## 完整代码（AC）

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=300;
int n,m,a[N],t,k,cn,vis[N];

// 把行号夹到合法中心行 [2, n-1]（n=1 时退化为 1）
inline int clamp(int i){
    return (i < min(n, 2LL) ? min(n, 2LL) : min(i, n-1));
}
// 取模环回后夹到合法行
inline int calc(int i){ return clamp(i % cn); }

signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0); cout.tie(0);
    cin >> n >> m;
    t = (n*m - 1) / 3 + 1;   // 轮数上界 ceil(nm/3)
    k = 31;
    cout << t << ' ' << k << '\n';
    cn = (n + 2) / 3 * 3;    // n 向上对齐到 3 的倍数
    a[0] = a[n+1] = m;       // 边界外视为满墙

    int l = 2;
    for(int rnd = 1; rnd <= t; rnd++){
        int cnt = k;
        memset(vis, 0, sizeof(vis));
        for(int j = l; cnt; j = calc(j + 3)){
            if(vis[j] == cnt) break;   // 转一圈没放任何一块 => 已全满
            vis[j] = cnt;
            int x = calc(j);
            int h = min({a[x-1], a[x], a[x+1]}); // 三行短板
            if(h >= m) continue;                 // 三行都满则跳过
            h = min(h + 2, m - 1);               // 龙息中心列
            h = max(1LL, h);
            cout << max(x, 1LL) << ' ' << h << '\n';
            for(int ii = -1; ii <= 1; ii++)
                a[x + ii] = max(h + 1, a[x + ii]); // 三行墙抬到 h+1
            cnt--;
        }
        while(cnt--) cout << "1 1\n";  // 补满每轮 k 块

        // 虫移动
        int lst = a[0], old = a[0];
        for(int i = 1; i <= n; i++){
            lst = a[i];
            a[i] = max(a[i] - (a[i] < m), 0LL);
            a[i] = min({old, a[i], a[i+1]});
            old = lst;
        }
        l += 3;
        if(l > cn - 1) l = calc(l);
    }
}
```

### 无注释版本（我的原始代码）

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=300;
int n,m,a[N],t,k,cn,vis[N];
inline int clamp(int i){return (i<min(n,2LL)?min(n,2LL):min(i,n-1));}
inline int calc(int i){return clamp(i%cn);}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>m;
	t=(n*m-1)/3+1;k=31;
	cout<<t<<' '<<k<<'\n';
	int l=2;cn=(n+2)/3*3;
	a[0]=a[n+1]=m;
	for(int i=1;i<=t;i++){
		int cnt=k;
		memset(vis,0,sizeof(vis));
		for(int j=l;cnt;j=calc(j+3)){
			if(vis[j]==cnt)break;
			vis[j]=cnt;
			int h=min({a[calc(j)],a[calc(j)-1],a[calc(j)+1]});
			if(h>=m)continue;
			h=min(h+2,m-1);h=max(1LL,h);
			cout<<max(calc(j),1LL)<<' '<<h<<'\n';
			for(int ii=-1;ii<=1;ii++)
			a[calc(j)+ii]=max(h+1,a[calc(j)+ii]);
			cnt--;
		}
		while(cnt--)cout<<1<<' '<<1<<'\n';
		int lst=a[0],old=a[0];
		for(int i=1;i<=n;i++){
			lst=a[i];
			a[i]=max(a[i]-(a[i]<m),0ll);
			a[i]=min({old,a[i],a[i+1]});
			old=lst;
		}
		l+=3;
		if(l>cn-1)l=calc(l);
	}
}
```

## 附录：AI 使用声明

本文的排版、LaTeX 公式规范化与文字润色使用了生成式 AI 辅助；题目的思路、论证与代码由作者独立完成。
