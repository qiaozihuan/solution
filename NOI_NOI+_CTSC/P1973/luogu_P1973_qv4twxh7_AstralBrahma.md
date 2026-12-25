挺好的题。

考虑去发现一些性质，看到 $n\le 200$ 的限制，基本上就会往图论建模或者动态规划的方向去思考，感觉图论建模是理论可做的，但是没有仔细思考，考虑动态规划。

一个比较自然的切入点是，考虑具体的情形，即对于某一个活动 $i$，我把它放到了 A 会场带来的影响是什么。不难发现，所有与活动 $i$ 有交的活动，要么是放在 A 会场，要么就不选了（此处我们将一个活动看成两口都开的区间）。也就是说最终选择的活动一定是一大块一大块那种连续块，然后各自之间是断开的这种形式。

假设说现在我们已经完成了划分，那么一个比较显然的贪心策略就是，为了保证最后的答案尽可能的大，我们肯定是跳着选的。即一块 A，一块 B 的方式。

那么就可以考虑动态规划了。考虑去计算划分的方式。

一个比较显然的方式是我们考虑去确定当前最后一个连通块的右边界，然后去枚举左边界，这样就得到了一个区间，考虑计算这个区间的贡献，同时分类讨论这个区间放到 A 会场还是 B 会场即可。具体的，我们令 $f_{r,k,0}$ 表示当前的右端点在 $r$，会场 A 已经放了 $k$ 个活动了，最后一个连通块归属于 A 会场的时候，B 会场最多能安排到多少个活动。$f_{r,k,1}$ 同理，最后一个连通块归属于 B 会场。

那么很显然，对于 $f_{r,k,0}$ 而言，有：

$$f_{r,k,0}=\max_{l<r} f_{l,k-cnt_{l,r},1}$$

其中 $cnt_{l,r}$ 表示区间 $[l,r]$ 的贡献。

对于 $f_{r,k,1}$ 而言，有：

$$f_{r,k,1}=\max_{l<r} f_{l,k,0}+cnt_{l,r}$$

不难发现这样是 $\cal O(n^3)$ 的，也就是说，可以过 $40$ 分（但是我也不知道为什么这样写只有 $39$ 分）。

然后考虑后面固定的部分。同样的，一个自然的想法也是去枚举包含这个固定活动的区间，那么此时左右两端其实就是两个第一问的问题，考虑预处理即可。

思考一下此处的时间复杂度，不难发现，最外层是有 $\cal O(n)$ 次询问，然后每次询问需要花 $\cal O(n^2)$ 的时间去枚举区间，然后又需要用 $\cal O(n^2)$ 的时间去枚举左右区间的 $k$ 值，那么整体就是 $\cal O(n^5)$ 的。可以有 $58$ 分。

