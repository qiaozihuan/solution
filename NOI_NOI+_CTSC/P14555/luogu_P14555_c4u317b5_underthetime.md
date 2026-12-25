## 题意

数轴上有 $n$ 个点 $p_1,p_2,\cdots,p_n$；你要给每个点染成黑色或白色。有 $m$ 种方案，第 $i$ 种方案给定两个区间 $[L_b,R_b],[L_w,R_w]$，表示在染色方案中，需要满足相邻的黑色点之间的距离（坐标差的绝对值）在 $[L_b,R_b]$ 之间，相邻的白色点距离在 $[L_w,R_w]$。你需要选择一种方案，完成染色。定义一组染色方案的权值为满足 $i\in[1,n-1]$ 且 $p_i,p_{i+1}$ 颜色相同的 $i$ 的数量，求权值最小的染色方案，并构造方案。无解请报告。

$n\le 2\times 10^5$，$m\le 50$，$1\le p_i,L_w,R_w,L_b,R_b\le 10^9$。

## 题解

由于 $m\le 50$，所以可以考虑枚举每个方案，对一个方案求最优解，然后选所有方案的最优解作为答案即可。

首先同色点数量等于 $n-1$ 减异色点数量，之后目标就变成了最大化异色点数量。考虑 dp，我做的时候想到的 dp 状态时是：设 $f(i,j)$ 表示 $i$ 是白色、最近的黑点在 $j$（$j<i$）的最大异色点数量，$g(i,j)$ 表示 $i$ 是黑色、最近的白点在 $j$ 的最大数量。以 $f$ 为例（即 $i$ 染成白色），转移有三种：

- $1\sim i-1$ 全是黑色：若可以把 $1\sim i-1$ 全部染黑，则 $f(i,i-1)\gets 1$；
- $i-1$ 是黑色，$1\sim i-2$ 中有白色：枚举离 $i-1$ 最近的白点 $k<i-1$，那么若 $L_w\le p_i-p_k\le R_w$ 则有 $f(i,i-1)\gets g(i-1,k)+1$；
- $i-1$ 是白色，若 $L_w\le p_i-p_{i-1}\le R_w$ 则枚举 $j<i-1$，有 $f(i,j)\gets f(i-1,j)$；否则 $i-1$ 只能是黑点。

$g$ 的转移是对称的，至此有 $O(n^2)$ 的 dp 方法。考虑优化。

- 第一种和第二种操作要求支持：区间查询最大值、插入新决策点 $j=i-1$，并且这个查询区间单调右移。那么就可以维护一个单调队列，随着区间右移增删决策点。
- 第三种操作相当于定期清理除 $j=i-1$ 以外的所有决策点，这个就定期把单调队列里的元素杀光重构就行了。

然后就成功变成了 $O(n)$ 算一次答案。怎么构造方案？在得到最优的 $[L_w,R_w],[L_b,R_b]$ 区间后，再 dp 一次，不过这次要记录所有 $f(i,j)$ 与 $g(i,j)$ 的转移点，但是转移过程中只有 $f(i,i-1),g(i,i-1)$ 的转移点是特殊的，因此只要记 $O(n)$ 个转移点即可。

