## 题意

> 给定一个正 $n$ 边形 $P$ 和连接 $P$ 上不相邻的两个顶点的 $m$ 条线段，满足这些线段不在除顶点以外的位置相交；给定 $k$ 种颜色，求将 $P$ 上 $n$ 个点进行染色，使得任何一条线段（包括 $P$ 本身的边）的两个端点颜色不同，求方案数模 $998244353$。$T$ 组数据。
>
> $3\le n\le 10^9$，$\sum m\le 2\times 10^5$，$2\le k\le 10^6$。

## 解法

画张图看看（第三个样例）：

![](https://cdn.luogu.com.cn/upload/image_hosting/yqpgjysu.png)

由于内部边两两不相交，所以说我们可以找到其中的一条边，使得**剩下的所有边都在这条边的一侧**，如图：

![](https://cdn.luogu.com.cn/upload/image_hosting/kzm341bf.png)

我们找到了图中橙色的边，那么剩下的边就会形成图中红色箭头所代表的**树状结构**，每条边的子树就代表了**多边形中的一个区域**，可以递归求解。而这么做的好处就是，计算子树答案时，可以直接选择橙色边没边的那一侧的某条边断环成链，在序列上求答案。为了方便，我们根据选中的的边的位置，对环进行重标号（就是把所有边的端点都旋转一段距离）：

![](https://cdn.luogu.com.cn/upload/image_hosting/14ppd5ov.png)

这样每条原多边形上的边都可以对应到 $0\sim n-1$ 上的一段区间。对于怎么找到橙色的边，可以先随意选一条边断环成链（不妨就选 $(n,1)$ 这条），然后求 $w_i$ 表示边 $i$ 在这种情况下包含的区间的数量，这是二维数点，可以简单 $O(n\log n)$ 求解；最后选一个 $w_i=0$ 或 $w_i=m-1$ 的作为橙色边，如果选到了 $w_i=0$ 那么需要将选中的区间左右端点交换一下。

接下来考虑求答案。不妨先想想当边 $[l_u,r_u]$ 的子树里没有其他边的时候怎么求答案，设 $u$ 的子树区域（即 $l_u,l_u+1,\cdots,r_u,l_u$ 这个环和里面的边）里一共 $t=r_u-l_u+1$ 个点。考虑从 $l_u$ 出发往 $r_u$ 走，令 $f(i,0/1)$ 表示走到了点 $i$，与 $l_u$ 的颜色不相同 / 相同，初始有 $f(l_u,1)=k$。那么每次转移考虑 $i$ 的颜色选什么，就有：$f(i,0)\gets f(i-1,0)(k-2)+f(i-1,1)(k-1)$，$f(i,1)\gets f(i-1,0)$。原理就是转移式描述的事情。最后答案取 $f(r_u,1)$。第二维维数这么小、转移全线性，自然考虑矩阵乘法，把 $f$ 写成 $2\times 1$ 的矩阵，那么答案矩阵就是：
$$
\begin{bmatrix}k-2&k-1\\1&0\end{bmatrix}^{t-1}\begin{bmatrix}k\\0\end{bmatrix}
$$
注意到这个矩阵乘法的形式可以很方便的用来计算：从当前点出发，走任意步多边形上的边后的答案。

现在考虑加入在 $u$ 子树里的其他边。首先需要找出每条边在树状结构中的所有孩子。注意到在完成对环的重标号后，区间之间的包含关系就等同于原多边形上的树状关系；而区间间的包含关系，可以将所有区间排序后使用单调栈求出所有边的孩子。

以上图中 $(0,7)$ 这条边（也就是橙色边）为例，我们仍然考虑从 $l_u=0$ 出发走到 $r_u=7$，图中需要走 $(0,1)$ 这条黑边、合并 $(1,3)$ 孩子的答案、合并 $(3,7)$ 孩子的答案，并且沿用 $f(i)$ 的定义。首先黑边段是好处理的，拿矩阵快速幂乘若干次转移矩阵，就得到了走完一段黑边的答案。维护 $lst$ 表示上一步走到了哪个点，在合并一个孩子 $v$（例如我们想合并 $[l_v,r_v]=[1,3]$）的时候，先计算黑边的贡献，也就是从 $f(lst)$ 转移到 $f(l_v)$ 上，然后仍然进行讨论（设 $c_i$ 表示 $i$ 点的颜色，$l_u$ 的颜色是 $c_0$，根据乘法原理我们认为 $c_{l_v}$ 和 $c_0$ 已经确定）：

- 若 $c_{l_v}=c_0$，则由于 $v$ 的区域也包含 $(l_v,r_v)$ 这条边，设 $v$ 最后算出来的总合法方案数是 $g_v$，那么 $g_v$ 里已经保证了 $(l_v,r_v)$ 合法，即 $c_{r_v}\ne c_0$；只需求其中满足 $c_{l_v}=c_0$ 的方案数即可。**由于颜色之间都是等价的**，所以容易发现这个方案数恰好等于 $g_v/k$（简单证明：$g_v$ 所有方案都可以按照 $c_{l_v}$ 分成 $k$ 类，任意一类中的方案可以通过将颜色平移，得到另一类中的一个方案，于是这 $k$ 类的方案数也都是相等的）。于是有贡献：$f(r_v,0)\gets f(r_v,0)+\cfrac{f(l_v,1)g_v}k$。
- 若 $c_{l_v}\ne c_0$，则需要进一步讨论：
  - 希望 $c_{r_v}=c_0$，此时 $(l_v,r_v)$ 已经合法，只需取出 $g_v$ 中 $l_v,r_v$ 的颜色分别为 $c_{l_v},c_0$ 的方案即可。与上面同理，由于颜色都是等价的，而按照 $(c_{l_v},c_{r_v})$ 这个有序对划分又可以分出 $k(k-1)$ 类来，于是其中一类的方案数就是 $\cfrac{g_v}{k(k-1)}$（题目保证 $k\ge 2$）。所以有贡献：$f(r_v,1)\gets f(r_v,1)+\cfrac{f(l_v,0)g_v}{k(k-1)}$。
  - 希望 $c_{r_v}\ne c_0$，那 $g_v$ 中的合法方案数就是：在确定了 $l_v$ 的颜色是 $c_{l_v}$ 的情况下，总方案数减去 $c_{r_v}=c_0$ 的方案数，两者分别是 $g_v/k$ 和 $\cfrac{g_v}{k(k-1)}$，于是有贡献：$f(r_v,0)\gets f(r_v,0)+f(l_v,0)g_v\left(\cfrac 1k-\cfrac{1}{k(k-1)}\right)$。

最后走到 $r_u$，那么 $u$ 子树的答案就是 $f(r_u,0)$。这样一路处理到根，还得算上橙色边没边的那一侧的一段链上点的贡献（图中就是 $7,8,0$ 这一段），设这一段一共有 $t$ 个点。可以这样考虑：首先算出单独考虑这段链加上橙边形成的环的情况下，链的合法方案数，这一部分可以同上使用矩阵快速幂，设算得答案是 $h$；根据乘法原理我们可以认为 $l_u,r_u$ 的颜色也确定了，那么在 $g_u$ 即 $u$ 的子树的合法方案中一共有 $\cfrac{g_u}{k(k-1)}$ 个方案，满足 $l_u,r_u$ 的颜色与这段链两端 $l_u,r_u$ 的颜色相同，所以最终答案就是：
$$
\cfrac{hg_u}{k(k-1)}
$$
时间复杂度 $O(m\log m+m\log n)$，因为要排序 + 矩阵快速幂，或许还要算上预处理逆元的复杂度 $O(k)\sim O(k\log P)$。

```cpp
#include<bits/stdc++.h>
bool MemoryST;using namespace std;
typedef long long ll;
#define mk make_pair
#define open(x) freopen(#x".in","r",stdin),freopen(#x".out","w",stdout)
#define lowbit(x) ((x)&(-(x)))
#define lson l,mid,rt<<1
#define rson mid+1,r,rt<<1|1
#define BCNT __builtin_popcount
#define cost_time (1e3*clock()/CLOCKS_PER_SEC)<<"ms"
#define cost_space (abs(&MemoryST-&MemoryED)/1024.0/1024.0)<<"MB"
const int inf=0x3f3f3f3f;
const ll linf=1e18;
mt19937 rnd(random_device{}());
template<typename T>void chkmax(T&x,T y){x=max(x,y);}
template<typename T>void chkmin(T&x,T y){x=min(x,y);}
template<typename T>T abs(T x){return(x<0)?-x:x;}
const int maxn=2e5+5,P=998244353,maxk=1e6+5;


namespace ModOptions_Plus{
    template<typename T>inline T add(T x){return x;}
    template<typename T,typename...Args>inline T add(T x,Args...args){return(x+=add(args...))>=P?x-P:x;}
    inline void addto(int&x,int y){if((x+=y)>=P)x-=P;}
    template<typename T>inline T mul(T x){return x;}
    template<typename T,typename...Args>inline T mul(T x,Args...args){return 1ll*x*mul(args...)%P;}
    inline void multo(int&x,int y){x=1ll*x*y%P;}
    template<typename T>inline int qp(int x,T y){
        int res=1;for(;y;y>>=1,multo(x,x))
            if(y&1)multo(res,x);
        return res;
    }template<typename T,typename...Args>inline T divv(T x,Args...args){return 1ll*x*qp(mul(args...),P-2)%P;} 
    inline void divto(int&x,int y){x=divv(x,y);} 
    template<typename T,typename...Args>inline T sub(T x,Args...args){return(x=x+P-add(args...))>=P?x-P:x;}
    inline void subto(int&x,int y){if((x=x+P-y)>=P)x-=P;}
}using namespace ModOptions_Plus;


int T,n,m,k;pair<int,int>seg[maxn],new_seg[maxn];int sid[maxn];
int val[maxn<<1],V;inline int dis(int i,int j){return i<=j?j-i:n-i+j;}
int b[maxn],w[maxn];inline int trans(int v){return lower_bound(val+1,val+V+1,v)-val;}
inline void mdf(int i){for(;i<=V;i+=lowbit(i))b[i]++;}inline int ask(int i){int res=0;for(;i;i-=lowbit(i))res+=b[i];return res;}
int st[maxn],top;struct Edge{int to,nxt;}e[maxn];int head[maxn],ecnt;
inline void addEdge(int u,int v){e[++ecnt]=Edge{v,head[u]},head[u]=ecnt;}
int inv[maxk];struct Matrix{
    int n,m,a[2][2];inline Matrix(int n0=0,int m0=0){n=n0,m=m0,a[0][0]=a[0][1]=a[1][0]=a[1][1]=0;}
    int*operator[](const int&x){return a[x];}const int*operator[](const int&x)const{return a[x];}
    inline Matrix operator*(const Matrix&oth)const{
        Matrix res(n,oth.m);for(int i=0;i<n;i++)for(int j=0;j<m;j++)for(int k=0;k<oth.m;k++)
            addto(res[i][k],mul(a[i][j],oth[j][k]));
        return res;
    }
}pw[31],f[maxn];int ans[maxn];
inline ostream&operator<<(ostream&out,const Matrix&oth){
    for(int i=0;i<oth.n;i++)for(int j=0;j<oth.m;j++)out<<oth[i][j]<<" \n"[j==oth.m-1];
    return out;
}
// 这里预处理了转移矩阵的 2 的幂次幂，这样每次就可以把矩阵乘矩阵变成矩阵乘向量，常数砍半
inline void calc(Matrix&cur,unsigned len){
    for(int i=30;~i;i--)if(len&(1u<<i))cur=pw[i]*cur;
}
void dfs(int u){
    vector<pair<pair<int,int>,int>>cur;
    for(int i=head[u],v;i;i=e[i].nxt)dfs(v=e[i].to),cur.emplace_back(seg[v],v);
    sort(cur.begin(),cur.end());int lst=seg[u].first;f[u]=Matrix(2,1),f[u][1][0]=k;
    // cerr<<"[dfs] "<<u<<'\n';
    for(auto[s,v]:cur){
        auto[l,r]=s;if(l!=lst)calc(f[u],l-lst);
        int f0=f[u][0][0],f1=f[u][1][0],g=ans[v];
        int h0=0,h1=0;addto(h0,mul(g,inv[k],f1)),addto(h1,mul(f0,g,inv[k],inv[k-1])),addto(h0,mul(f0,g,sub(inv[k],mul(inv[k],inv[k-1]))));
        f[u][0][0]=h0,f[u][1][0]=h1,lst=r;
    }
    if(lst<seg[u].second)calc(f[u],seg[u].second-lst);
    ans[u]=f[u][0][0];
}
bool MemoryED;int main(){
    for(int i=1;i<=1000000;i++)inv[i]=qp(i,P-2);
    for(scanf("%d",&T);T--;){
        scanf("%d%d%d",&n,&m,&k);
        pw[0]=Matrix(2,2),pw[0][0][0]=k-2,pw[0][0][1]=k-1,pw[0][1][0]=1;
        for(int i=1;i<=30;i++)pw[i]=pw[i-1]*pw[i-1];
        if(m==0){
            Matrix res(2,1);res[1][0]=k,calc(res,n-1);
            printf("%d\n",res[0][0]);continue;
        }V=ecnt=0;
        for(int i=1;i<=m;i++)head[i]=0,sid[i]=i,scanf("%d%d",&seg[i].first,&seg[i].second),seg[i].first--,seg[i].second--,val[++V]=seg[i].first,val[++V]=seg[i].second;
        sort(val+1,val+V+1),V=unique(val+1,val+V+1)-val-1;for(int i=1;i<=m;i++)new_seg[i]=mk(trans(seg[i].first),trans(seg[i].second));
        sort(sid+1,sid+m+1,[&](const int&x,const int&y){return seg[x].first==seg[y].first?seg[x].second>seg[y].second:seg[x].first<seg[y].first;});for(int i=1;i<=V;i++)b[i]=0;
        for(int o=m,i;o;o--)i=sid[o],w[i]=ask(new_seg[i].second),mdf(new_seg[i].second);
        int rt=-1;for(int i=1;i<=m;i++)if(w[i]==m-1){rt=i;break;}else if(w[i]==0){swap(seg[i].first,seg[i].second),rt=i;break;}
        assert(rt!=-1);
        int mov=n-seg[rt].first;for(int i=1;i<=m;i++){
            seg[i].first=((seg[i].first+=mov)>=n?seg[i].first-n:seg[i].first),seg[i].second=((seg[i].second+=mov)>=n?seg[i].second-n:seg[i].second);
            if(seg[i].first>seg[i].second)swap(seg[i].first,seg[i].second);
        }sort(seg+1,seg+m+1,[&](const pair<int,int>&x,const pair<int,int>&y){return x.second==y.second?x.first>y.first:x.second<y.second;}),top=0;
        for(int i=1;i<=m;i++){
            for(;top&&seg[st[top]].first>=seg[i].first;top--)addEdge(i,st[top]);
            st[++top]=i;
        }rt=st[top],dfs(rt);int len=n-seg[rt].second+seg[rt].first+1;
        // 这里复用了 f[rt]
        f[rt]=Matrix(2,1),f[rt][1][0]=k,calc(f[rt],len-1);
        printf("%d\n",mul(f[rt][0][0],ans[rt],inv[k],inv[k-1]));
    }
    return 0;
}
```
