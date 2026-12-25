这题真有紫？？？这题真有紫？？？这题真有紫？？？这题真有紫？？？这题真有紫？？？这题真有紫？？？这题真有紫？？？这题真有紫？？？这题真有紫？？？这题真有紫？？？这题真有紫？？？这题真有紫？？？

---

建立一颗以 $1$ 为根的二叉树，$i$ 点的父亲是 $\lfloor \frac{i}{2}\rfloor$。定义 $1$ 节点的深度是 $0$，对于每个点 $x$，要保证自己任意往下走 $k$ 步所经过点的点权和（包括自己）是 $m$ 的倍数。

将所有点权对 $m$ 取模，下文的点权相等表示两点在模 $m$ 的情况下同余。

对于任意 $i$，认为其与 $\lfloor\frac{i}{2^{k+1}}\rfloor$ 属于同一**类**。如果一个类中编号最小的点为 $x$ 则称该类为第 $x$ 类。容易发现，有且仅有 $2^{k+1}-1$ 种不同的类且每一类内的所有点的点权必须相等。在这种情况下，如果 $1 \sim 2^{k+1}-1$ 号点构成的子树能满足任意一条从**根**节点出发到**叶子**节点的链点权和是 $0$，则整颗树都满足需求，因为 $1 \sim 2^{k+1}-1$ 号点分别对应第 $1 \sim 2^{k+1}-1$ 类。

尝试通过 dp 求出满足上述条件的代价。定义 $f_{i,j}$ 表示第 $i$ 类中使所有**初始**点权为 $j$ 的点的点权增加 $1$ 所需的代价，$g_{i,j}$ 为使第 $i$ 类中的所有点的点权都变为 $j$ 的代价。这两个都可以在 $O(2^{k}m^2)$ 内处理完。

$1 \sim 2^{k+1}-1$ 号点可以分别代表第 $1 \sim 2^{k+1}-1$ 类，可以仅在这棵子树上做 dp。定义 $h_{i,j}$ 表示使满足从 $i$ 号点出发到达任意叶子节点的链的点权和为 $j$ 所需的最小代价。对于一个点，$2\times i$ 为其左子节点，$2 \times i+1$ 为其右子节点。转移如下：

$$
h_{i,j} = \min_{p=0}^{m-1} h_{2\times i,p}+h_{2\times i+1,p}+g_{i,j-p}
$$

答案即 $h_{1,0}$。

最后再考虑一下初始状态就行了。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define ull unsigned long long
#define N 10000010
#define INF 0x3f3f3f3f3f3f3f3fll
#define lowbit(x) (x&-x)
#define pii pair<int,int>
#define cpx complex<double>
#define poly vector<ll>
int a[N],b[N],n,m,k,T,lg[N];
// 题面给的奇奇怪怪的东西
unsigned int SA, SB, SC;int p, A, B;
unsigned int rng61(){
	SA ^= SA << 16;
	SA ^= SA >> 5;
	SA ^= SA << 1;
	unsigned int t = SA;
	SA = SB;
	SB = SC;
	SC ^= t ^ SA;
	return SC;
}
void gen(){
	scanf("%d%d%d%d%u%u%u%d%d", &n, &k, &m, &p, &SA, &SB, &SC, &A, &B);
	for(int i = 1; i <= p; i++)scanf("%d%d", &a[i], &b[i]);
	for(int i = p + 1; i <= n; i++){
		a[i] = rng61() % A + 1;
		b[i] = rng61() % B + 1;
	}
}
// 自己开数组
ll f[2058][210],g[2058][210],h[2058][210];

// 主函数
int main(){
    for(int i = 2;i < N;++i)lg[i] = lg[i>>1] + 1;scanf("%d",&T);
    while(T--){gen();++k;
        int s = (1<<k);
        for(int i = 1;i < s;++i){
            for(int j = 0;j < m;++j){
                f[i][j] = g[i][j] = 0;
                h[i][j] = INF;
            }
        }
        for(int i = 1;i <= n;++i){
            int bel = (i>>(lg[i]/k*k));a[i] %= m;
            f[bel][a[i]] += b[i];
        }
        for(int i = 1;i < s;++i){
            for(int j = 0;j < m;++j){
                for(int k = 0;k < m;++k){
                    int len = (k-j+m);if(len >= m)len -= m;
                    g[i][k] += len*f[i][j];
                }
            }
        }
        for(int i = s-1;i >= 1;--i){
            if(lg[i] == k-1){
                for(int j = 0;j < m;++j)h[i][j] = g[i][j];
                continue;
            }
            int lq = (i<<1),rq = (i<<1|1);
            for(int j = 0;j < m;++j){// 上一个
                for(int p = 0;p < m;++p){// 和
                    int v = (p-j+m);if(v >= m)v -= m;
                    h[i][p] = min(h[i][p],h[lq][j]+h[rq][j]+g[i][v]);
                }
            }
        }
        cout << h[1][0] << '\n';
    }
    return 0;
}
```
