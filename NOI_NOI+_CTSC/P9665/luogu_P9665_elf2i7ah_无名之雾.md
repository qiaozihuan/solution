很好的数据结构，使我的调试代码能力旋转。

> 维护一棵点有颜色的树，一开始只有编号为 $1$ 的节点，其颜色为 $c$，要求支持以下操作 $q$ 次：
> 
> - 给定 $x,c,d$ 添加一个编号为 $n+1$ 颜色为 $c$ 的节点，向点 $x$ 连一条长度为 $d$ 的边
> - 给定 $x,c$ 将点 $x$ 的颜色变成 $c$。
>
> 每次操作后，需要在树上选两个颜色不同的点并最大化它们之间最短简单路径的长度，并输出。
>
> $1\le q \le 1\times 10^5$。


## solution

本题不要求强制在线，而且添加节点并不会改变树的形状和边的长度。所以我们可以套路化的离线所有操作并把树建出来，将两种操作都转化为对颜色的修改。

首先考虑对同种颜色去维护直径长度是好做的。考虑一个点集经典结论：

> 考虑两个点集 $S_1,S_2$，这两个点集的直径两端的点分别是 $(x_1,y_1),(x_2,y_2)$ 那么 $S_1,S_2$ 的并集的直径两端的点一定是 $(x_1,y_1),(x_2,y_1),(x_1,y_2),(x_2,y_2),(x_2,x_1),(y_2,y_1)$ 这 $6$ 对点对中的一组。


所以我们开两种线段树。

第一种线段树为动态开点的线段树。我们对每种颜色开一颗线段树，其下标为原树上的节点编号。然后维护区间距离最短的点对，并通过上面的结论合并。

第二种线段树以每种颜色为下标，维护每种颜色的同色直径，然后通过上面的结论将直径向上合并，统计异色点对距离最大值，一直向上合并到根节点就是答案。

然后直接做的话因为需要动态求 LCA，所以时间复杂度是 $O(q \log^2 q)$ 的。这可能会被卡掉。

但是注意到我们已经离线了，所以可以直接把这棵树的 dfn 序拍到 ST 表上，$O(q \log q)-O(1)$ 求 LCA。当然如果你想，你可以写四毛子做到 $O(q)-O(1)$ LCA。

时间复杂度 $O(q \log q)$。


同时这里再提供一种神秘做法。

如果只需要考虑一组询问。我们可以使用淀粉质。

从每个分支中心出发可以得到一个三元组 $(a,b,c)$ 分别表示分支中心到目标点的长度，目标点颜色，和目标点所在子树。问题转化为选择两个三元组 $(a_1,b_1,c_1),(a_2,b_2,c_2)$ 最大化 $a_1+a_2$。显然是容易维护的。

然后对于本题，我们可以考虑淀粉树。每次修改颜色重做 $\log n$ 个分治中心的结果。注意到我们只需要支持单点改全局查，所以只需要对于每个分治中心开一个线段树解决。

## code

给出第一种做法的代码。~~我的淀粉质太差了没调出来。~~

代码写的有点丑和史山。但是还是比较清晰的。

