链分治做法。

对于所有点对信息，除了考虑点分树，还可以考虑链分治。具体而言，重链剖分一棵树，每条重链维护 **路径 LCA 在这条链上**的路径信息。

对于一条重链，可以直接上线段树维护 $1,2,3,01,10,21,12$ 的个数维护答案，这个是简单的。


比较烦人的是维护一个点的轻儿子对该点的贡献，以及一个点的不同轻子树之间的贡献。

由于维护的是个数，不同轻子树间的贡献可以用这个点的答案减去轻儿子内部算重答案。这样可以对每个链顶都维护对父亲减去的贡献即可。

修改的话直接类似 DDP 那样，先删除这个点祖先链上轻儿子贡献，再修改这个点，再对于祖先链依次单点修改和 Pushup 即可。

代码：

```cpp
#include <bits/stdc++.h>
#define int long long
#define si signed
#define ll long long
#define maxm 500005
#define maxn 1005
#define msk cerr
#define mod 1000000007
#define inf 0x3f3f3f3f3f3f
using namespace std;
namespace Sasuke{
    int T,n,m;
    ll ans;
    int a[maxm];
    vector<int>e[maxm];
    int fa[maxm],sz[maxm],son[maxm],dep[maxm];
    void Dfs1(int x,int fath){
        fa[x]=fath;dep[x]=dep[fath]+1;sz[x]=1;
        for(int y:e[x]){
            if(y==fath)continue;
            Dfs1(y,x);sz[x]+=sz[y];
            if(sz[y]>sz[son[x]])son[x]=y;
        }
    }
    int L[maxm],R[maxm];
    int tp[maxm],st[maxm],ed[maxm],nfd[maxm],ver[maxm];
    void Dfs2(int x,int p){
        st[x]=++st[0];ed[p]=max(ed[p],st[x]);
        nfd[st[x]]=x;tp[x]=p;
        if(son[x])Dfs2(son[x],p);
        for(int y:e[x]){
            if(y==fa[x]||y==son[x])continue;
            Dfs2(y,y);
        }
    }
    struct srh{
        ll _0,_1,_2;//0,1,2个数
        ll _01,_10;//01,10个数
        ll _21,_12;//21,12个数
        ll sum;
    }f[maxm];//f计算轻子树贡献
    int de[maxm],de0[maxm],de1[maxm],de2[maxm];
    //轻子树算重的信息，分成几个的原因是分别算重了
    srh init(int x){//只用把f维护好即可init
        srh z;
        z.sum=f[x]._0*f[x]._12+f[x]._10*f[x]._2-de[x];
        z._0=f[x]._0;z._1=0;z._2=f[x]._2;
        z._01=z._10=f[x]._10;z._12=z._21=f[x]._12;//轻子树内左右均可匹配
        if(a[x]==0)z._0++,z.sum+=f[x]._12;
        if(a[x]==2)z._2++,z.sum+=f[x]._10;
        if(a[x]==1){
            z._1=1;
            z._01+=f[x]._0,z._10+=f[x]._0;
            z._21+=f[x]._2,z._12+=f[x]._2;
            z.sum+=f[x]._0*f[x]._2,z.sum-=de1[x];
        }
        return z;
    }
    void add(srh&x,srh y,int op){
        if(op)x._0+=y._0,x._1+=y._1,x._2+=y._2,x._01+=y._01,x._10+=y._10,x._21+=y._21,x._12+=y._12;
        else x._0-=y._0,x._1-=y._1,x._2-=y._2,x._01-=y._01,x._10-=y._10,x._21-=y._21,x._12-=y._12;
    }
    srh operator +(srh l,srh r){//合并区间
        srh k;
        k._0=l._0+r._0;k._1=l._1+r._1;k._2=l._2+r._2;
        k.sum=l.sum+r.sum+l._0*r._12+l._01*r._2+l._2*r._10+l._21*r._0;
        k._01=l._01+r._01+l._0*r._1;
        k._10=l._10+r._10+l._1*r._0;
        k._21=l._21+r._21+l._2*r._1;
        k._12=l._12+r._12+l._1*r._2;
        return k;
    }
    int cnt;
    struct Seg{int ch[2],l,r;srh x;}t[maxm<<2];
    #define ls t[k].ch[0]
    #define rs t[k].ch[1]
    void Pushup(int k){t[k].x=t[ls].x+t[rs].x;}
    void Build(int &k,int l,int r){
        k=++cnt;t[k]={0,0,l,r};if(l==r)return void(t[k].x=init(nfd[l]));
        int mid=l+r>>1;Build(ls,l,mid);Build(rs,mid+1,r);Pushup(k);
    }
    void Cg(int k,int x){
        if(t[k].l>x||t[k].r<x)return;
        if(t[k].l==t[k].r)return void(t[k].x=init(nfd[t[k].l]));
        Cg(ls,x);Cg(rs,x);Pushup(k);
    }
    void cg(int x,int op){//把这个点的父亲加/减轻儿子贡献（这个点是top）
        int y=fa[x];
        if(!y)return;
        srh p=t[ver[x]].x;
        if(op){
            de[y]+=p._0*p._12+p._10*p._2;
            de1[y]+=p._0*p._2;
            add(f[y],p,1);
        }else{
            de[y]-=p._0*p._12+p._10*p._2;
            de1[y]-=p._0*p._2;
            add(f[y],p,0);
        }
    }
    int tot;
    struct node{int fx,x;}q[maxm];
    void Dfs3(int x){
        for(int y:e[x])if(y!=fa[x])Dfs3(y);
        if(tp[x]==x){
            Build(ver[x],st[x],ed[x]);
            cg(x,1);ans+=t[ver[x]].x.sum;
        }
    }
    void Sol(int x){
        tot=0;
        int fx=tp[x];
        while(fx!=1){
            q[++tot]={fx,x};
            x=fa[fx];fx=tp[x];
        }
        q[++tot]={fx,x};
    }
    void init(si N, std::vector<si> F, std::vector<si> U, std::vector<si> V, si Q){
        n=N;
        for(int i=1;i<=n;i++)a[i]=F[i-1];
        for(int i=1;i<n;i++){
            int x=U[i-1],y=V[i-1];x++;y++;
            e[x].push_back(y);e[y].push_back(x);
        }
        Dfs1(1,0);Dfs2(1,1);Dfs3(1);
    }
    void change(int x,int y){
        x++;Sol(x);//先把这log个区间爬下来
        for(int i=1;i<=tot;i++){
            int fx=q[i].fx;
            ans-=t[ver[fx]].x.sum;cg(fx,0);//删除链上的轻儿子贡献
        }
        a[x]=y;//就改了这一点
        for(int i=1;i<=tot;i++){
            int fx=q[i].fx,x=q[i].x;
            Cg(ver[fx],st[x]);ans+=t[ver[fx]].x.sum;cg(fx,1);//加回来轻儿子贡献
        }
    }
    ll ask(){return ans;}
}
void init(si N, std::vector<si> F, std::vector<si> U, std::vector<si> V, si Q){
    Sasuke::init(N,F,U,V,Q);
}
void change(si x, si y){
    Sasuke::change(x,y);
}
long long num_tours(){
    return Sasuke::ask();
}

/*
g++ -o tours tours.cpp -Wall -Wl,--stack=200000000 -O2 & .\tours
fc /w tours.out tours6.out

*/
```
