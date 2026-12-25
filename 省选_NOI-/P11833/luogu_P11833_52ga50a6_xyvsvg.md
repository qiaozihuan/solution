考虑性质 $A$，我们容易发现将所有箱子推到目标位置的最优总时间一定是 $\sum \lvert a_i-b_i\rvert$，只需比较它与 $t$ 的关系即可。

对于性质 $B$，我们考虑什么样的操作顺序是最优的？显然 $t$ 越小的越要优先被满足（可以用邻项交换证明，将 $t$ 更小的放在前面一定不劣）。性质 $B$ 本质上保证了箱子之间互不影响，因此直接计算即可。

性质 $C$ 相当于是性质 $B$ 的拓展，它不保证箱子之间互不影响。不妨设 $x_i$ 表示第 $i$ 个箱子当前的位置。则对于第 $i$ 个箱子，如果第 $i+1$ 个箱子挡住了第 $i$ 个箱子的去路，即 $x_i\leq x_{i+1}\leq b_i$，则我们需要令 $x_{i+1}\gets b_i+1$。不过有可能第 $i+2$ 个箱子又挡住了第 $i+1$ 个箱子的去路，第 $i+3$ 个箱子又挡住了第 $i+2$ 个箱子的去路……所以暴力实现最坏是 $O(n^2)$ 的。

我们考虑这个过程发生了什么，我们令 $x_{i+1}\gets b_i+1$，$x_{i+2}=b_i+2$，$x_{i+3}\gets b_i+3$……即 $x_{i+k}\gets b_i+k$，移项，变形得 $x_{i+k}-(i+k)=b_i-i$，不妨令 $f_i=x_i-i$，则 我们在 $f_i$ 上进行了一次区间覆盖，且代价为 $\sum\limits_{p\geq i\land f_p\leq b_i-i}(b_i-i)-f_i$，设需要操作的数共 $m$ 个，则代价为 $(b_i-i)m-\sum\limits_{p\geq i\land f_p\leq b_i-i}f_i$。因此，我们需要一个数据结构，支持区间求和与区间覆盖。由于每次区间查询后一定紧跟区间覆盖，因此可以使用珂朵莉树来维护（实测比线段树快，难道是我写的线段树太慢了？），不过主要优点在于好写。

接下来，我们考虑可以解决所有数据范围的解法，不难发现它与性质 $C$ 的区别在于 $i$ 左边的数也可能影响 $i$，不过我们对性质 $C$ 的实现并没有要求只能在 $i$ 的右边操作，因此只需要在实现时分讨，检查需要查询左区间还是右区间即可。

代码如下

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
void solve()
{
    int n;
    cin>>n;
    vector<int>a(n+10),b(n+10),p(n);
    vector<ll>t(n+10);
    map<int,int>odt;
    for(int i=1;i<=n;++i)
    {
        cin>>a[i]>>b[i]>>t[i];
        odt[i]=a[i]-i;
    }
    odt[n+1]=INT_MAX;
    odt[0]=INT_MIN;
    iota(p.begin(),p.end(),1);
    sort(p.begin(),p.end(),[&](int i,int j)
         {
             return t[i]<t[j];
         }); // 钦定最优顺序
    auto odiv=[&](int k) //分裂一个颜色段
    {
        auto it=prev(odt.upper_bound(k));
        odt.insert(it,{k,it->second});
    };
    auto assignR=[&](int i,int k) //查询并覆盖右边
    {
        odiv(i);
        auto it=odt.lower_bound(i);
        ll ret=0;
        for(;it->second<k;it=odt.erase(it))
            ret+=(next(it)->first-it->first)*1LL*it->second;
        odt[i]=k;
        return 1LL*(it->first-i)*k-ret;
    };
    auto assignL=[&](int i,int k) //查询并覆盖左边
    {
        odiv(i+1);
        auto it=prev(odt.lower_bound(i+1));
        ll ret=0;
        for(;it->second>k;--it);
        int tmp=(++it)->first;
        for(;it->first<=i;it=odt.erase(it))
            ret+=(next(it)->first-it->first)*1LL*it->second;
        odt[tmp]=k;
        return ret-1LL*(i+1-tmp)*k;
    };
    ll T=0;
    for(int i:p)
    {
        if(a[i]>b[i])
            T+=assignL(i,b[i]-i);
        if(a[i]<b[i])
            T+=assignR(i,b[i]-i);
        if(t[i]<T)
        {
            cout<<"No\n";
            return;
        }
    }
    cout<<"Yes\n";
}
int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    int c,t;
    cin>>c>>t;
    while(t--)
        solve();
    return 0;
}

```
