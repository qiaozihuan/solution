由于操作中只删边不加边，连通性具有单调性，容易想到倒做加边，用并查集维护。  
但是多个询问不好做，需要统一处理，考虑整体二分。    
具体地，维护一个并查集，然后对每次询问二分最早合法时间。由于二分的时候需要回退，我们使用带撤销并查集。  

实现上，我们先推出图的终态，然后倒做，在 $[0,d]$ 上二分所有询问的答案。  
对于时间 $[l,r]$ ，按照整体二分的套路，把答案在 $[l,mid]$ 中的询问放到 $[l,mid]$ 组，在 $[mid+1,r]$ 中的询问放到 $[mid+1,r]$ 组，然后递归处理。  

注意带撤销并查集不要路径压缩，以及数组要开大 $\log d$ 倍。      


```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long 
#define pii pair<int,int>
const int N=4000010;
int n,m,d,s,a[N],U[N],V[N];
map<pii,int> p;int del[N];//标记被删除的边
int fa[N],siz[N];
struct Data{int op,u,w;}c[N],st[N];int tp;
struct Query{int x,y,z,id;}q[N];  
int ans[N];

int find(int x){while(fa[x]!=x) x=fa[x];return x;}
void merge(int u,int v){
    u=find(u),v=find(v);if(u==v) return;
    if(siz[u]<siz[v]) swap(u,v);
    st[++tp]={0,v,siz[u]};fa[v]=u;siz[u]+=siz[v];
}
void add(int u,int w){u=find(u);st[++tp]={1,u,siz[u]};siz[u]+=w;}
void roll(int cp){
    while(tp>cp){
        if(st[tp].op==1) siz[st[tp].u]=st[tp].w;
        else{
			int v=st[tp].u,u=fa[v];
            fa[v]=v;siz[u]=st[tp].w;
        }tp--;
    }
}
#define mid ((l+r)>>1)
void solve(int l,int r,vector<int>&qry){  
    if(qry.empty()) return;
    if(l==r){for(int id:qry) ans[q[id].id]=d-l;return;}
    int cp=tp;
    for(int i=l+1;i<=mid;i++){
        if(c[i].op==1) merge(c[i].u,c[i].w);
        else add(c[i].u,c[i].w);
    }
    vector<int> L,R;
    for(int id:qry){
        if(siz[find(q[id].x)]+siz[find(q[id].y)]>=q[id].z) L.push_back(id);
        else R.push_back(id);
    }
    if(c[mid+1].op==1) merge(c[mid+1].u,c[mid+1].w);
    else add(c[mid+1].u,c[mid+1].w);
    
    solve(mid+1,r,R);roll(cp);solve(l,mid,L);
}

signed main(){
    ios::sync_with_stdio(false);cin.tie(NULL);cout.tie(NULL);
    cin>>n>>m>>d>>s;
    for(int i=1;i<=n;i++) cin>>a[i];
    for(int i=1;i<=m;i++){
        cin>>U[i]>>V[i];
        if(U[i]>V[i]) swap(U[i],V[i]);
        p[{U[i],V[i]}]=i;
    }
    for(int i=1;i<=d;i++){
        cin>>c[i].op>>c[i].u>>c[i].w;
        if(c[i].op==1){
            if(c[i].u>c[i].w) swap(c[i].u,c[i].w);
            del[p[{c[i].u,c[i].w}]]=1;
        }
    }
    
    for(int i=1;i<=n;i++) fa[i]=i,siz[i]=a[i];
    for(int i=1;i<=d;i++) if(c[i].op==2) siz[c[i].u]-=c[i].w;
    for(int i=1;i<=m;i++) if(!del[i]) merge(U[i],V[i]);
    reverse(c+1,c+1+d);
    
    int cp0=tp;
    for(int i=1;i<=d;i++){
        if(c[i].op==1) merge(c[i].u,c[i].w);
        else add(c[i].u,c[i].w);
    }
    vector<int> g;
    for(int i=1;i<=s;i++){
        cin>>q[i].x>>q[i].y>>q[i].z;q[i].id=i;
        ans[i]=-1;
        if(siz[find(q[i].x)]+siz[find(q[i].y)]>=q[i].z) g.push_back(i);
    }
    roll(cp0);solve(0,d,g);
    for(int i=1;i<=s;i++) cout<<ans[i]<<'\n';
    return 0;
}
```
