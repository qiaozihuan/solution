## 分析

改成人类的语言就是找两点路径上的最长不降子序列咯。

注意到值域很小啊，直接暴力树剖？

## 思路

线段数上给每个区间维护 $ts1_{i,j}$ 表示值从 $i$ 到 $j$ 的不降序列的最长，$ts2_{i,j}$ 表示不增的最长，合并暴力合并。

起点到 $\operatorname{LCA}$ 用 $ts1$，$\operatorname{LCA}$ 到终点用 $ts2$。

## 代码

实现上有一些技巧：

- 由于 $ts1$ 里 $i\le j$，$ts2$ 里 $i\ge j$ 所有可以直接存一个数组里。
- 实际上求 $\operatorname{LCA}$ 到起点终点写起来会更舒服。

代码如下，很清晰不写注释了：

```
#include<iostream>
#include<cstdio>
#define ll long long
using namespace std;
struct edge
{
    ll q,z,b,xg;
}ed[60005];
ll dfn[30005],w[30006],diq[30005],fa[30005],
ding[30005],gs[30005],zz[30005],sd[30005],dd[30005],db;
void fjq(ll q,ll z,ll b){
    ed[++db]={q,z,b,dd[q]},dd[q]=db;
}
struct zuat
{
    ll a[5][5];
    zuat operator+(const zuat &c)const{
        zuat re;
        for(ll i=0;i<5;i++){
            for(ll j=0;j<=i;j++){
                re.a[i][j]=0;
                for(ll k=j;k<=i;k++){
                    re.a[i][j]=max(re.a[i][j],a[i][k]+c.a[k][j]);
                }
            }
            for(ll j=i;j<5;j++){
                re.a[i][j]=0;
                for(ll k=i;k<=j;k++){
                    re.a[i][j]=max(re.a[i][j],a[i][k]+c.a[k][j]);
                }
            }
        }
        return re;
    }
}ccc;

struct xds
{
    ll l,r;
    zuat t;
}yd[300005];
void js(ll b,ll l,ll r){
    yd[b]={l,r};
    if(l==r){
        for(ll i=0;i<=diq[w[l]];i++){
            for(ll j=diq[w[l]];j<5;j++){
                yd[b].t.a[i][j]=
                yd[b].t.a[j][i]=1;

            }
        }
        return;
    }
    ll mid=(l+r)>>1;
    js(b<<1,l,mid),js(b<<1|1,mid+1,r);
    yd[b].t=yd[b<<1].t+yd[b<<1|1].t;
    return;
}
zuat cx(ll b,ll x,ll y){
    if(yd[b].l>=x&&yd[b].r<=y){
        return yd[b].t;
    }
    ll lz=b<<1,rz=lz|1;
    if(yd[lz].r>=y)return cx(lz,x,y);
    if(yd[lz].r<x)return cx(rz,x,y);
    return cx(lz,x,y)+cx(rz,x,y);
}
ll n,m;
void dfs1(ll root,ll faa){
    gs[root]=1,sd[root]=sd[faa]+1;
    fa[root]=faa;
    for(ll i=dd[root];i;i=ed[i].xg){
        ll to=ed[i].z;
        if(to==faa)continue;
        diq[to]=ed[i].b;
        dfs1(to,root);
        gs[root]+=gs[to];
        if(gs[to]>gs[zz[root]])zz[root]=to;
    }
}
ll cnt;
void dfs2(ll root,ll d){
    ding[root]=d;
    dfn[root]=++cnt,w[cnt]=root;
    if(zz[root]){
        dfs2(zz[root],d);
    }
    for(ll i=dd[root];i;i=ed[i].xg){
        ll to=ed[i].z;
        if(dfn[to])continue;
        dfs2(to,to);
    }
    return;
}
int main(){
    scanf("%lld",&n);
    ll aa,bb,cc;
    for(ll i=1;i<n;i++){
        scanf("%lld%lld%lld",&aa,&bb,&cc);
        cc--;
        fjq(aa,bb,cc),fjq(bb,aa,cc);

    }
    dfs1(1,0);
    dfs2(1,1);
    js(1,1,n);
    scanf("%lld",&m);
    while(m--){
        scanf("%lld%lld",&aa,&bb);
        zuat a=ccc,b=ccc;
        while(ding[aa]!=ding[bb]){
            if(sd[ding[aa]]<sd[ding[bb]]){
                b=cx(1,dfn[ding[bb]]+(ding[bb]==1?1:0),dfn[bb])+b;
                bb=fa[ding[bb]];
            }
            else{
                a=cx(1,dfn[ding[aa]]+(ding[aa]==1?1:0),dfn[aa])+a;
                aa=fa[ding[aa]];
            }
        }
        if(sd[aa]<sd[bb]){
            b=cx(1,dfn[aa]+1,dfn[bb])+b;
        }
        else if(aa!=bb){
            a=cx(1,dfn[bb]+1,dfn[aa])+a;
        }
        ll ans=0;
        for(ll k=0;k<5;k++){
            for(ll i=0;i<=k;i++){
                for(ll j=k;j<5;j++){
                    ans=max(ans,a.a[k][i]+b.a[k][j]);
                }
            }
        }
        printf("%lld\n",ans);
    }
    return 0;
}
```