:::info[Code]
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int MAXN=410;
const ll INF=4e18;
int n,m;
struct Node{ll s,e;}a[MAXN];
ll cnt[MAXN][MAXN],val[MAXN];
ll f[MAXN][MAXN][2],g[MAXN][MAXN][2];
namespace yixing{
    inline int get_id(int x){return lower_bound(val+1,val+m+1,x)-val;}
    inline void Main(){
        cin>>n;
        for (int i=1;i<=n;i++){
            ll s,t;cin>>s>>t;
            a[i]={s,s+t};
            val[++m]=s,val[++m]=s+t;
        }
        sort(val+1,val+m+1);
        m=unique(val+1,val+m+1)-val-1;
        for (int l=1;l<=m;l++)for (int r=l+1;r<=m;r++)for (int i=1;i<=n;i++)if (val[l]<=a[i].s&&a[i].e<=val[r])cnt[l][r]++;
        for (int i=1;i<=m;i++)for (int j=0;j<=n;j++)f[i][j][0]=f[i][j][1]=g[i][j][0]=g[i][j][1]=-INF;
        f[1][0][0]=f[1][0][1]=0;
        for (int r=2;r<=m;r++){
            for (int l=1;l<r;l++){
                int w=cnt[l][r];
                for (int j=0;j<=n;j++){
                    if (f[l][j][1]>=0&&j+w<=n)f[r][j+w][0]=max(f[r][j+w][0],f[l][j][1]);
                    if (f[l][j][0]>=0)f[r][j][1]=max(f[r][j][1],f[l][j][0]+w);
                }
            }
        }
        ll ans=0;
        for (int j=0;j<=n;j++){
            if (f[m][j][0]>=0)ans=max(ans,min(1ll*j,f[m][j][0]));
            if (f[m][j][1]>=0)ans=max(ans,min(1ll*j,f[m][j][1]));
        }
        cout<<ans<<"\n";
        g[m][0][0]=g[m][0][1]=0;
        for (int l=m-1;l>=1;l--){
            for (int r=l+1;r<=m;r++){
                int w=cnt[l][r];
                for (int j=0;j<=n;j++){
                    if (g[r][j][1]>=0&&j+w<=n)g[l][j+w][0]=max(g[l][j+w][0],g[r][j][1]);
                    if (g[r][j][0]>=0)g[l][j][1]=max(g[l][j][1],g[r][j][0]+w);
                }
            }
        }
        if (n>40){
            for (int i=1;i<=n;i++)cout<<0<<"\n";
            return;
        }
        for (int id=1;id<=n;id++){
            int si=get_id(a[id].s),ei=get_id(a[id].e);
            int res=0;
            for (int l=1;l<=si;l++){
                for (int r=ei;r<=m;r++){
                    int w=cnt[l][r];
                    for (int x=0;x<=n;x++){
                        if (f[l][x][1]<0)continue;
                        for (int y=0;y<=n;y++){
                            if (g[r][y][1]<0)continue;
                            int A=x+y+w,B=f[l][x][1]+g[r][y][1];
                            res=max(res,min(A,B));
                        }
                    }
                    for (int x=0;x<=n;x++){
                        if (f[l][x][0]<0)continue;
                        for (int y=0;y<=n;y++){
                            if (g[r][y][0]<0)continue;
                            int A=x+y,B=f[l][x][0]+g[r][y][0]+w;
                            res=max(res,min(A,B));
                        }
                    }
                }
            }
            cout<<res<<"\n";
        }
    }
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    yixing::Main();
    return 0;
}
```
:::

考虑继续优化。

首先，你可以发现，这个状态的 $0/1$ 是无用的，可以直接丢了。

其次就是，这个答案貌似是具有传递性的，也就是说，对于一个固定右边界 $i$，考虑其 $f_{i,j}$ 的答案，一定是可以平移至 $f_{i,j-1}$ 的，换言之，在 A 会场选择 $j$ 个的时候，B 会场最多可以选择 $f_{i,j}$ 个。现在 A 会场舍弃了一场活动，那么 B 会场也是至少可以选择 $f_{i,j}$ 个活动的，也就是说可以有 $f_{i,j}=\max(f_{i,j},f_{i,j+1})$，$g$ 同理。

那么这样就会带来一个极其好的性质，就是 $f_{i,k}$ 它是在 $i$ 不变的前提下，是随着 $k$ 的增大，单调不增的，$g$ 同理。

基于此，我们可以去尝试优化一下。我们仍然考虑一个固定的区间 $[l,r]$，我们若把这个区间全部都划分给 A，然后记录左右两侧 A 会场的活动数量是 $x,y$，那么 A 会场的活动数量应该是 $x+y+cnt_{l,r}$，B 会场的活动数量应该是 $f_{l,x}+g_{r,y}$（此时的 A 会场和 B 会场已经等价了，所以说不需要分类讨论）那么当前的 $x,y$ 带来的贡献就是 $\min (x+y+cnt_{l,r},f_{l,x}+g_{r,y})$，区间 $[l,r]$ 的答案就是：

$$\max_{x,y}\min (x+y+cnt_{l,r},f_{l,x}+g_{r,y})$$

我们记录这个为 $h_{l,r}$。如果可以处理出来这个，那么对于一个固定的活动，其答案就是 $ans=\max_{l,r} h_{l,r}$ 其中 $l\le s_i$，$r\ge e_i$。

因此，我们现在的目光就应该是去思考这个 $h_{l,r}$ 如何求解。

考虑 $x+y+cnt_{l,r}$ 以及 $f_{l,x}+g_{r,y}$ 的变化趋势。

我们固定 $l,r,x$，观察 $y$ 的变化导致的影响，具体的，我们令 $Q(y)=x+y+cnt_{l,r}$，$P(y)=f_{l,x}+g_{r,y}$。很显然，随着 $y$ 的增大，$Q(y)$ 一定是递增的，而因为 $g_{r,y}$ 在 $r$ 保持不变的前提下，是随着 $y$ 的变化单调不增的，因此 $P(y)$ 就是单调不增的，那么对于二者取 $\min$ 这样的一个函数，大致就应该是一个凸函数的状物，答案应该就是在峰处。

同时，注意到 $x$ 的增大，带来的影响也是一样的，都是往中间靠拢。因此就可以直接双指针，做到 $\cal O(n)$，然后外层再用 $\cal O(n^2)$ 取枚举区间 $[l,r]$，整体的时间复杂度就是 $\cal O(n^3)$ 的。

$cnt_{l,r}$ 是好求的，此处就不多赘述了。

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int MAXN=410;
const ll INF=4e18;
int n,m;
struct Node{ll s,e;}a[MAXN];
ll cnt[MAXN][MAXN],val[MAXN];
ll f[MAXN][MAXN],g[MAXN][MAXN],h[MAXN][MAXN];
namespace yixing{
    inline int get_id(int x){return lower_bound(val+1,val+m+1,x)-val;}
    inline ll calc(int l,int r,int x,int y){return min(x+y+cnt[l][r],f[l][x]+g[r][y]);}
    inline void Main(){
        cin>>n;
        for (int i=1;i<=n;i++){
            ll s,t;cin>>s>>t;
            a[i]={s,s+t};
            val[++m]=s,val[++m]=s+t;
        }
        sort(val+1,val+m+1);
        m=unique(val+1,val+m+1)-val-1;
        for (int l=1;l<=m;l++)for (int r=l+1;r<=m;r++)for (int i=1;i<=n;i++)if (val[l]<=a[i].s&&a[i].e<=val[r])cnt[l][r]++;
        for (int i=1;i<=m;i++)for (int j=0;j<=n;j++)f[i][j]=g[i][j]=-INF;
        f[1][0]=0;
        for (int r=2;r<=m;r++){
            for (int l=1;l<r;l++){
                int w=cnt[l][r];
                for (int j=0;j<=n;j++){
                    if (f[l][j]>=0&&j+w<=n)f[r][j+w]=max(f[r][j+w],f[l][j]);
                    if (f[l][j]>=0)f[r][j]=max(f[r][j],f[l][j]+w);
                }
            }
        }
        ll ans=0;
        for (int j=0;j<=n;j++){
            if (f[m][j]>=0)ans=max(ans,min(1ll*j,f[m][j]));
            if (f[m][j]>=0)ans=max(ans,min(1ll*j,f[m][j]));
        }
        cout<<ans<<"\n";
        g[m][0]=0;
        for (int l=m-1;l>=1;l--){
            for (int r=l+1;r<=m;r++){
                int w=cnt[l][r];
                for (int j=0;j<=n;j++){
                    if (g[r][j]>=0&&j+w<=n)g[l][j+w]=max(g[l][j+w],g[r][j]);
                    if (g[r][j]>=0)g[l][j]=max(g[l][j],g[r][j]+w);
                }
            }
        }
        for (int i=1;i<=m;i++)for (int j=n-1;j>=1;j--)f[i][j]=max(f[i][j],f[i][j+1]),g[i][j]=max(g[i][j],g[i][j+1]);
        for (int l=1;l<=m;l++){
            for (int r=1;r<=m;r++){
                int y=n;
                for (int x=0;x<=n;x++){
                    while (y>0&&calc(l,r,x,y)<=calc(l,r,x,y-1))y--;
                    h[l][r]=max(h[l][r],calc(l,r,x,y));
                }
            }
        }
        for (int id=1;id<=n;id++){
            int si=get_id(a[id].s),ei=get_id(a[id].e);
            ll res=0;
            for (int l=1;l<=si;l++)for (int r=ei;r<=m;r++)res=max(res,h[l][r]);
            cout<<res<<"\n";
        }
    }
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    yixing::Main();
    return 0;
}
```
