这题也太牛了。

首先我们提出一个平面图的欧拉公式，有：

$V-E+F=1+C$，其中 $V$ 表示节点数，$E$ 表示边数，$F$ 表示面数，$C$ 表示连通块个数。

首先这里的 $F$ 代表的面是代表了整个图外部的一个无限的面的，发现难以维护，于是我们直接把整个边框也加上，这样就可以避免一些问题，最后减去边框外部的答案即可。

然后发现离散化并不会改变 $V-E$ 的差值，因为假设原图中一对距离远的点被离散化了，间距减少，则减去的点数和减去的边数相同。而连通块数也不会改变。

对于边数，我们直接把所有边的长度向加即可计算。

对于点数，首先假设没有两条直线共点的情况，答案即所有边长度加上 1 的和。

然后共点直接用扫描线扫，每次之间计算竖着的线段和横着的线段交点个数，可以利用树状数组维护。

连通性也是扫描线。对于一个竖着的线，横坐标是 $x$，在线段树上所有包含的 $x$ 的节点上都插入这条线。对于一个询问，拆分成 $O(\log n)$ 条线段后，找到这个节点上的所有线段，用并查集合并所有与它相交的点，然后把所有点都删去，只保留最高的一个点。

这样的时空间复杂度即可做到 $O(n\log n)$ 了。

:::info[代码（不建议参考）]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define N 200007
#define int long long
int h,w,n;
struct parallel{//横着的
    int x1,x2,y,idx;
}pa[N];
struct vertical{
    int x,y1,y2,idx;
}ve[N];
int xx[N],yy[N];
int V=200000;

struct opt1{
    int pos,add;
};
struct opt2{
    int pos,del,idx;
};
struct opt3{
    int l,r,idx;
};

vector<opt1> g1[N];
vector<pair<int,int> > g2[N];
vector<opt2> g3[N];
vector<opt3> g4[N];

int c[N];// szsz
void add(int idx,int add){
    for(int i=idx;i<=V;i+=(i&(-i))){
        c[i]+=add;
    }
}
int sum(int idx){
    int sm=0;
    for(int i=idx;i;i-=(i&(-i))){
        sm+=c[i];
    }
    return sm;
}

struct node{
    int del,idx;
    bool operator<(const node &b){
        return del>b.del;
    }
};

int fa[N];
int find(int x){
    return x==fa[x]?x:fa[x]=find(fa[x]);
}
void merge(int x,int y){
    //cout<<x<<' '<<y<<'\n';
    x=find(x),y=find(y);
    if(x!=y){
        fa[x]=y;
    }
}
struct tree{
    vector<node> pq;
}tr[N<<2];

void upd(int rt,int l,int r,int idx,node add){
    tr[rt].pq.push_back(add);
    if(l==r){
        return;
    }
    int mid=(l+r)>>1;
    if(idx<=mid) upd(rt<<1,l,mid,idx,add);
    else upd(rt<<1|1,mid+1,r,idx,add);
}
void mergee(int rt,int l,int r,int ml,int mr,int tme,int poss){
    if(ml<=l&&r<=mr){
        node mx={0,0};
        int p0=0;
        for(auto v:tr[rt].pq){
            if(v.del<=tme){
                ;
            }
            else{
                merge(poss,v.idx);
                if(v.del>mx.del){
                    mx=v;
                }
            }
        }
        vector<node>()=move(tr[rt].pq);
        if(mx.del!=0){
            tr[rt].pq.push_back(mx);
        }
        return;
    }
    int mid=(l+r)>>1;
    if(ml<=mid) mergee(rt<<1,l,mid,ml,mr,tme,poss);
    if(mr>mid) mergee(rt<<1|1,mid+1,r,ml,mr,tme,poss);
}



signed main(){
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin>>w>>h>>n;
    int tot1=0,tot2=0;
    int totx=0,toty=0;
    ve[++tot2]={0,0,h,0};
    ve[++tot2]={w,0,h,0};
    pa[++tot1]={0,w,0,0};
    pa[++tot1]={0,w,h,0};
    xx[++totx]=0;
    xx[++totx]=w;
    yy[++toty]=0;
    yy[++toty]=h;
    for(int i=1;i<=n;++i){
        int a,b,c,d;
        cin>>a>>b>>c>>d;
        if(a==c){
            ve[++tot2]={a,b,d,i};
            xx[++totx]=a;
            yy[++toty]=b;
            yy[++toty]=d;
        }
        else{
            pa[++tot1]={a,c,b,i};
            xx[++totx]=a;
            xx[++totx]=c;
            yy[++toty]=d;
        }
    }
    sort(xx+1,xx+totx+1);
    sort(yy+1,yy+toty+1);
    totx=unique(xx+1,xx+totx+1)-xx-1;
    toty=unique(yy+1,yy+toty+1)-yy-1;
    for(int i=1;i<=tot1;++i){
        pa[i].x1=lower_bound(xx+1,xx+totx+1,pa[i].x1)-xx;
        pa[i].x2=lower_bound(xx+1,xx+totx+1,pa[i].x2)-xx;
        pa[i].y=lower_bound(yy+1,yy+toty+1,pa[i].y)-yy;
    }
    for(int i=1;i<=tot2;++i){
        ve[i].x=lower_bound(xx+1,xx+totx+1,ve[i].x)-xx;
        ve[i].y1=lower_bound(yy+1,yy+toty+1,ve[i].y1)-yy;
        ve[i].y2=lower_bound(yy+1,yy+toty+1,ve[i].y2)-yy;
    }
    int totedg=0,totver=0;
    for(int i=1;i<=tot1;++i){
        int o=pa[i].x2-pa[i].x1;
        totedg+=o;
        totver+=o+1;
    }
    for(int i=1;i<=tot2;++i){
        int o=ve[i].y2-ve[i].y1;
        totedg+=o;
        totver+=o+1;
    }
    //return 0;
    //down to up
    for(int i=1;i<=tot1;++i){
        g2[pa[i].y].push_back({pa[i].x1,pa[i].x2});
        g4[pa[i].y].push_back({pa[i].x1,pa[i].x2,pa[i].idx});
    }
    for(int i=1;i<=tot2;++i){
        g1[ve[i].y1].push_back({ve[i].x,1});
        g1[ve[i].y2+1].push_back({ve[i].x,-1});
        g3[ve[i].y1].push_back({ve[i].x,ve[i].y2+1,ve[i].idx});
    }

    for(int i=1;i<=V;++i){
        for(auto u:g1[i]){
            add(u.pos,u.add);
        }
        for(auto u:g2[i]){
            totver-=sum(u.second)-sum(u.first-1);
        }
    }
    //cout<<totedg<<' '<<totver<<'\n';
    for(int i=1;i<=n;++i){
        fa[i]=i;
    }
    for(int i=1;i<=V;++i){
        for(auto u:g3[i]){
            upd(1,1,V,u.pos,(node){u.del,u.idx});
        }
        for(auto u:g4[i]){
            mergee(1,1,V,u.l,u.r,i,u.idx);
        }
    }
    int ans=0;
    set<int> all;
    for(int i=0;i<=n;++i){
        int y=find(i);
        //cout<<y<<'\n';
        all.insert(y);
    }
    int C=all.size();
    //cout<<C<<'\n';
    //V-E+F=1+C
    //F=1+C+E-V
    cout<<C+totedg-totver<<'\n';
}
```

:::
