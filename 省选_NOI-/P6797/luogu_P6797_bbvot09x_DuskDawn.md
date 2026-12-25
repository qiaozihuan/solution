感觉现有的 DP 题解都需要跟作者对脑电波，于是决定写一篇不那么意识流的（吧）。

对于所有的数据结构优化 DP，一定有一个朴素做法（废话），且重点应该偏向这里而不是优化。

（以下称每个印第安人了解的范围为一个矩阵，记每个点的危险值为 $a_{i,j}$）

回到本题，套路地设计状态：$F_{i,j,k}$ 表示走到 $(i,j)$ 用了 $k$ 个矩阵。考虑转移：显然有 $F_{i,j,k}=\min\{F_{i-1,j,k},F_{i,j-1,k}\}+a_{i,j}$。

考虑枚举包含这个点的矩阵，那么我们可以选择这个矩阵。记其编号为 $p$，此时我们只需要从 $ax_p-1$ 这一行向下走一步，或者 $ay_p-1$ 这一列向右走一步进入矩阵。在矩阵中移动不需要花费，因此我们需要在从一个 $F$ 值最小的点进入矩阵。那么这一部分的答案就是所有的 $F_{ax_p-1,m,k-1}(m \le j)$ 以及 $F_{n,ay_p-1,k-1}(n \le i)$ 中的最小值。

把上面两部分的答案再取 $\min$ 即可。时间复杂度显然为 $O(nmkw)$，无法接受。

一般这种取最小值转移的都可用线段树、堆之类的数据结构维护。

本题直接用堆维护第二部分的答案。将这部分答案再分为两块，向下进入矩阵和向右进入矩阵。

建两个小根堆，$h1_{i,k}$ 表示第 $i$ 行，用了 $k$ 个矩阵。$h2_{j,k}$ 同理。对于所有能够包含当前点的矩阵 $p$，$h1_{i,k}$ 存储所有的 $F_{i,ay_p-1,k}$（向右），$h2_{j,k}$ 存储所有的 $F_{ax_p-1,j,k}$（向下）。同时，这两个堆还要存储每个 $F$ 对应矩阵的包含范围（这一部分比较难懂，详见代码注释）。每次转移只需要取出堆顶比较即可，这样就省去了一层枚举。

至于如何维护，建立两个数组：$mn_{p,k}$ 表示所有能**向下走**进入矩阵 $p$ 的点对应的 $F$ 的最小值，$mn2_{p,k}$ 同理，不过是**向右走**进入矩阵。每次在转移前先将不包含当前点的矩阵弹出堆，求解完一个 $F_{i,j,k}$ 后更新这两个数组，然后将新的 $mn_{p,k}$ 和 $mn2_{p,k}$ 及其矩阵范围插入对应的堆即可。

总时间复杂度 $O(nmk \log n)$。具体实现及更多细节详见代码。

```cpp
#include <bits/stdc++.h>
#define int long long
#define N 201
#define pii pair<int,int>
#define fi first
#define se second
using namespace std;
int n,m,K,w,ans=LONG_LONG_MAX;
int a[N][N],x[N],y[N],_x[N],_y[N];
int mn[N][N],mn2[N][N],f[N][N][N];
priority_queue<pii,vector<pii>,greater<pii> > h1[N][N],h2[N][N];
//first 存储DP值
//second 存储 当前DP值 对应的点 能进入的矩阵 的范围（拗口。。）
//其实就是假设first存储的是F[i][j][k]，那么second就存储(i,j)能进入的矩阵的范围。但是h1只存储右边界，h2只存储下边界
vector<int> id[N][N],id2[N][N];
//存储每个点能进入的矩阵的编号，这样更新mn时就不用额外枚举
//id是向右进入矩阵，id2是向下
signed main(){
    cin>>n>>m>>K>>w;w=min(w,K);
    for (int i=1;i<=n;i++)
        for (int j=1;j<=m;j++)
            cin>>a[i][j];
    for (int i=1;i<=K;i++){
		cin>>x[i]>>_x[i]>>y[i]>>_y[i];
		if (x[i]==1&&y[i]==1){
            //我们提前把所有左上角在(1,1)的矩阵加入堆，因为这部分矩阵在DP时无法被加入
			for (int j=x[i];j<=_x[i];j++)
				for (int k=0;k<=w;k++)
					h1[j][k].push({0,_y[i]});
			for (int j=y[i];j<=_y[i];j++)
				for (int k=0;k<=w;k++)
					h2[j][k].push({0,_x[i]});
		}
		for (int j=x[i];j<=_x[i];j++)id[j][y[i]-1].push_back(i);
		for (int j=y[i];j<=_y[i];j++)id2[x[i]-1][j].push_back(i);
        //预处理id
	}
    memset(mn,0x3f,sizeof mn);
    memset(mn2,0x3f,sizeof mn2);
    for (int i=1;i<=n;i++)
        for (int j=1;j<=m;j++)
            for (int k=w;k>=0;k--){
                if (i==1&&j==1)f[i][j][k]=a[i][j];
				else if (i==1)f[i][j][k]=a[i][j]+f[i][j-1][k];
				else if (j==1)f[i][j][k]=a[i][j]+f[i-1][j][k];
				else f[i][j][k]=a[i][j]+min(f[i][j-1][k],f[i-1][j][k]);
                //第一部分答案，最简单的转移
				while (h1[i][k-1].size()&&h1[i][k-1].top().se<j)h1[i][k-1].pop();
				while (h2[j][k-1].size()&&h2[j][k-1].top().se<i)h2[j][k-1].pop();
                //如果从某个点进入的矩阵不包含当前点，将其弹出
                if (k){
                    if (h1[i][k-1].size())f[i][j][k]=min(f[i][j][k],h1[i][k-1].top().first);
                    if (h2[j][k-1].size())f[i][j][k]=min(f[i][j][k],h2[j][k-1].top().first);
                    //第二部分答案，直接取出堆顶比较
                }
                for (int p:id[i][j]){
					mn[p][k] = min(mn[p][k],f[i][j][k]);
					h1[i][k].push({mn[p][k],_y[p]});
				}
				for (int p:id2[i][j]){
					mn2[p][k] = min(mn2[p][k], f[i][j][k]);
					h2[j][k].push({mn2[p][k], _x[p]});
				}
                //根据定义更新mn数组并维护堆
            }
    for (int i=0;i<=w;i++)ans=min(ans,f[n][m][i]);
    cout<<ans;
    return 0;
}
```
