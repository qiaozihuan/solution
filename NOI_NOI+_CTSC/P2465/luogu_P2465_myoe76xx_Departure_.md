## [[SDOI2008] 山贼集团](https://www.luogu.com.cn/problem/P2465)

> 给定一 $n$ 个点的无向树，有 $p$ 间房子，每间房子建在每一个点上都有单独的花费（为负），可以将多间房子建在同一个点上。一间房子的影响集合包含其到根的简单路径上的所有点。有 $Q$ 条信息每条给出 $v$ 和一些房间的编号，含义为若这些房子影响集合交的大小为 $x$，则额外造成 $vx$ 的花费（可正可负）。求建造所有房子能取得的最大花费。
>
> $n\le 100$，$p\le 12$，$Q\le 2^p$。

背包问题，而此题需要解决影响集合交造成的影响，注意到 $p$ 很小，考虑将状压和背包相结合。设 $f(u,s)$ 为 $u$ 子树内，建造房子集合为 $s$，的最大花费。为方便转移，对于每一个 $s$，我们先预处理出 $s$ 中所有点共同影响到某一个点时造成的额外花费 $ext_s$。

考虑转移。对于当前的 $u$ 子树和正在合并的 $v$ 子树，原子树中贡献不变，再加上对 $u$ 的贡献 $ext_s$，容易想到有
$$
f'(u,s)=\max_{s_0\subset s}\{f(u,s_0)+f(v,s\setminus s_0)+ext_s\}
$$
**但是，实现中直接这么做是不对的。**

仔细观察，对于 $u$ 的所有子树，每次合并时都会加上一个 $ext_s$，但实际上只会造成一个 $ext_s$ 的贡献！

于是，我们选择在所有转移完成后再加上 $ext_s$，这样保证了 $ext_s$ 只会被加一遍。具体地，
```cpp
for(int e=eh[u];e;e=eg[e].pre){
    ...
    for(int s=0;s<(1<<p);s++)
        for(int sv=s;sv;sv=(sv-1)&s)
            f[u][s]=max(f[u][s],g[s^sv]+f[v][sv]);
}
for(int s=0;s<(1<<p);s++)f[u][s]+=ext[s];
```
初始化，对于 $f(u,s)$，加上 $s$ 中房子建在 $u$ 的花费即可。统计答案，显然有 $ans=f(1,2^p-1)$。时间复杂度 $O(n3^p)$。

关于时间复杂度为什么有一个 $3^p$ 而不是 $4^p$，我们枚举 $s_0\subset s$ 时每次令 $s_0\gets (s_0-1) \operatorname{and} s$，这样就能跳过所有的 $s_0\not\subset s$，于是枚举的时间复杂度就是 $O(\sum_{i=0}^p \binom{p}{i}\cdot 2^i)=O(\sum_{i=0}^p \binom{p}{i}\cdot 2^i\cdot 1^{p-i})=O(3^p)$。

```cpp
#include<iostream>
#ifdef ONLINE_JUDGE
#define getchar() (p_==q_&&(q_=(p_=b_)+fread(b_,1,s_,stdin),p_==q_)?-1:*p_++)
#define putchar(x_) ((r_-o_<s_)?(*r_++=x_):(flush(),r_=o_,*r_++=x_))
#endif
#define inline inline __attribute__((__always_inline__))
#define flush() fwrite(o_,r_-o_,1,stdout),fflush(stdout)
using namespace std;constexpr int s_=1<<20;char b_[s_],o_[s_],*p_=b_,*q_=b_,*r_=o_;template<class T>inline bool fr(T&x_){x_=0;char c_=0,f_=0;do{if(c_=='-')f_=1;if((c_=getchar())==-1)return 0;}while(c_<48||c_>57);do {x_=x_*10+c_-48;if((c_=getchar())==-1)break;}while(c_>47&&c_<58);if(f_)x_=-x_;return 1;}template<class T>inline void fw(T x_){char d_[40],l_=-1;if(x_<0)x_=-x_,putchar('-');do d_[++l_]=x_%10+48;while(x_/=10);do putchar(d_[l_]);while(~--l_);}

#define i64 long long
constexpr int maxn=100+5;

int n,p;
int a[maxn][maxn];
i64 ext[1<<12];

struct _eg{int pre,v;}eg[maxn*2];int ei=1,eh[maxn];
inline void ea(int u,int v){eg[++ei]={eh[u],v};eh[u]=ei;}

#define lb(x) ((x)&-(x))
i64 f[maxn][1<<12];
void dfs(int u,int lst){
    for(int s=0;s<(1<<p);s++)
        for(int t=s;t;t-=lb(t))
            f[u][s]-=a[u][__lg(lb(t))+1];
    for(int e=eh[u];e;e=eg[e].pre){
        int v=eg[e].v;if(v==lst)continue;
        dfs(v,u);
        static int g[1<<12];copy(f[u],f[u]+(1<<p),g);
        for(int s=0;s<(1<<p);s++)
            for(int sv=s;sv;sv=(sv-1)&s)
                f[u][s]=max(f[u][s],g[s^sv]+f[v][sv]);
                // 不能作g[s^sv]+f[v][sv]+ext[s]，同时初始化部分不应f[u][s]+=ext[s]
                // 否则每次合并时都会加上一个 $ext_s$，但实际上只会造成一个 $ext_s$ 的贡献！
                // 于是选择在所有转移完成后加上ext[s]
                /*
                    hack:
                    3 2
                    1 2
                    1 3
                    1 5 
                    3 3 
                    3 5 
                    1
                    -4 1 1 
                    ans:
                    -8
                */
    }
    for(int s=0;s<(1<<p);s++)f[u][s]+=ext[s];
}

signed main(){
    // ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    // freopen("1.in","r",stdin);
    // freopen("1.out","w",stdout);
    
    fr(n),fr(p);
    for(int i=2,u,v;i<=n;i++)fr(u),fr(v),ea(u,v),ea(v,u);
    for(int i=1;i<=n;i++)for(int j=1;j<=p;j++)fr(a[i][j]);
    int Q;fr(Q);while(Q--){
        int v,c,t=0;fr(v),fr(c);
        while(c--){int x;fr(x);t|=1<<(x-1);}
        ext[t]+=v; // 下面的循环中s>0，取不到ext[t]的情况，于是在此需要加上
        for(int lgh=((1<<p)-1)^t,s=lgh;s;s=(s-1)&lgh)ext[s|t]+=v;
    }
    dfs(1,0);
    fw(f[1][(1<<p)-1]);
    exit((flush(),0));
}
```