```cpp
#include<bits/stdc++.h>
using namespace std;
// #define int long long
#define ll long long
inline ll read(){
    ll s=0,w=1;
    char ch=getchar();
    while(ch<'0'||ch>'9'){if(ch=='-')w=-1;ch=getchar();}
    while(ch>='0'&&ch<='9')s=s*10+ch-'0',ch=getchar();
    return s*w;
}
inline void out(int x){
    if(x==0){putchar('0');return;}
    int len=0,k1=x,c[10005];
    if(k1<0)k1=-k1,putchar('-');
    while(k1)c[len++]=k1%10+'0',k1/=10;
    while(len--)putchar(c[len]);
}
const int N=5e5+5,M=2e7+5;
int color[N],fa[N],n,q;
struct qry{int op,c;ll d;int id;}qry[N];
vector<pair<int,int>>r[N];
struct LCA{
    int st[20][N],in[N],l[N],timer;ll d[N];
    void dfs(int x){
        in[x]=++timer,st[0][in[x]]=x;
        for(auto v:r[x]){
            l[v.first]=l[x]+1;
            d[v.first]=d[x]+v.second;
            dfs(v.first);
        }
    }
    inline void cout_dfs(){
        printf("%d\nrec:\n",timer);
        printf("\nin:\n");
        for(int i=1;i<=timer;i++)printf("%d ",in[i]);
        printf("\nout:\n");
        printf("\nlevel:\n");
        for(int i=1;i<=timer;i++)printf("%d ",l[i]);
        printf("\nd:\n");
        for(int i=1;i<=timer;i++)printf("%d ",d[i]);
        printf("\n");
    }
    int chkmin(int u,int v){return l[u]<l[v]?u:v;}
    void init(){
        for(int i=1;i<=19;i++){
            for(int j=1;j<=n-(1<<i)+1;j++){
                st[i][j]=chkmin(st[i-1][j],st[i-1][j+(1<<i-1)]);
            }
        }
    }
    void cout_st(){
        printf("st:\n");
        for(int i=0;i<=ceil(log2(500000));i++){
            printf("%d\n\n",i);
            for(int j=1;j<=n-(1<<i)-1;j++)
                printf("%d %d\n",j,st[i][j]);
        }
    }
    int get(int u,int v){
        if(u==v)return u;
        u=in[u];v=in[v];
        if(u>v)swap(u,v);int len=__lg(v-u);
        return fa[chkmin(st[len][u+1],st[len][v-(1<<len)+1])];
    }
    ll dis(int u,int v){
        ll cnt=(u==0)+(v==0);
        if(cnt>0)return -cnt;
        return d[u]+d[v]-2ll*d[get(u,v)];
    }
}lca;
struct dia{pair<int,int>fur;};
dia chkmax(dia ans,int x,int y){
    ll dist=lca.dis(x,y);
    if(lca.dis(ans.fur.first,ans.fur.second)<dist)ans.fur={x,y};
    return ans;
}
struct SGT1{
    dia merge(dia u,dia v){
        dia ans=u;
        ans=chkmax(ans,v.fur.first,v.fur.second);
        ans=chkmax(ans,u.fur.first,v.fur.first);
        ans=chkmax(ans,u.fur.first,v.fur.second);
        ans=chkmax(ans,u.fur.second,v.fur.first);
        ans=chkmax(ans,u.fur.second,v.fur.second);
        return ans;
    }
    ll rt[N];int cnt;
    struct sgt1{int ls,rs;dia longst;}tr[M];
    void push_up(int x){
        if(tr[x].ls==0&&tr[x].rs==0){tr[x].longst.fur={0,0};return ;}
        if(tr[x].ls==0){tr[x].longst=tr[tr[x].rs].longst;return ;}
        if(tr[x].rs==0){tr[x].longst=tr[tr[x].ls].longst;return ;}
        tr[x].longst=merge(tr[tr[x].ls].longst,tr[tr[x].rs].longst);
    }
    int insert(int p,int l,int r,int id){
        if(!p)p=++cnt;
        if(l==r){tr[p].longst.fur={id,id};return p;}
        int mid=(l+r)>>1;
        if(id<=mid)tr[p].ls=insert(tr[p].ls,l,mid,id);
        else tr[p].rs=insert(tr[p].rs,mid+1,r,id);
        push_up(p);return p;
    }
    int del(int p,int l,int r,int id){
        if(!p)p=++cnt;
        if(l==r){tr[p].longst.fur={0,0};return p;}
        int mid=(l+r)>>1;
        if(id<=mid)tr[p].ls=del(tr[p].ls,l,mid,id);
        else tr[p].rs=del(tr[p].rs,mid+1,r,id);
        push_up(p);return p;
    }
    void init(){
        for(int i=1;i<=q+1;i++)rt[i]=0;
        for(int i=1;i<=cnt;i++){
            tr[i].ls=0;tr[i].rs=0;
            tr[i].longst.fur={0,0};
        }cnt=0;
    }
}sgt1;
struct SGT2{
    struct sgt{int l,r;dia longst[2];}tr2[N<<2];
    int ls(int p){return p<<1;}
    int rs(int p){return p<<1|1;}
    dia merge2(dia u,dia v,dia x,dia y){
        dia ans=x;
        ans=chkmax(ans,y.fur.first,y.fur.second);
        ans=chkmax(ans,u.fur.first,v.fur.first);
        ans=chkmax(ans,u.fur.first,v.fur.second);
        ans=chkmax(ans,u.fur.second,v.fur.first);
        ans=chkmax(ans,u.fur.second,v.fur.second);
        return ans;
    }
    void pushup_sgt(int u){
        tr2[u].longst[0]=sgt1.merge(tr2[ls(u)].longst[0],tr2[rs(u)].longst[0]);
        tr2[u].longst[1]=merge2(tr2[ls(u)].longst[0],tr2[rs(u)].longst[0],tr2[ls(u)].longst[1],tr2[rs(u)].longst[1]);
    }
    void build_sgt(int u,int l,int r){
        tr2[u].l=l,tr2[u].r=r;
        if(l==r)return ;
        int mid=(l+r)>>1;
        build_sgt(ls(u),l,mid);
        build_sgt(rs(u),mid+1,r);
    }
    void upd(int u,int l,int r,int c,pair<int,int> rec){
        if(l==r){
            tr2[u].longst[0].fur=rec;
            tr2[u].longst[1].fur={0,0};
            return ;
        }
        int mid=(l+r)>>1;
        if(c<=mid)upd(ls(u),l,mid,c,rec);
        else upd(rs(u),mid+1,r,c,rec);
        pushup_sgt(u);
    }
    void clear(int u,int l,int r){
        tr2[u].longst[0].fur={0,0};
        tr2[u].longst[1].fur={0,0};
        if(l==r)return ;
        int mid=(l+r)>>1;
        clear(ls(u),l,mid),clear(rs(u),mid+1,r);
    }
    inline void cout_sgt(int u){
        printf("node: %d\n%d %d\n",u,tr2[u].l,tr2[u].r);
        if(tr2[u].l==tr2[u].r)return ;
        cout_sgt(ls(u));cout_sgt(rs(u));
    }
}sgt2;
signed main(){
    // freopen("test.in","r",stdin);
    // freopen("test.out","w",stdout);
    int t=read();
    while(t--){
        q=read(),color[1]=read();n=1,sgt1.cnt=0,lca.timer=0;
        // sgt2.build_sgt(1,1,q+1);
        for(int i=1;i<=q;i++){
            int op=read();
            if(op==0){
                int x=read(),c=read();ll d=read();
                fa[++n]=x;qry[i]={op,c,d,n};
                r[x].push_back({n,d});
            }
            else{
                int x=read(),c=read();
                qry[i]={op,c,0,x};
            }
        }lca.dfs(1);lca.init();
        sgt1.rt[color[1]]=sgt1.insert(sgt1.rt[color[1]],1,q+1,1);
		sgt2.upd(1,1,q+1,color[1],sgt1.tr[sgt1.rt[color[1]]].longst.fur);
        for(int i=1;i<=q;i++){
			if(qry[i].op==0){
				color[qry[i].id]=qry[i].c;
				sgt1.rt[qry[i].c]=sgt1.insert(sgt1.rt[color[qry[i].id]],1,q+1,qry[i].id);
                // cout<<color[qry[i].id]<<" "<<sgt1.rt[qry[i].c]<<"\n";
				// printf("%d %d\n",sgt1.tr[sgt1.rt[color[qry[i].id]]].longst.fur.first,sgt1.tr[sgt1.rt[color[qry[i].id]]].longst.fur.second);
                sgt2.upd(1,1,q+1,color[qry[i].id],sgt1.tr[sgt1.rt[color[qry[i].id]]].longst.fur);
                // cout<<color[qry[i].id]<<" "<<sgt1.tr[sgt1.rt[color[qry[i].id]]].longst.fur.first<<" "<<sgt1.tr[sgt1.rt[color[qry[i].id]]].longst.fur.second<<"\n";
			}
			else{
				sgt1.rt[color[qry[i].id]]=sgt1.del(sgt1.rt[color[qry[i].id]],1,q+1,qry[i].id);
				sgt2.upd(1,1,q+1,color[qry[i].id],sgt1.tr[sgt1.rt[color[qry[i].id]]].longst.fur);
				color[qry[i].id]=qry[i].c;
				sgt1.rt[qry[i].c]=sgt1.insert(sgt1.rt[color[qry[i].id]],1,q+1,qry[i].id);
				sgt2.upd(1,1,q+1,color[qry[i].id],sgt1.tr[sgt1.rt[color[qry[i].id]]].longst.fur);
			}
            // sgt2.cout_sgt(1);
			cout<<max(0ll,lca.dis(sgt2.tr2[1].longst[1].fur.first,sgt2.tr2[1].longst[1].fur.second))<<"\n";
            // cout<<"\n\n";
		}	
		for(int i=1;i<=n;i++)r[i].clear();sgt1.init();sgt2.clear(1,1,q+1);
    }
    return 0;
}	

```
