官方题解。

## Sub1

考虑枚举排列，对于每个排列差分求出每个位置的覆盖次数。

## Sub2

构造 $p=[1,2,\cdots,n]$ 即可。答案为 $2a_1+2a_n+3\sum\limits_{i=2}^{n-1}a_i$。

:::info[证明]

设 $cnt_i$ 表示 $i$ 位置被多少个区间覆盖；$x_i$ 为左端点在 $[1,i-1]$ 内，右端点在 $[i+1,n]$ 内的区间个数；$y_i$ 为左端点在 $[1,i]$ 内，右端点在 $[i+1,n]$ 内的区间个数。答案为 $\sum\limits_{i=1}^ncnt_ia_i$

由于以 $i$ 位置为端点的区间共有 $2$ 个，所以 $cnt_i=x_i+2$，$y_{i-1}+y_i=2x_i+2$。于是 $cnt_i=\dfrac{y_{i-1}+y_i+2}2$。

将排列 $p$ 相邻两数连边，形成一个环。当 $1\le i\le n-1$ 时，因为环闭合，所以 $y_i$ 为偶数；又因为环连通，所以 $y_i>0$。于是有 $y_i\ge2$。

因此 $cnt_1=cnt_n\ge2$，$2\le i\le n$ 时 $cnt_i\ge3$。即答案下界为 $2a_1+2a_n+3\sum\limits_{i=2}^{n-1}a_i$。

:::

## Sub3

构造 $p=[1,n,2,n-1,3,n-2,\cdots]$ 即可。

:::info[证明]

将 $a_i$ 取负，则问题转化为最大化答案。

$cnt,x,y$ 的定义同上。

由定义，$y_i\le2\min(i,n-i)$。对于我们构造的 $p$，每个 $y_i$ 都可以取到该上界，因为 $[1,i]$ 内的数和 $[i+1,n]$ 内的数交替出现。因此所有 $cnt_i$ 都取到了其可能的最大值。

:::


## Sub4&5

记前缀和为 $s$。则区间和可以转化为 $s_r-s_{l-1}$，其中 $l=\min(p_i,p_{i+1})$，$r=\max(p_i,p_{i+1})$。

设 $d_{p_i}$ 表示数值 $p_i$ 左右有 $0/1/2$ 个数比 $c$ 小。

对于一个位置 $i$，若 $p_i$ 为 $\max$，则其贡献为 $s_{p_i}$；若其为 $\min$，则其贡献为 $-s_{p_i-1}$。那么位置 $i$ 对答案的总贡献为 $d_{p_i}s_{p_i}-(2-d_{p_i})s_{p_i-1}$。

题目即求 $\sum\limits_{i=1}^n(d_{p_i}s_{p_i}-(2-d_{p_i})s_{{p_i}-1})$ 最小值。由于 $p$ 是排列，上式可转化为 $\sum\limits_{i=1}^n(d_is_i-(2-d_i)s_{i-1})$。

记 $t_i=d_i-1$。则题目可转化为最小化 $\sum\limits_{i=1}^nt_i(s_i+s_{i-1})+\sum\limits_{i=1}^n(s_i+s_{i-1})-2\sum\limits_{i=1}^ns_{i-1}=\sum\limits_{i=1}^na_i+\sum\limits_{i=1}^nt_i(s_i+s_{i-1})$。

考虑 $t_i$（$d_i$）需要满足什么条件。

$t_1=-1$，$t_n=1$。由于每一组相邻的数都有一个较小的，$\sum\limits_{i=1}^nd_i=n$，从而有 $\sum\limits_{i=1}^nt_i=0$。

进一步观察可以发现，$t_i$ 的前缀和不大于 $0$。

:::info[证明]
我们可以把 $\min(p_i,p_{i+1})\to\max(p_i,p_{i+1})$ 视为一组括号，则 $d_{p_i}=0$ 相当于 `((`，$d_{p_i}=2$ 相当于 `))`，$d_{p_i}=1$ 相当于 `)(`。于是问题转化为构造长度为 $2n$ 的合法括号串，`((` 处加 $c_i$，`))` 处减 $c_i$，求得到的最小值。

由于 $d_{p_i}=1$ 对于答案和括号串合法性都没有影响，可以把 $d_{p_i}=0$ 视作 `(`，$d_{p_i}=2$ 视作 `)`，$d_{p_i}=1$ 视作 `-`。于是问题转化为构造长度为 $n$ 的括号部分合法的串，`(` 处加 $c_i$，`)` 处减 $c_i$，求得到的最小值。

即 $t_i$ 的前缀和需满足不大于 $0$。
:::

### Sub4

