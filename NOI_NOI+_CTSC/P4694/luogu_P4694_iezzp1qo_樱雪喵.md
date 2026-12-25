题意可以转化为把 $k$ 对 $a_i$ 和 $b_j$ 配对，要求每对的 $i\le j$，最小化总代价。  
设 $f(i)$ 表示共生产 $i$ 个光盘的最小代价。发现 $f$ 是一个下凸函数，可以使用 wqs 二分。

这里我们给每次配对操作一个附加权值 $-t$，考虑在没有配对数限制的情况下怎么求答案。  
从小到大枚举 $i$，将 $a_i$ 加入候选，考虑 $b_i$ 的配对情况。这样做的好处是所有在候选集合内的 $a_i$ 都满足先后顺序的限制。  
对 $a_i$ 维护一个小根堆。那么 $b_i$ 分为三种情况：
- 和以前没配对过的 $a_j$ 配对；
- 把一个以前配对过的 $a_j$ 拆开，再让它和 $b_i$ 配对；
- 如果上面两种不能让答案更优，不配对。

对于第二种情况，我们可以反悔贪心，在 $a_j$ 匹配后，把它对应的 $-b_i+t$ 放进小根堆。这样在下次匹配时，$-b_j+t+b_i-t$ 就消掉了上一次对答案的已有贡献。

这里需要同时维护堆中的每个元素是否被匹配过，以求出匹配数。  

根据二分的实现方式，如果斜率恰好切到了凸壳的一条边上，我们希望在代价相同的情况下找到匹配数最少的切点。也就是说在贪心匹配时，要注意在代价相同的情况下优先匹配已经匹配过的点，否则无法通过 hack。  
然后就是注意 wqs 二分经典错误，减掉附加权值的贡献应该用 $k$ 而不是实际选出来的匹配数。  

时间复杂度 $O(n\log V\log n)$。

```cpp
#define int long long
const int N=5e5+5;
int n,k,a[N],b[N];
#define pii pair<int,int>
#define fi first
#define se second
priority_queue<pii,vector<pii>,greater<pii> >q;
int ans;
il int check(int t)
{
    while(!q.empty()) q.pop();
    ans=0; int cnt=0;
    for(int i=1;i<=n;i++)
    {
        q.push(pii(a[i],0));
        if(b[i]+q.top().fi-t>0) continue;
        int now=q.top().fi;
        ans+=q.top().fi+b[i]-t;
        if(!q.top().se) cnt++;
        q.pop(); q.push(pii(-b[i]+t,-1));
    }
    return cnt;
}
signed main()
{
    n=read(),k=read();
    for(int i=1;i<=n;i++) a[i]=read();
    for(int i=1;i<=n;i++) b[i]=read();
    int l=0,r=2e9;
    while(l<r)
    {
        int mid=(l+r+1)>>1;
        if(check(mid)<=k) l=mid;
        else r=mid-1;
    }
    check(l);
    printf("%lld\n",ans+k*l);
    return 0;
}
```
