原题要求所有六元组 $(I_{\text{boy}},I_{\text{girl}},A_{\text{boy}},A_{\text{girl}},G_{\text{boy}},G_{\text{girl}})$ 的 $\max\{|I_{\text{boy}}-I_{\text{girl}}|,|A_{\text{boy}}-A_{\text{girl}}|,|G_{\text{boy}}-G_{\text{girl}}|\}\oplus I_{\text{boy}}\oplus I_{\text{girl}}\oplus A_{\text{boy}}\oplus A_{\text{girl}}\oplus G_{\text{boy}}\oplus G_{\text{girl}}$，为了方便，我们记 $d_I=I_{\text{boy}}-I_{\text{girl}}$，$d_A=A_{\text{boy}}-A_{\text{girl}}$，$d_G=G_{\text{boy}}-G_{\text{girl}}$。

因为式子的外层套了一个 $\max\{d_I,d_A,d_G\}$，所以式子不好算，那么我们就枚举这个 $\max\{d_I,d_A,d_G\}$，设其为 $x$（$x\in[0,2000]$）。

利用容斥思想，我们把最大值等于 $x$ 变成两个小于等于的条件之差，即：$\{\max(d_I,d_A,d_G)=x\}\iff\{\max(d_I,d_A,d_G)\le x\}\setminus\{\max(d_I,d_A,d_G)\le x-1\}$。

“最大值 $\le x$”等价于三个差值同时 $\le x$（即 $d_I \le x$ 且 $d_A \le x$ 且 $d_G \le x$）；同理，“最大值 $\le x-1$”等价于三个差值同时 $\le x-1$。

接下来要解决的问题是：给定上界 $x$（或 $x-1$），如何快速求：$\sum_{\substack{d_I\le x\\d_A\le x\\d_G\le x}} \big((I_{\text{boy}}\oplus I_{\text{girl}}) \oplus(A_{\text{boy}}\oplus A_{\text{girl}}) \oplus(G_{\text{boy}}\oplus G_{\text{girl}}) \oplus x\big)$

因为外层是加法、内层是异或，可以按二进制位拆位。由于所有数 $\le 2000 < 2^{11}$，只需独立考虑每一个二进制位 $j \in [0,10]$。

定义三个前缀和数组：
- $preI_{x, j, 0/1}$：满足 $|I_{\text{boy}}-I_{\text{girl}}|\le x$，且 $I_{\text{boy}}\oplus I_{\text{girl}}$ 的二进制第 $j$ 位为 $0$（或 $1$）的二元组 $(I_{\text{boy}},I_{\text{girl}})$ 的对数。
- $preA_{x, j, 0/1}$：满足 $|A_{\text{boy}}-A_{\text{girl}}|\le x$，且 $A_{\text{boy}}\oplus A_{\text{girl}}$ 的二进制第 $j$ 位为 $0$（或 $1$）的二元组 $(A_{\text{boy}},A_{\text{girl}})$ 的对数。
- $preG_{x, j, 0/1}$：满足 $|G_{\text{boy}}-G_{\text{girl}}|\le x$，且 $G_{\text{boy}}\oplus G_{\text{girl}}$ 的二进制第 $j$ 位为 $0$（或 $1$）的二元组 $(G_{\text{boy}},G_{\text{girl}})$ 的对数。

预处理方法：
因为值域 $V \le 2000$ 很小，$V^2 = 4 \times 10^6$，直接写两层循环暴力枚举 $(I_{\text{boy}}, I_{girl})$：
1. 算出差值 $d = |I_{\text{boy}}-I_{girl}|$ 和异或值 $v=I_{\text{boy}}\oplus I_{girl}$；
2. 枚举位数 $j \in [0, 10]$，将 $preI_{d,j,(v \gg j)\&1}$ 加 $1$；
3. 枚举完所有点对后，对第一维 $d$ 从 $1$ 到 $V$ 做一次前缀和，即可得到 $|I_{\text{boy}}-I_{girl}|\le x$ 的完整 $preI$ 数组。

$preA$ 和 $preG$ 类似。

