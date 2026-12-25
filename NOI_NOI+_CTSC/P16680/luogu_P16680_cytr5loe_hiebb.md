### 题意

给定 $L$ 和两个长为 $n$ 的序列 $v,m$，将其划分成若干个连续段 $[l_i,r_i]$，要求 $m_{r_i}$ 严格递增，求 $\sum_i (\sum_{j=l_i}^{r_i}v-L)^2$ 的最小值。

### 题解

设 $dp_i$ 表示以 $i$ 为段结尾的最小值，则枚举上一段结尾，有
$$
dp_i=\min_{0\le j<i,m_j<m_i}dp_j+(s_i-s_j-L)^2
$$
其中 $s$ 是 $v$ 的前缀和数组。\
推式子
$$
dp_j+(s_i-s_j-L)^2\\
=dp_j+(s_i-(s_j+L))^2\\
=\textcolor{blue}{dp_j}+\textcolor{green}{s_i^2}+\textcolor{blue}{(s_j+L)^2}\textcolor{red}{-2s_i(s_j+L)}
$$
绿色部分仅和 $i$ 有关，蓝色部分仅和 $j$ 有关，红色部分和两者都有关。

把绿色部分提出来，剩下的部分把 $s_i$ 看作自变量，那么每个 $j$ 都对应了一个一次函数。查询时看作询问 $x=s_i$ 的纵坐标最小值，还要支持插入，用动态开点李超树维护。

那 $m_j<m_i$ 的限制呢？

考虑开 $n$ 棵李超树，第 $x$ 棵李超树储存 $m_i=x$ 的直线，则现在需要单点修改、前缀查询，用树状数组即可。

时间复杂度 $O(n\log n\log V)$，空间复杂度 $O(n\log n)$。

:::success[code]
因为 $m_0=0$，所以实现上树状数组的下标集体 $+1$。
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e5+5,LG=17,INF=1e18,LIM=1e9;
struct line{
    int k,b;
    int val(int x){return k*x+b;}
};
struct LC{
    int tot,ls[N*LG],rs[N*LG];
    line l[N*LG];
    void insert(int &k,int L,int R,line oth){
        if(!k){k=++tot,l[k]=oth;return ;}
        line &lst=l[k];
        int mid=(L+R)>>1;
        if(oth.val(mid)<lst.val(mid)) swap(oth,lst);
        if(oth.val(L)<lst.val(L)) insert(ls[k],L,mid,oth);
        if(oth.val(R)<lst.val(R)) insert(rs[k],mid+1,R,oth);
    }
    int query(int k,int L,int R,int x){
        if(!k) return INF;
        int mid=(L+R)>>1;
        return min(l[k].val(x),x<=mid?query(ls[k],L,mid,x):query(rs[k],mid+1,R,x));
    }
    void insert(int &k,line l){insert(k,1,LIM,l);}
    int query(int k,int x){return query(k,1,LIM,x);}
}tr;
int n,a[N],s[N],L,dp[N],m[N],rt[N];
#define sqr(x) ((x)*(x))
#define lb(k) (k&-k)
void insert(int k,line l){while(k<=n+1) tr.insert(rt[k],l),k+=lb(k);}
int query(int k,int x){int s=INF;while(k) s=min(s,tr.query(rt[k],x)),k-=lb(k);return s;}
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cin>>n>>L;
    for(int i=1;i<=n;i++) cin>>a[i];
    for(int i=1;i<=n;i++) cin>>m[i];
    insert(1,line{-2*L,sqr(L)});
    for(int i=1;i<=n;i++){
        s[i]=a[i]+s[i-1];
        dp[i]=query(m[i],s[i])+sqr(s[i]);
        insert(m[i]+1,line{-2*(s[i]+L),sqr(s[i]+L)+dp[i]});
    }
    cout<<dp[n]<<'\n';
    return 0;
}
```
:::
