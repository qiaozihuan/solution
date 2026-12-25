## 前言

口胡两分钟，调试两小时。

## Solution

注意到 $L$ 是固定且互不相同的，考虑根据 $L$ 建出来整个矩阵的 Kruskal 重构树状的东西。

具体地，从小到大激活每一个 $L_{i,j}$，尝试连接其四个方向的边，若存在点与其不连通且已被激活，则修改对应的父节点。

现在的树上每个点有颜色 $P_{i,j}$。

---

随后你发现，操作 $1$ 就变成了单点改颜色，操作 $2$ 就变成了子树数颜色，显然可以变成区间数颜色。

天啊。这个是带修莫队模板题。

然后你就做完了。

## Code

:::success[代码]
```cpp
#include<bits/stdc++.h>
#define inf 0x3f3f3f3f
#define infll 0x3f3f3f3f3f3f3f3fll
#define uint unsigned int
#define ulong unsigned long
using namespace std;

struct discrete{
    vector<int> v;
    void insert(int x){v.push_back(x);}
    void init(){sort(v.begin(),v.end()),v.erase(unique(v.begin(),v.end()),v.end());}
    int getid(int x){return (int)(lower_bound(v.begin(),v.end(),x)-v.begin()+1);}
    int getid_ub(int x){return (int)(upper_bound(v.begin(),v.end(),x)-v.begin());}
    int getori(int x){return v[x-1];}
    void clear(){v.clear();}
    int size(){return (int)v.size();}
}disc;

int n,m,qc;
int rkp[50010];

int getid(int x,int y){return (x-1)*m+y;}
pair<int,int> getpos(int id){return {(id-1)/m+1,(id-1)%m+1};}

int ufa[50010];
static inline int ufind(int x){while(x!=ufa[x]) x=ufa[x]=ufa[ufa[x]];return x;}
static inline bool usame(int x,int y){return ufind(x)==ufind(y);}
static inline void umerge(int x,int y){ // x(son) -> y(fa)
    x=ufind(x),y=ufind(y);
    if(x!=y) ufa[x]=y;
}

int fa[50010],a[50010],b[50010];
vector<int> g[50010];

int siz[50010],dfn[50010],rnk[50010],dfn_cnt;
int kfa[50010][16];
void dfs(int x,int p=0){
    siz[x]=1,rnk[dfn[x]=++dfn_cnt]=x,kfa[x][0]=p;
    for(int i=1;i<16;i++) kfa[x][i]=kfa[kfa[x][i-1]][i-1];
    for(int y:g[x]) dfs(y,x),siz[x]+=siz[y];
}

struct operations{
    int type;
    int x,v,id;
}qr[100010];

struct modifies{
    int x,v;
}md[100010];int mcnt;

struct queries{
    int time;
    int l,r,id;
}q[100010];int qcnt;

const int B=1400;
int belong[50010];

int bkt[50010],ans;

void add(int pos){ans+=!bkt[a[rnk[pos]]]++;}
void remove(int pos){ans-=!--bkt[a[rnk[pos]]];}
void usemodify(int t,int nowl,int nowr){
    if(nowl<=dfn[md[t].x]&&dfn[md[t].x]<=nowr) remove(dfn[md[t].x]);
    swap(md[t].v,a[md[t].x]);
    if(nowl<=dfn[md[t].x]&&dfn[md[t].x]<=nowr) add(dfn[md[t].x]);
}

int Ans[100010];

int main(){
    cin.tie(0)->sync_with_stdio(false);
    
    cin>>n>>m>>qc;

    for(int i=1;i<=n*m;i++) cin>>b[i],disc.insert(b[i]);
    for(int i=1;i<=n*m;i++) cin>>a[i];
    disc.init();
    for(int i=1;i<=n*m;i++) b[i]=disc.getid(b[i]),rkp[b[i]]=i;

    for(int i=1;i<=n*m;i++) ufa[i]=i;
    for(int val=1;val<=n*m;val++){
        int pos=rkp[val];
        auto [x,y]=getpos(pos);
        if(x>1&&b[getid(x-1,y)]<val&&!usame(getid(x-1,y),pos)) fa[ufind(getid(x-1,y))]=pos,umerge(getid(x-1,y),pos);
        if(x<n&&b[getid(x+1,y)]<val&&!usame(getid(x+1,y),pos)) fa[ufind(getid(x+1,y))]=pos,umerge(getid(x+1,y),pos);
        if(y>1&&b[getid(x,y-1)]<val&&!usame(getid(x,y-1),pos)) fa[ufind(getid(x,y-1))]=pos,umerge(getid(x,y-1),pos);
        if(y<m&&b[getid(x,y+1)]<val&&!usame(getid(x,y+1),pos)) fa[ufind(getid(x,y+1))]=pos,umerge(getid(x,y+1),pos);
    }

    int root=0;
    for(int i=1;i<=n*m;i++) if(!fa[i]) root=i;
    else g[fa[i]].push_back(i);
    dfs(root);

    a[0]=b[0]=inf;
    for(int i=1;i<=qc;i++) Ans[i]=-1;
    for(int i=1;i<=qc;i++){
        int opt,r,c,v;cin>>opt>>c>>r>>v;
        int x=getid(r,c);
        if(opt==1) md[++mcnt]={x,v};
        else if(opt==2){
            v=disc.getid_ub(v);
            if(b[x]>v) Ans[i]=0;
            else{
                for(int j=15;j>=0;j--) if(b[kfa[x][j]]<=v) x=kfa[x][j];
                q[++qcnt]={mcnt,dfn[x],dfn[x]+siz[x]-1,i};
            }
        }
    }
    for(int i=1;i<=n*m;i++) belong[i]=(i-1)/B+1;

    sort(q+1,q+1+qcnt,[&](queries x,queries y){
        if(belong[x.l]!=belong[y.l]) return belong[x.l]<belong[y.l];
        else if(belong[x.r]!=belong[y.r]) return belong[x.r]<belong[y.r];
        else if(belong[x.r]&1) return x.time<y.time;
        else return x.time>y.time;
    });

    int nowl=1,nowr=0,nowt=0;
    for(int p=1;p<=qcnt;p++){
        auto [ptime,pl,pr,pid]=q[p];

        while(nowr<pr) add(++nowr);
        while(pl<nowl) add(--nowl);
        while(pr<nowr) remove(nowr--);
        while(nowl<pl) remove(nowl++);
        while(nowt<ptime) usemodify(++nowt,nowl,nowr);
        while(ptime<nowt) usemodify(nowt--,nowl,nowr);

        Ans[pid]=ans;
    }
    for(int i=1;i<=qc;i++) if(Ans[i]!=-1) cout<<Ans[i]<<"\n";
    
    # ifdef KarmaticEnding
    std::cerr<<"\n\033[1;38;2;234;200;225mUsed time: "<<clock()*1.0/CLOCKS_PER_SEC<<"s.\033[0m\n";
    # endif
    return 0;
}
```
:::
