## 题意

给定 $n$ 个非负整数 $a_1,a_2,\cdots,a_n$。你需要执行 $n-1$ 次操作，每次任意选择 $a$ 中两个数 $x,y$，先将它们从 $a$ 中删掉，然后选择两种操作执行：

- 将 $x+y$ 加入到 $a$ 中；
- 将 $x\operatorname{bitand} y$ 加入到 $a$ 中。

给定 $0\le k<n$，你需要求出在执行恰好 $k$ 次 $x+y$ 的操作的情况下，$a$ 最后剩下的元素的最大值。$T$ 组数据。

$\sum n\le 2\times 10^6,0\le a_i<2^{30}$。

## 题解

首先考虑画出合并过程形成的二叉树，比如说长这样：

![](https://cdn.luogu.com.cn/upload/image_hosting/xhxnaapi.webp)

上面节点的符号表示执行的操作类型。现在我们随便考察二叉树上一条连接根和叶子的链：

![](https://cdn.luogu.com.cn/upload/image_hosting/3dp40k3b.webp)

这条根链满足，在某个 $+$ 上面存在一个 $\&$ 祖先。设在执行完这个 $\&$ 节点的另一个孩子（图中蓝色的 $v$）子树的操作后，得到的值是 $v$；那么在经过 $\&$ 操作后得到的值一定 $\le v$；现在考虑交换 $+$ 和 $\&$，那么最终得到的值一定 $\ge v$。也就是说，**对于任意一条根链，让 $\bold\&$ 在 $\bold +$ 下面一定不劣**，即 $+$ 节点形成包含根节点的连通块。于是原问题就变成了：将所有 $a_i$ 划分成恰好 $k$ 个非空集合，求集合内元素按位与后求和的最大值。

考虑二进制上从高位到低位进行贪心。对于第 $d$ 位，如果所有 $a_i$ 在这一位值相同那怎么分答案都一样，直接跳过不管；否则设有 $x$ 个 $a_i$ 第 $d$ 位是 $1$。

- 当 $x<k$ 时，最优的策略一定是给这 $x$ 个 $a_i$ 每个值单独分一个集合。否则在最终方案中，在第 $d$ 位上是 $1$ 的集合就会至少少一个，不管这个少了 $1$ 的集合在 $0\sim d-1$ 位上有多牛它的贡献都不如 $2^d$。于是我们把这些 $a_i$ 与 $x$ 个集合一起消掉、计算贡献，问题就变成了规模更小的子问题。
- 当 $x\ge k$ 时，可以类似的得到：最优策略是，把所有第 $d$ 位是 $0$ 的全塞进一个集合里，使得剩下 $k-1$ 个集合每个集合第 $d$ 位都是 $1$。那么在之后的决策中，第 $d$ 位是 $0$ 的元素全被绑在了一起，我们就直接取它们的按位与，放进 $a$ 中。本轮会产生 $(k-1)2^d$ 的贡献，剩余元素把第 $d$ 位变成 $0$，集合仍是 $k$ 个，往低位递归就行了。

时间复杂度 $O(n\log V)$。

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
bool MemoryED;int main(){
    ios::sync_with_stdio(0),cin.tie(0);
    int T;for(cin>>T;T--;){
        int n,k;cin>>n>>k;vector<int>a(n);for(int&i:a)cin>>i;
        if(k==1){int ans=(1<<30)-1;for(int v:a)ans&=v;cout<<ans<<'\n';continue;}
        ll ans=0ll;for(int d=29;~d;d--){
            int cnt=0;for(int v:a)if(v&(1<<d))cnt++;
            if(cnt==0)continue;if(cnt==(int)a.size()){ans+=ll(k)<<d;for(int&v:a)v^=1<<d;continue;}
            if(cnt<k){k-=cnt;vector<int>nxt;for(int v:a)if(v&(1<<d))ans+=v;else nxt.push_back(v);a.swap(nxt);}
            else{
                ans+=ll(k-1)<<d;int val=(1<<d)-1;vector<int>nxt;for(int v:a)if(v&(1<<d))nxt.push_back(v^(1<<d));else val&=v;
                nxt.push_back(val);a.swap(nxt);
            }
        }cout<<ans<<'\n';
    }
    return 0;
}
```
