口胡 4 分钟，调题 4 小时。

如何提升代码能力？

---

有最大权值限制，一眼 Kruskal 重构树。

之后的问题变成带修子树内颜色种类数。

肯定需要先树剖一遍压扁成区间问题。

然后就变成带修区间颜色种数。

鉴定为【模板】带修莫队，后面忘了。

时间复杂度 $O(N^{\frac53})$，其中 $N=nm$ 是地图大小。

~~代码正在写。~~

写完了，怎么这么难写。

```cpp
#include<bits/stdc++.h>
#define int long long
#define N 50005
using namespace std;
int kuai;
int a[N],b[N<<1];
int n,m,Q;
int ID(int x,int y){
    return (x-1)*m+y;
}
struct fish{
    int u,v,w;
};
bool cmp(fish x,fish y){
    return x.w<y.w;
}
vector<fish>ev;
int fa[N<<1];
int find(int x){
    return x==fa[x]?x:fa[x]=find(fa[x]);
}
vector<int>ve[N<<1];
int f[N<<1];
int l[N<<1];
int r[N<<1];
int dfn[N<<1],dfnn;
int ta[N<<1],ta2[N<<1];
int fath[25][N<<1];
void dfs(int x){
    dfn[x]=++dfnn;
    ta2[dfnn]=ta[dfnn]=b[x];
    l[x]=dfnn;
    for(int i:ve[x])dfs(i),fath[0][i]=x;
    r[x]=dfnn;
}
int ans[N<<1];
struct que{
    int l,r,t,id;
};
struct update{
    int id,x,y;
};
bool pmc(que x,que y){
    if(x.l/kuai!=y.l/kuai)return x.l<y.l;
    if(x.r/kuai!=y.r/kuai)return x.r<y.r;
    return x.t<y.t;
}
int t[N];
int flc;
void ins(int x){
    if(x<=0)return;
    if(t[x]==0)flc++;
    t[x]++;
}
void del(int x){
    if(x<=0)return;
    t[x]--;
    if(t[x]==0)flc--;
}
int L=1,R=0,T=0;
void Upd(update x){
    if(x.id>=L&&x.id<=R){
        del(x.x);
        ins(x.y);
    }
    ta[x.id]=x.y;
}
signed main(){
    cin>>n>>m>>Q;
    for(int i=1;i<=n;i++)
    for(int j=1;j<=m;j++){
        int id=ID(i,j);
        cin>>a[id];
        f[id]=a[id];
    }
    for(int i=1;i<=n;i++)
    for(int j=1;j<=m;j++){
        int id=ID(i,j);
        cin>>b[id];
    }
    for(int i=1;i<=n;i++)
    for(int j=1;j<m;j++)
    ev.push_back({ID(i,j),ID(i,j+1),max(a[ID(i,j)],a[ID(i,j+1)])});
    for(int i=1;i<n;i++)
    for(int j=1;j<=m;j++)
    ev.push_back({ID(i,j),ID(i+1,j),max(a[ID(i,j)],a[ID(i+1,j)])});
    sort(ev.begin(),ev.end(),cmp);
    n=n*m;
    for(int i=1;i<=n+n;i++)fa[i]=i;
    for(int i=n+1;i<=n+n;i++)b[i]=-1;
    for(fish i:ev){
        if(find(i.u)==find(i.v))continue;
        i.u=find(i.u);
        i.v=find(i.v);
        n++;
        ve[n].push_back(i.u);
        ve[n].push_back(i.v);
        fa[i.u]=n;
        fa[i.v]=n;
        f[n]=i.w;
    }
    dfs(n);
    for(int i=1;i<=20;i++)
    for(int j=1;j<=n;j++)
    fath[i][j]=fath[i-1][fath[i-1][j]];
    vector<update>upd;
    vector<update>und;
    vector<que>q;
    upd.push_back({-1,-1,-1});
    und.push_back({-1,-1,-1});
    for(int i=1;i<=Q;i++){
        ans[i]=-1;
        int op;
        cin>>op;
        int x,y;
        cin>>x>>y;
        int id=ID(y,x);
        if(op==1){
            int p;
            cin>>p;
            upd.push_back({dfn[id],ta2[dfn[id]],p});
            und.push_back({dfn[id],p,ta2[dfn[id]]});
            ta2[dfn[id]]=p;
        }else{
            int x;
            cin>>x;
            for(int j=20;j>=0;j--)
            if(fath[j][id]&&f[fath[j][id]]<=x)
            id=fath[j][id];
            if(f[id]<=x)q.push_back({l[id],r[id],upd.size()-1,i});
            else ans[i]=0;
        }
    }
    kuai=max((int)pow(n,2.0/3),10ll);
    sort(q.begin(),q.end(),pmc);
    for(que i:q){
        while(L>i.l)L--,ins(ta[L]);
        while(R<i.r)R++,ins(ta[R]);
        while(T<i.t)T++,Upd(upd[T]);
        while(L<i.l)del(ta[L]),L++;
        while(R>i.r)del(ta[R]),R--;
        while(T>i.t)Upd(und[T]),T--;
        ans[i.id]=flc;
    }
    for(int i=1;i<=Q;i++)
    if(ans[i]!=-1)cout<<ans[i]<<'\n';
    return 0;
}
// 那时，背后的森林传来啪沙啪沙的声响。
// 回过头，我看到树枝上的雪掉到地上。
// 树木在纯白的世界中轻轻摆头，慢慢将绿意带回这个世界。
// 接下来雪会渐渐消失。
// 但是——

//「好像还需要一段时间呢。」

// 听了我的话，她缓缓摇头，对我微笑。
//「就快了喔。」

// #94 Ending
```

upd：原代码有误，问题见评论……