将 $s_i$ 复原为 $\sum\limits_{i=1}^na_i$，计算 $a_i$ 的系数，可将原式化为 $\sum\limits_{i=1}^n(1+\sum\limits_{j=i}^nt_j+\sum\limits_{j=i+1}^nt_j)a_i$。

设 $w_i=\sum\limits_{j=i+1}^nt_j=-\sum\limits_{j=1}^it_j\ge0$。有 $w_1=w_{n-1}=1$，$w_0=w_n=0$，$w_i-w_{i-1}=-t_i\in[-1,1]$。

原式等于 $\sum\limits_{i=1}^n(1+w_i+w_{i-1})a_i$。

设 $dp_{i,j}$ 表示处理完 $i$，且 $w_i=j$ 时的最小答案。初始状态 $dp_{1,1}=2a_1$。

有转移 $dp_{i,j}=\min(dp_{i-1,j-1}+2ja_i,dp_{i-1,j}+(2j+1)a_i,dp_{i-1,j+1}+(2j+2)a_i)$。

答案为 $dp_{n-1,1}+2a_n$。

单组数据时间复杂度 $O(n^2)$。

贴一个 @[irris](/user/419487) 的代码。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int __int128

const int INF = 1e20;
inline void chkmin(int &x, int y) { x = std::min(x, y); }

using namespace std;
inline void read(__int128 &n){
    __int128 x=0,f=1;
    char ch=getchar();
    while(ch<'0'||ch>'9'){
        if(ch=='-') f=-1;
        ch=getchar();
    }
    while(ch>='0'&&ch<='9'){
        x=(x<<1)+(x<<3)+(ch^48);
        ch=getchar();
    }
    n=x*f;
}
inline void print(__int128 n){
    if(n<0){
        putchar('-');
        n*=-1;
    }
    if(n>9) print(n/10);
    putchar(n % 10 + '0');
}

#define MAXN 200001
__int128 f[2][MAXN], a[MAXN];
signed main() {
    int t;read(t);while(t--){
    int n;read(n);
    for (int i = 1; i <= n; ++i) read(a[i]);
        if(n==1){
            print(a[1]);printf("\n");
            continue;
        }
    for(int i=1; i<=n; i++) f[0][i]=f[1][i]=0;
    f[1][1] = 2 * a[1];
    for (int i = 2; i <= n - 1; ++i) {
        auto now = f[i & 1], lst = f[(i & 1) ^ 1];
        for (int j = 1; j <= i; ++j) now[j] = INF;
        for (int j = 1; j <= i - 1; ++j) {
            if (j > 1) chkmin(now[j - 1], lst[j] + a[i] * (2 * j));
            chkmin(now[j], lst[j] + a[i] * (2 * j + 1));
            chkmin(now[j + 1], lst[j] + a[i] * (2 * j + 2));
        }
    }
    print(f[(n - 1) & 1][1] + 2 * a[n]);printf("\n");}
    return 0;
}
```

### 正解

记 $c_i=s_i+s_{i-1}$。我们需要最小化 $\sum\limits_{i=1}^nt_ic_i$，其中 $t_1=-1,t_n=1$，$-1\le t_i\le 1$，且 $t_i$ 前缀和不大于 $0$。

反悔贪心。按顺序遍历所有位置，由于 $t_n=1$，对于每个位置，我们要在满足前缀和为 $-1$ 的情况下，贪心地使答案尽量小。

于是每个位置先贪心地取 $1$，这个时候前缀和就会变成 $0$。所以要把前面（或当前位置）的某一个 $t_i$ 减一。用一个大根堆存一下可以减的位置的 $c_i$，每次把堆顶（即最大的 $c_i$）对应位置 $t_i$ 减一即可。单组数据时间复杂度 $O(n\log n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define pii pair<int,int>

const int N=2e5+2;
int a[N];
int s[N];
int c[N];
priority_queue<pii> q;
int t[N];

signed main(){
	int T;cin>>T;
	while(T--){
		int n;cin>>n;while(!q.empty()) q.pop();
		for(int i=1; i<=n; i++) cin>>a[i],s[i]=s[i-1]+a[i],c[i]=s[i]+s[i-1];
        if(n==1){cout<<a[1]<<"\n";continue;}
        t[1]=-1;
		for(int i=2; i<n; i++){
			t[i]=1;q.push({c[i],i});q.push({c[i],i});
			t[q.top().second]--;q.pop();
		}
        t[n]=1;int ans=s[n];
		for(int i=1; i<=n; i++) ans+=t[i]*c[i];
		cout<<ans<<"\n";
	} 
	return 0;
}
```