时间复杂度 $O(nm)$。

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
const int maxn=200005,maxm=55;
int n,m,p[maxn];pair<pair<int,int>,pair<int,int>>s[maxm];
int f[maxn],g[maxn];deque<int>F,G;
inline int solve(int Lw,int Rw,int Lb,int Rb){
    memset(f,-0x3f,sizeof(f)),memset(g,-0x3f,sizeof(g)),F.clear(),G.clear();
    int mxdis=-inf,mndis=inf;for(int i=2,wlst=1,blst=1,wptr=0,bptr=0;i<=n;i++){
        if(mxdis<=Rb&&Lb<=mndis)chkmax(f[i-1],1);
        if(mxdis<=Rw&&Lw<=mndis)chkmax(g[i-1],1);
        for(;wptr+1<i-1&&p[i]-p[wptr+1]>=Lw;wptr++){
            for(;!F.empty()&&g[F.back()]<=g[wptr+1];F.pop_back());
            F.push_back(wptr+1);
        }for(;!F.empty()&&p[i]-p[F.front()]>Rw;F.pop_front());
        for(;bptr+1<i-1&&p[i]-p[bptr+1]>=Lb;bptr++){
            for(;!G.empty()&&f[G.back()]<=f[bptr+1];G.pop_back());
            G.push_back(bptr+1);
        }for(;!G.empty()&&p[i]-p[G.front()]>Rb;G.pop_front());
        if(!F.empty())chkmax(f[i-1],g[F.front()]+1);
        if(!G.empty())chkmax(g[i-1],f[G.front()]+1);
        chkmax(mxdis,p[i]-p[i-1]),chkmin(mndis,p[i]-p[i-1]);
        if(p[i]-p[i-1]<Lw||Rw<p[i]-p[i-1]){G.clear();for(;wlst<i-1;wlst++)f[wlst]=-inf;}
        if(p[i]-p[i-1]<Lb||Rb<p[i]-p[i-1]){F.clear();for(;blst<i-1;blst++)g[blst]=-inf;}
    }int res=-inf;for(int i=1;i<n;i++)chkmax(res,max(f[i],g[i]));
    return n-1-res;
}int f_frm[maxn],g_frm[maxn];
inline void upd_f(int pos,int val,int obj){if(f[pos]<val)f[pos]=val,f_frm[pos]=obj;}
inline void upd_g(int pos,int val,int obj){if(g[pos]<val)g[pos]=val,g_frm[pos]=obj;}
int ans_col[maxn];
inline void final_solve(int Lw,int Rw,int Lb,int Rb){
    memset(f,-0x3f,sizeof(f)),memset(g,-0x3f,sizeof(g)),F.clear(),G.clear();
    for(int i=1;i<n;i++)f_frm[i]=g_frm[i]=-1;
    int mxdis=-inf,mndis=inf;for(int i=2,wlst=1,blst=1,wptr=0,bptr=0;i<=n;i++){
        if(mxdis<=Rb&&Lb<=mndis)upd_f(i-1,1,0);
        if(mxdis<=Rw&&Lw<=mndis)upd_g(i-1,1,0);
        for(;wptr+1<i-1&&p[i]-p[wptr+1]>=Lw;wptr++){
            for(;!F.empty()&&g[F.back()]<=g[wptr+1];F.pop_back());
            F.push_back(wptr+1);
        }for(;!F.empty()&&p[i]-p[F.front()]>Rw;F.pop_front());
        for(;bptr+1<i-1&&p[i]-p[bptr+1]>=Lb;bptr++){
            for(;!G.empty()&&f[G.back()]<=f[bptr+1];G.pop_back());
            G.push_back(bptr+1);
        }for(;!G.empty()&&p[i]-p[G.front()]>Rb;G.pop_front());
        if(!F.empty())upd_f(i-1,g[F.front()]+1,F.front());
        if(!G.empty())upd_g(i-1,f[G.front()]+1,G.front());
        chkmax(mxdis,p[i]-p[i-1]),chkmin(mndis,p[i]-p[i-1]);
        if(p[i]-p[i-1]<Lw||Rw<p[i]-p[i-1]){G.clear();for(;wlst<i-1;wlst++)f[wlst]=-inf;}
        if(p[i]-p[i-1]<Lb||Rb<p[i]-p[i-1]){F.clear();for(;blst<i-1;blst++)g[blst]=-inf;}
    }int res=-inf,j=-1,col=-1;for(int i=1;i<n;i++){
        if(res<f[i])res=f[i],j=i,col=1;
        if(res<g[i])res=g[i],j=i,col=2;
    }for(int i=n;i;i--){
        ans_col[i]=col;if(i==1)break;
        if(j==i-1)col=3-col,j=(col==2?f_frm[j]:g_frm[j]);
    }
}
bool MemoryED;int main(){
    scanf("%d",&n);for(int i=1;i<=n;i++)scanf("%d",&p[i]);
    scanf("%d",&m);for(int i=1;i<=m;i++)scanf("%d%d%d%d",&s[i].first.first,&s[i].first.second,&s[i].second.first,&s[i].second.second);
    int ans=inf,id=-1;for(int i=1;i<=m;i++){
        int cur=solve(s[i].first.first,s[i].first.second,s[i].second.first,s[i].second.second);
        if(cur<ans)ans=cur,id=i;
    }if(ans>=n)puts("0");
    else{
        printf("%d %d\n",id,ans),final_solve(s[id].first.first,s[id].first.second,s[id].second.first,s[id].second.second);
        for(int i=1;i<=n;i++)printf("%d",ans_col[i]);putchar('\n');
    }
    return 0;
}
```
