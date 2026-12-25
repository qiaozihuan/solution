记  $\text{son}_{x,i}$ 为节点 $x$ 的第 $i$ 个子节点，$\text{siz}_x$ 为以 $x$ 为根的子树的大小。

发现子树的答案有助于处理原问题，考虑 DP。

设 $\text{dp}_x$ 为从 $x$ 出发前最多能待多少天，使得能从 $x$ 出发把以 $x$ 为根的子树 dfs 一遍然后回到 $x$。转移方程如下：

$$\text{dp}_x=\max_{p} \min_{i=1}^{|\text{son}_x|} (\text{dp}_{\text{son}_{x,p_i}}-\sum_{j=1}^{i-1} \text{siz}_{\text{son}_{x,p_j}} - 1)$$

其中， $p$ 为一个从 $1$ 到 $|\text{son}_x|$ 的排列。

枚举全排列自然是不可能的，考虑贪心优化。

令 $d_x$ 表示 $dp_x$，$c_x$ 表示 $2\times \text{siz}_x$。

假设目前有两个子节点 $A,B$ 而我们要决定他们哪个先访问，并且目前已经花了 $\text{pre}$ 的时间来遍历前面的那些节点。

- $A$ 在前：$T \leq T_{\text{AB}} = \min(d_A - \text{pre},\; d_B - \text{pre} - c_A)=\min(d_A,d_B-c_A)-\text{pre}$
- $B$ 在前：$T \leq T_{\text{BA}} = \min(d_B - \text{pre},\; d_A - \text{pre} - c_B)=\min(d_B,d_A-c_B)-\text{pre}$

显然：$\min(d_A, d_B - c_A) \ge \min(d_B, d_A - c_B) \iff d_A + c_A \le d_B + c_B$

所以把子节点按 $d_v+c_v$ 升序排序最优。

这样一来相当于确定了 $p$，按一开始的那个转移方程去算就行了。

**注意 $dp_1$ 并不是题目要求的答案，因为题目并没有说回到 $1$。** 所以可以通过枚举最后到达的子树可以求得答案。

设 $\text{ans}_x$ 为从 $x$ 出发前最多待多少天，使得能从 $x$ 出发把以 $x$ 为根的子树中每个节点至少访问一次。

$$\text{ans}_x=\max_{k=1}^{|\text{son}_x|} \min(\min_{i\neq k}\lbrace\text{dp}_{\text{son}_{x,q_i}}-\sum_{j=1}^{i-1} {\text{siz}_{\text{son}_{x,q_j}} }\times [j\neq k]- 1\rbrace, \text{ans}_{son_{x,p_k}}-1-\sum _{j=1}^{|\text{son}_x|}\text{siz}_{\text{son}_{x,q_j}}\times [j\neq k])$$

其中 $q$ 为节点按 $d_v+c_v$ 升序排序时的排列 $p$。

考虑前缀和优化，维护

$$\text{dp}_{\text{son}_{x,q_i}}-\sum_{j=1}^{i-1} {\text{siz}_{\text{son}_{x,q_j}} }- 1$$

的前后缀 $\min$，中间拎出来一颗以 $v$ 为根的子树就相当于让一段后缀 $\min$ 加上了 $c_v$。

```cpp
#include<set>
#include<map>
#include<cmath>
#include<queue>
#include<bitset>
#include<random>
#include<vector>
#include<string>
#include<climits>
#include<cstring>
#include<iostream>
#include<algorithm>
//#define int long long
#define ppc __builtin_popcountll
using namespace std;
const int maxn=100004;
int n,k,u,v,a[maxn],siz[maxn],dp[maxn],dp2[maxn];
vector<int> g[maxn];

void dfs(int ver,int fa){
    siz[ver]=1;
    vector<pair<int,int>> v;
    for(int i:g[ver]){
        if(i==fa)
            continue;
        dfs(i,ver);
        siz[ver]+=siz[i];
        v.push_back({dp[i]+2*siz[i],i});
    }
    dp[ver]=min(a[ver],a[ver]+k-2*siz[ver]);
    dp2[ver]=INT_MIN;
    if(v.size()==0){
        dp2[ver]=a[ver];
        return ;
    }
    sort(v.begin(),v.end());
    int sz=(int)v.size(),pre_sum=0;
    vector<int> ti,pre,suf(sz+1);
    for(auto [val,i]:v){
        dp[ver]=min(dp[ver],dp[i]-pre_sum-1);
        ti.push_back(dp[i]-pre_sum-1);
        if(pre.empty())
            pre.push_back(dp[i]-1);
        else
            pre.push_back(min(ti.back(),pre.back()));
        pre_sum+=2*siz[i];
    }
//    puts("line48");
    suf[sz]=1e9;
    for(int i=sz-1;i>=0;i--){
        suf[i]=min(suf[i+1],ti[i]);
        int tmp=1e9;
//        tmp=min(tmp,min(dp2[v[i].second]+1,a[ver]+k)-2*(siz[ver]-siz[v[i].second]));
        tmp=min(tmp,dp2[v[i].second]+1-2*(siz[ver]-siz[v[i].second]));
        tmp=min(tmp,a[ver]+k-2*(siz[ver]-siz[v[i].second]));
        tmp=min(tmp,a[ver]);
        if(i==0)
            tmp=min(tmp,suf[1]+2*siz[v[0].second]);
        else{
            tmp=min(tmp,pre[i-1]);
            tmp=min(tmp,suf[i+1]+2*siz[v[i].second]);
           
        }
        dp2[ver]=max(dp2[ver],tmp);
    }
//    printf("ver:%d\n",ver);
//    puts("pre:");
//    for(int i:pre)
//        printf("%d ",i);
//    puts("");
//    puts("suf:");
//    for(int i:suf)
//        printf("%d ",i);
//    puts("");
}

signed main(){
//    scanf("%d",&T);
//    while(T--){
//        
//    }
    scanf("%d %d",&n,&k);
    for(int i=1;i<n;i++){
        scanf("%d %d",&u,&v);
        g[u].push_back(v);
        g[v].push_back(u);
    }
    for(int i=1;i<=n;i++)
        scanf("%d",&a[i]);
    dfs(1,0);
//    puts("dp:");
//    for(int i=1;i<=n;i++)
//        printf("%d ",dp[i]);
//    puts("");
//    puts("dp2:");
//    for(int i=1;i<=n;i++)
//        printf("%d ",dp2[i]);
//    puts("");
    printf("%d\n",max(-1,dp2[1]));
    return 0;
}
/**
5 4
 1 2
 1 3
 2 4
 2 5
 3 4 9 8 7
 */
```
为了抢题解首杀写的这个题。求过。