有了 $preI,preA,preG$ 之后，对于固定的差值 $x$ 和二进制第 $j$ 位，设：
- $b_I\in\{0,1\}$ 为 $I_{\text{boy}}\oplus I_{\text{girl}}$ 的第 $j$ 位；
- $b_A\in\{0,1\}$ 为 $A_{\text{boy}}\oplus A_{\text{girl}}$ 的第 $j$ 位；
- $b_G\in\{0,1\}$ 为 $G_{\text{boy}}\oplus G_{\text{girl}}$ 的第 $j$ 位；
- $b_x = (x \gg j) \& 1$ 为常数 $x$ 的第 $j$ 位。

只有当这四个位异或起来等于 $1$，即 $b_I\oplus b_A \oplus b_G\oplus b_x=1$ 时，这个六元组才会在第 $j$ 位产生 $2^j$ 的贡献。

直接枚举 $b_I,b_A,b_G \in \{0, 1\}$ 的全部 $2^3=8$ 种组合：
- 若满足 $(b_I\oplus b_A\oplus b_G\oplus b_x)=1$：
  - 根据乘法原理，满足差值全部 $\le x$ 的六元组个数为：$\text{cnt}_{\le x}=preI_{x,j,b_I}\times preA_{x,j,b_A}\times preG_{x,j,b_G}$
  - 满足差值全部 $\le x$ 的六元组个数为：$\text{cnt}_{<x}=preI_{x-1,j,b_I}\times preA_{x-1,j,b_A}\times preG_{x-1,j,b_G}$
  - 两者相减 $(\text{cnt}_{\le x}-\text{cnt}_{<x})$，即为最大值恰好为 $x$ 且该组合下第 $j$ 位异或为 $1$ 的六元组个数，乘上位权 $2^j$ 累加进答案即可。

注意要开 `__int128`。

代码：
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int __int128
inline int read(){
    int x = 0,f = 1;
    char ch = getchar();
    while (ch < '0' || ch > '9'){
        if (ch == '-') f = -1;
        ch = getchar();
    }
    while (ch >= '0' && ch <= '9'){
        x = (x << 1) + (x << 3) + (ch ^ 48);
        ch = getchar();
    }
    x *= f;
    return x;
}
inline void write(int x){
    if (x < 0) putchar('-'),x = -x;
    if (x > 9) write(x / 10);
    putchar(x % 10 + '0');
}
inline void writes(string s){
    for (auto i : s) putchar(i);
}
int T,ui1,ua1,ug1,ui2,ua2,ug2,ans,pre[3][2005][15][2];
void init(int id,int u1,int u2,int maxn){
	for (int i = 0;i <= maxn;i++) memset(pre[id][i],0,sizeof(pre[id][i]));
	for (int i = 0;i <= u1;i++) for (int j = 0;j <= u2;j++) for (int k = 0;k <= 10;k++) pre[id][abs((long long)(i - j))][k][((i ^ j) >> k) & 1]++;
	for (int i = 1;i <= maxn;i++) for (int j = 0;j <= 10;j++){
		pre[id][i][j][0] += pre[id][i - 1][j][0];
		pre[id][i][j][1] += pre[id][i - 1][j][1];
	}
}
void solve(int tc){
	ans = 0;
    ui1 = read();
    ua1 = read();
    ug1 = read();
    ui2 = read();
    ua2 = read();
    ug2 = read();
	init(0,ui1,ui2,max({ui1,ua1,ug1,ui2,ua2,ug2}));
	init(1,ua1,ua2,max({ui1,ua1,ug1,ui2,ua2,ug2}));
	init(2,ug1,ug2,max({ui1,ua1,ug1,ui2,ua2,ug2}));
	for (int i = 0;i <= max({ui1,ua1,ug1,ui2,ua2,ug2});i++) for (int j = 0;j <= 10;j++){
		int bx = (i >> j) & 1,ans1 = 0,ans2 = 0;
		for (int bi = 0;bi <= 1;bi++) for (int ba = 0;ba <= 1;ba++) for (int bg = 0;bg <= 1;bg++) if ((bi ^ ba ^ bg ^ bx) == 1){
			ans1 += pre[0][i][j][bi] * pre[1][i][j][ba] * pre[2][i][j][bg];
			if (i >= 1) ans2 += pre[0][i - 1][j][bi] * pre[1][i - 1][j][ba] * pre[2][i - 1][j][bg];
		}
		ans += (ans1 - ans2) << j;
	}
    writes("Case #");
	write(tc);
    writes(": ");
    write(ans);
    putchar('\n');
}
main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
    T = read();
	for (int i = 1;i <= T;i++) solve(i);
	return 0;
}
```
