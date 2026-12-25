### 题意

给你初始 $p_i = i$ 的排列，给你 $m$ 个操作 $k_i$，第 $i$ 个操作表示把 $[1 , i]$ 循环右移一位。问你你接着他的操作接着做，能得到多少个最终排列是操作次数最少的。$1 \le t,\sum n,\sum m \le 407693$。

### 做法

人家的操作等价于你把 $p_{k_i}$ 提到最前面。那你考虑一个最终排列的最少操作次数是什么。肯定贪心取，简单想一下这像一个栈，你这一位不满足条件，那肯定立马动一下，不然越到后面拖得越远。首先直接一步一步改是 $n$ 次的，不难发现你能减少步数的只有这个位置是原最长升序后缀里的点。那你操作次数也就是 $n-L$ 了，$L$ 为最长升序后缀长度。

看看部分分，考虑 $m=1$ 怎么做。你设当前这个最长升序后缀集合为 $B$，这个 $k_1$ 为了方便简化称 $k$。先把式子写出来，我们再一步一步解释：

$$
\sum_{i=1}^{n-1} (C_{n-1}^i - C_{n-k}^i) \cdot (n - 1 - i)!
$$

枚举的 $i$ 表示 $B$ 的大小。你把 $k$ 扣出去，剩下的 $n-1$ 个数先随便选出 $i$ 个作为 $B$。但是还不是都能取，当你取的所有 $B_i$ 都比 $k$ 大，最长升序后缀显然可以带上 $k$。那我们就不让他都比 $k$ 大，也就是减去 $n - k$ 个比 $k$ 大的里边选 $i$ 个的情况，剩下没被选进 $B$ 的顺序随便排，乘以 $n - 1 - i$ 的阶乘。

我们拿到了 $35$ 分，考虑怎么把 $m=1$ 推广一下。考虑你能通过一些手段模拟出他给你操作完的序列吧，你还不能变劣，同一个数不能操作多遍。你还是想找 $B$，但由于 $B$ 会被 $k$ 隔开，那 $B$ 只能在 $k_1$ 右边取了，那这不就是 $m=1$ 吗？

我们把序列每个值分成两类：

- $k_2 , k_3 \dots k_m$ 以及没有被选到 $B$ 里的，他们显然最终都会到 $k_1$ 左边。

- 被选到 $B$ 里的。

那么最后答案是：

$$
\sum_{i=1}^{n-m} (C_{n-m}^i - C_{n-m-cnt}^i) \cdot (n-m-i)!
$$

同上，$i$ 表示 $B$ 的大小，从剩下的 $n-m$ 个可操作的数选 $i$ 个作为 $B$，$cnt$ 表示剩下可以被选的有多少比 $k_1$ 小的，由于 $B$ 中不能所有值都比 $k_1$ 大，那就减去选的都比 $k_1$ 大的，剩下没被选进去的随便排，乘以阶乘。

### Code.

你想快速知道他给你操作完之后哪些还能被操作，那就维护一个树状数组，他里边的值只有 $0$ 和 $1$，表示第 $i$ 个位置是否还能被操作，修改我们就只需要二分出第 $k_i - i + 1$ 个 $1$ 置成 $0$ 就好了。如果给你的一个数他改了多次，那以后怎么走都不是最优，直接输出 $0$ 就好。时间复杂度 $O(n \log^2 n)$

```cpp
#include<bits/stdc++.h>
const int mod=998244353;
using namespace std;
#define int long long
int fac[407695];
int inv[407695];
int qpow(int a,int b){
    int res=1;
    while(b){
        if(b&1) res=res*a%mod;
        a=a*a%mod;
        b>>=1;
    }
    return res;
}
int C(int n,int m){if(n<m){return 0;}return fac[n]*inv[m]%mod*inv[n-m]%mod;}
int t,n,m;
int a[407695];
int cnt[407695];
struct BIT{
    int c[407695];
    int query(int x){
        int ans=0;
        for(;x;x-=x&-x) ans+=c[x];
        return ans;
    }
    void update(int x,int y){
        for(;x<=n;x+=x&-x) c[x]+=y;
    }
    int kth(int k){
        int l=1,r=n;
        while(l<=r){
            int mid=l+r>>1;
            if(query(mid)<k) l=mid+1;
            else r=mid-1;
        }
        return l;
    }
}tree;
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin>>t;
    fac[0]=inv[0]=1;
    for(int i=1;i<=407693;i++){fac[i]=fac[i-1]*i%mod;inv[i]=qpow(fac[i],mod-2);}
    while(t--){
        bool flag=1;
        int x=0;
        int ans=0;
        cin>>n>>m;
        for(int i=1;i<=n;i++){tree.c[i]=0;}
        for(int i=1;i<=n;i++){tree.update(i,1);}
        for(int i=1;i<=m;i++){
            int k;
            cin>>k;
            if(!x) x=k;
            if(k>n||k<i||!flag){flag=0;continue;}
            int id=tree.kth(k-i+1);
            tree.update(id,-1);
        }
        int cnt=tree.query(x);
        for(int i=1;i<=n-m;i++){
            ans=(ans+(C(n-m,i)-C(n-m-cnt,i)+mod)%mod*fac[n-m-i]%mod)%mod;
        }
        cout<<ans*flag<<"\n";
    }
    return 0;
}
```
