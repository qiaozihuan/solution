因为题目要求编号为 $s$ 的节点**恰好**连了 $k$ 条边的最小生成树权值和 $f(k)$ 最小，所以我们考虑 wqs二分。

然后二分一个斜率 $t$，对于每个与 $s$ 相连的边权值减去 $t$（判断完后要变回去），然后对新图跑最小生成树算法即可。

>  注意：要考虑到函数 $f(k)$ 存在三点共线的情况，因此要么尽量少选与 $s$ 相连的边要么尽量多选与 $s$ 相连的边，以免出现错误。

如果你在判断函数中直接用 `sort` 的话，总时间复杂度是 $O(n\log n\log V)$ 的，正确的做法是将与 $s$ 相连的边和没有与与 $s$ 相连的边分开，跑最小生成树算法前归并排序即可。

对于无解有两种情况：

- 不存在编号为 $s$ 的节点恰好连了 $k$ 条边的生成树。
- 原图不连通。

```cpp
// qwq
#include <bits/stdc++.h>
#define RG register
#define R RG int
using ll=long long;
using namespace std;
struct Edge{
    int u,v,fl;ll w;
    bool operator < (const Edge& b)const
        {return w<b.w;}
};
constexpr int N=1e6+2;
Edge e[N],g[N],s[N];
int m1,m2;
int fa[N],n,m,rt,rtc;
ll sum;
int gf(R x){return fa[x]==x?x:fa[x]=gf(fa[x]);}
void mer(){
    R c=1,i=1,j=1;
    while(i<=m1&&j<=m2){
        if(e[i].w<g[j].w)s[c]=e[i++];
        else s[c]=g[j++];
        c++;
    }
    while(j<=m2)s[c]=g[j++],c++;
    while(i<=m1)s[c]=e[i++],c++;
}
void kru(ll mid){
    for(R i=1;i<=m1;i++)e[i].w-=mid;
    sum=rtc=0;mer();
    for(R i=1;i<=n;i++)fa[i]=i;
    for(R i=1,x,y;i<=m;i++)
        if(gf(x=s[i].u)^gf(y=s[i].v))
            fa[gf(x)]=gf(y),sum+=s[i].w,rtc+=s[i].fl;
    for(R i=1;i<=m1;i++)e[i].w+=mid;
}
int main(){
    R K;cin>>n>>m>>rt>>K;
    for(R i=1,x,y,z;i<=m;i++){
        cin>>x>>y>>z;
        if(x==rt||y==rt)e[++m1]={x,y,1,z};
        else            g[++m2]={x,y,0,z};
    }
    sort(e+1,e+m1+1),sort(g+1,g+m2+1);
    kru(4e9); if(rtc<K){puts("Impossible"),exit(0);}
    kru(-4e9);if(rtc>K){puts("Impossible"),exit(0);}
    ll l=-1e9,r=1e9,ans;
    while(l<=r){
        ll mid=l+r>>1;
        if(kru(mid),rtc<=K)ans=mid,l=mid+1;
        else r=mid-1;
    }
    kru(ans),cout<<sum+(ll)K*ans;
    return 0;
}
```
