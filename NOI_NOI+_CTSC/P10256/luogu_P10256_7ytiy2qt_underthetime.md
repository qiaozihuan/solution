## 题意

有 $n+1$ 个点编号为 $1\sim n+1$，对于 $i\in\set{1,2,\cdots,n}$ 都有 $i\to i+1,i\to x_i+1$ 两条有向边。其中，$x_i$ 按照以下方式生成：

- 给定 $m$ 个有序数对 $(l_1,r_1),(l_2,r_2),\cdots,(l_m,r_m)$，则对于 $i\in\set{0,1,\cdots,n-1}$ 有

$$
x_i=\left\{\begin{matrix}0&\text{ if }\forall j,i\not\in(l_j,r_j]\\\max\set{l_j\mid i\in(l_j,r_j]}&\text{ otherwise.}\end{matrix}\right.
$$

现在有一个下标 $1\sim n$ 的序列 $p$，从 $1$ 开始随机游走，在第 $i$ 个点时有 $p_{i}$ 的概率走到 $i+1$，有 $1-p_{i}$ 的概率走到 $x_i+1$，求第一次走到 $n+1$ 时的期望步数，对 $10^9+7$ 取模。另有 $Q$ 次修改，每次更改一个 $p_i$ 的值。

$1\le n,Q\le 10^5$，$0\le m\le 10^5$，$\forall j,1\le l_j<r_j\le n$。

## 题解

对于 $x_i$ 可以用任何能算二维偏序的东西计算。考虑期望 dp。 ~~自己做的时候往 $f_i$ 表示从 $i$ 走到 $n$ 的期望步数上设计状态然后解方程了，原地坠机。~~ 比较有前途的设计是观察到一定有 $x_i< i$，所以在从 $i$ 成功走到 $i+1$ 前永远不会走到 $>i$ 的地方，因此设 $f_i$ 表示从 $i$ 走到 $i+1$ 期望要几步。则根据题意有
$$
f_i=1+(1-p_i)\left(\sum_{j=x_i+1}^if_j\right)
$$
简单变形可以得到递推式：
$$
f_i=\frac{1}{p_i}+\frac{1-p_i}{p_i}\left(\sum_{j=x_i+1}^{i-1}f_j\right)
$$
设 $seg_i=[x_i+1,i]$，$f_i$ 就是在所有 $j\in seg_i,j\ne i$ 的 $f_j$ 的和的基础上乘一个、加一个与 $p_i$ 有关的项。这个时候需要注意到：对于 $i\ne j$，$seg_i,seg_j$ 要么包含要么不交，可以通过反证然后调整证明。

要么包含要么不交的线段显然形成森林的关系，把森林建出来后，可以发现：对 $i$ 有贡献的点恰好都在 $i$ 的子树里。换句话说，$seg_i$ 的和变成了 $i$ 的子树点权和（不包含 $i$）的形式。

设 $s_i$ 表示 $i$ 的子树和，就有：
$$
f_u=\frac{1}{p_u}+\frac{1-p_u}{p_u}\left(\sum_{v\in\operatorname{son}_u}s_v\right),s_u=f_u+\sum_{v\in\operatorname{son}_u}s_v
$$
答案就是森林中每个根节点的 $s$ 的和。为了方便我们新加一个编号为 $n+1$ 的点，满足 $p_n=1$，这样答案可以简单写成 $s_{n+1}-1$。我们发现 $f$ 没用了，于是可以只考虑 $s_u$ 的计算：
$$
s_u=\frac{1}{p_u}+\frac{1}{p_u}\left(\sum_{v\in\operatorname{son}_u}s_v\right)
$$
这个递推式简洁的要命，一种维护的思路是用树上 ddp 维护 $p_u$ 的更改。

:::info[具体的……]

考虑重链剖分，设点 $u$ 的所有轻儿子 $v$ 的 $s_v$ 之和为 $g_u$，那么从 $u$ 的重儿子 $v$ 转移到 $u$ 时有：
$$
s_u=\frac{1}{p_u}+\frac{1}{p_u}(g_u+s_v)=\frac{s_v}{p_u}+\frac{g_u+1}{p_u}
$$
因为还得加个常数项所以构造答案矩阵为 $\begin{bmatrix}s_v&1\end{bmatrix}^T$，那么转移矩阵就是
$$
\begin{bmatrix}\frac{1}{p_u}&\frac{g_u+1}{p_u}\\0&1\end{bmatrix}
$$
对 $u$ 进行修改时，先更新 $u$ 的矩阵，那么 $u$ 的新答案就是 $u$ 到其所在重链底部的矩阵乘积乘 。对编号为 $i$ 的重链，设其最底部节点为 $blw_i$，顶部节点为 $abv_u$。令点 $u$ 在 $bel_u$ 条重链中从上往下数第 $dfn_u$ 个。我们维护出每条重链 $s_{abv_i}$ 的值，假设现在更新完了顶端在 $u$ 的重链，$s_u$ 相较于修改前有 $\Delta$ 的增量（第一轮计算用 $abv_{bel_u}$ 到 $blw_{bel_u}$ 的矩阵之积乘上 $\begin{bmatrix}0&1\end{bmatrix}^T$ 算出新 $s_{abv_{bel_u}}$），那么就有 $g_{fa_u}\gets g_{fa_u}+\Delta$，同时计算 $fa_u$ 的重儿子的答案（类似第一轮计算的方法）来得到新的 $s_{fa_u}$。把矩阵 $\begin{bmatrix}s_{fa_u}&1\end{bmatrix}^T$ 左乘上 $fa_u$ 到 $fa_u$ 所在重链顶端，修改顶端的答案后就递归到了 $u=abv_{bel_{fa_u}}$ 的情况。

时间复杂度 $O(n\log^2n)$。

:::
## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn=2e5+5,P=1e9+7;
#define lowbit(x) ((x)&(-(x)))
#define lson l,mid,rt<<1
#define rson mid+1,r,rt<<1|1
int n,m,Q,a[maxn],inv_a[maxn];
namespace ModOptions_Plus{
    template<typename T>T add(T x){return x;}
    template<typename T,typename...Args>T add(T x,Args...args){return(x+=add(args...))>=P?x-P:x;}
    void addto(int&x,int y){if((x+=y)>=P)x-=P;}
    template<typename T>T mul(T x){return x;}
    template<typename T,typename...Args>T mul(T x,Args...args){return 1ll*x*mul(args...)%P;}
    void multo(int&x,int y){x=1ll*x*y%P;}
    template<typename T>int qp(int x,T y){
        int res=1;for(;y;y>>=1,multo(x,x))
            if(y&1)multo(res,x);
        return res;
    }template<typename T,typename...Args>T divv(T x,Args...args){return 1ll*x*qp(mul(args...),P-2)%P;} 
    void divto(int&x,int y){x=divv(x,y);} 
    template<typename T,typename...Args>T sub(T x,Args...args){return(x=x+P-add(args...))>=P?x-P:x;}
    void subto(int&x,int y){if((x=x+P-y)>=P)x-=P;}
}using namespace ModOptions_Plus;

// 建树
pair<int,int>seg[maxn];int x[maxn];
struct Edge{int to,nxt;}e[maxn<<1];int head[maxn],ecnt;
void addEdge(int u,int v){e[++ecnt]=Edge{v,head[u]},head[u]=ecnt;}
class GetX{
private:
    int b[maxn],st[maxn],top;
    void add(int i,int x){for(;i;i-=lowbit(i))b[i]=max(b[i],x);}
    int ask(int i){int res=0;for(;i<=n;i+=lowbit(i))res=max(res,b[i]);return res;}
public:
    void build(){
        sort(seg+1,seg+m+1);
        for(int i=1,j=1;i<=n;i++){
            for(;j<=m&&seg[j].first<i;add(seg[j].second,seg[j].first),j++);
            x[i]=ask(i);
            for(;top&&x[i]+1<=x[st[top]]+1;top--)addEdge(st[top],i),addEdge(i,st[top]);
            st[++top]=i;
        }
    }
}getx;


// 矩阵部分
int s[maxn],g[maxn];
struct Matrix{
    int n,m,mat[2][2];
    Matrix(int a=0,int b=0,bool eps=0){
        n=a,m=b,mat[0][0]=mat[0][1]=mat[1][0]=mat[1][1]=0;
        if(eps)mat[0][0]=mat[1][1]=1;
    }int*operator[](const int&x){return mat[x];}
    Matrix operator*(Matrix&oth)const{
        Matrix res(n,oth.m);
        for(int i=0;i<n;i++)for(int j=0;j<m;j++)if(mat[i][j])
            for(int k=0;k<oth.m;k++)addto(res[i][k],mul(mat[i][j],oth[j][k]));
        return res;
    }
};
// 从 son[u] 到 u 的转移矩阵，同样适用于叶子节点
Matrix getmat(int u){
    Matrix res(2,2);
    res[0][0]=inv_a[u],res[0][1]=mul(add(g[u],1),inv_a[u]);
    res[1][0]=0,res[1][1]=1;
    return res;
}

// 树剖部分
class Calculator{
private:
    Matrix pub_mat[maxn<<2];int mat_len;
    int pub_id[maxn],id_len;
    // 这里的实现方法：用指针对每条重链分配一段数组作为线段树，实现每条重链单开线段树，常数大减
    struct Chain{ // 一条重链
        int blw,abv,siz,*rnk;Matrix*sum;
        void update(int rt){sum[rt]=sum[rt<<1]*sum[rt<<1|1];}
        void build(int l,int r,int rt){
            if(l==r)return sum[rt]=getmat(rnk[l]),void(0);
            int mid=(l+r)>>1;
            build(lson),build(rson),update(rt);
        }
        // 用递推代替递归查询，若这么写需要注意矩阵左乘还是右乘的问题
        Matrix ask_pre(int nowr){
            Matrix res(2,2,1);int l=1,r=siz,rt=1;
            while(l<r){
                int mid=(l+r)>>1;
                if(nowr<=mid)r=mid,rt<<=1;
                else res=res*sum[rt<<1],rt=rt<<1|1,l=mid+1;
            }return res*sum[rt];
        }Matrix ask_suf(int nowl){
            Matrix res(2,2,1);int l=1,r=siz,rt=1;
            while(l<r){
                int mid=(l+r)>>1;
                if(mid<nowl)l=mid+1,rt=rt<<1|1;
                else res=sum[rt<<1|1]*res,rt<<=1,r=mid;
            }return sum[rt]*res;
        }void modify(int now){
            int l=1,r=siz,rt=1;
            while(l<r){
                int mid=(l+r)>>1;
                if(now<=mid)rt<<=1,r=mid;
                else rt=rt<<1|1,l=mid+1;
            }sum[rt]=getmat(rnk[now]);
            for(rt>>=1;rt;rt>>=1)update(rt);
        }
    }chn[maxn];int cnt;
    int siz[maxn],fa[maxn],son[maxn];
    void dfs1(int u,int f){
        // cerr<<"tree edge: "<<u<<' '<<f<<'\n';
        siz[u]=1,fa[u]=f;
        for(int i=head[u],v;i;i=e[i].nxt)
            if((v=e[i].to)!=f){
                dfs1(v,u),siz[u]+=siz[v];
                if(siz[v]>siz[son[u]])son[u]=v;
            }
    }int dfn[maxn],bel[maxn];
    void dfs2(int u,int id){
        dfn[u]=++chn[bel[u]=id].siz;
        if(son[u])dfs2(son[u],id),addto(s[u],s[son[u]]);
        else chn[id].blw=u;
        for(int i=head[u],v;i;i=e[i].nxt)
            if((v=e[i].to)!=fa[u]&&v!=son[u]){
                chn[++cnt].siz=0,chn[cnt].abv=v,dfs2(v,cnt);
                addto(g[u],s[v]),addto(s[u],s[v]);
            }
        s[u]=mul(inv_a[u],add(s[u],1));
    }void dfs3(int u,int cur_id){
        chn[bel[u]].rnk[cur_id]=u;
        if(son[u])dfs3(son[u],cur_id+1);
        for(int i=head[u],v;i;i=e[i].nxt)if((v=e[i].to)!=fa[u]&&v!=son[u]){
            // 用指针分配线段树和编号的数组
            chn[bel[v]].sum=pub_mat+mat_len,chn[bel[v]].rnk=pub_id+id_len;
            mat_len+=(chn[bel[v]].siz<<2),id_len+=chn[bel[v]].siz,dfs3(v,1);
        }
    }
public:
    void build(){
        dfs1(n,0),chn[cnt=1].abv=n,chn[1].siz=0,dfs2(n,1);
        chn[1].sum=pub_mat,chn[1].rnk=pub_id,mat_len=chn[1].siz<<2,id_len=chn[1].siz,dfs3(n,1);
        for(int i=1;i<=cnt;i++)chn[i].build(1,chn[i].siz,1);
    }
    // 一次修改
    void rep(int u,int k){
        a[u]=k,inv_a[u]=divv(1,k),chn[bel[u]].modify(dfn[u]); // 修正 u 的转移矩阵
        Matrix vec(2,1),tmp(2,1);vec[1][0]=1,vec=chn[bel[u]].sum[1]*vec,u=chn[bel[u]].abv;
        while(1){
            // cerr<<u<<' '<<vec[0][0]<<'\n';
            int dt=sub(vec[0][0],s[u]);s[u]=vec[0][0]; // dt 即为增量
            if(u==n)break;
            // cerr<<"cur: "<<u<<'\n';
            tmp[0][0]=0,tmp[1][0]=1,tmp=chn[bel[fa[u]]].ask_suf(dfn[fa[u]]+1)*tmp; // tmp[0][0] 就是 s[son[fa[u]]]
            addto(g[fa[u]],dt),chn[bel[fa[u]]].modify(dfn[fa[u]]); // 修正 fa[u] 的转移矩阵
            vec[0][0]=mul(add(tmp[0][0],g[fa[u]],1),inv_a[fa[u]]),vec[1][0]=1;
            u=fa[u];if(dfn[u]>1)vec=chn[bel[u]].ask_pre(dfn[u]-1)*vec;
            u=chn[bel[u]].abv;
        }
    }
}tree;
int main(){
    scanf("%d%d%d",&n,&m,&Q);
    for(int i=1,p,q;i<=n;i++)scanf("%d%d",&p,&q),a[i]=divv(p,q),inv_a[i]=divv(q,p);
    n++,a[n]=inv_a[n]=1; // 添加一个根节点
    for(int i=1;i<=m;i++)scanf("%d%d",&seg[i].first,&seg[i].second);
    getx.build(),tree.build();
    // for(int i=1;i<=n;i++)cerr<<s[i]<<" \n"[i==n];
    for(int i=1,op,u,p,q;i<=Q;i++){
        scanf("%d",&op);
        if(op==1){
            scanf("%d%d%d",&u,&p,&q);
            tree.rep(u,divv(p,q));
        }else printf("%d\n",sub(s[n],1));
    }
    return 0;
}
```
