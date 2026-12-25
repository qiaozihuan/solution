> **题意.** 给定你一些数 $\{p_i\}$，你需要挑选出 $k$ 个并排列成 $a_1 \sim a_k$，求下式最小值：
>
> $$ \sum_{i=2}^k a_{i}(1-a_{{i-1}}) $$
>
> 特别地，一共有 $n$ 种不同的 $p_i$，每种有 $c_i$ 个。

套路题，类似 [这道](https://www.luogu.com.cn/problem/P13199)、[这道](https://www.luogu.com.cn/problem/P1080) 的结合体。

先假设我们选定了这些二元组，如何排列？拆贡献得

$$\sum_{i=1}^k a_i -a_1- \sum_{i=2}^k a_ia_{i-1}$$

第一项是定值。考虑固定 $a_1$，由于希望最大化相邻乘积之和，$a_1 \sim a_k$ 必然是顺序的。特别地，我们还希望 $a_1$ 尽可能大，所以 $a$ 必然是降序排序的。

我们如何选二元组？有一个 $\mathcal O(k\sum c)$ 之类的 dp，但是这显然爆了。需要继续观察性质。

假设我们选好了其余的数，目前在选最靠右的数，它的贡献是 $a_k(1-a_{k-1})$，是一个正比例函数且 $k>0$，则我们必然选择最大的 $p$。$a_1$ 同理，也应该选择最小的 $p$。

考虑一个中间的 $a_i$ 能否通过调整法变的更优。由于它的贡献是

$$a_i(1-a_{i-1}-a_{i+1})$$

这是一个正比例函数。我们不知道 $k$ 正负，但是 $a_i$ 要么取最大，要么取最小。

由此，我们选的 $a$ 一定是一段前缀拼上一段后缀。维护前缀长度即可做到 $\mathcal O(n \log n)$ 之类。

贴一个 $\mathcal O(n \log n + k)$ 代码（无法通过本题）。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;

const int N=100005;
int n,k,cc[N];
long double f[N],g[N];
string s;
struct node{
    int x,y,c;
    bool operator<(const node&rhs)const{
        return rhs.y*x<rhs.x*y;
    }
}a[N],mn[N],mx[N];

void solve(){
    cin>>n>>k;
    for(int i=1;i<=n;i++){
        cin>>s>>a[i].c;
        a[i].y=0;
        for(char x:s){
            if(x=='/')a[i].x=a[i].y,a[i].y=0;
            else a[i].y=a[i].y*10+x-'0';
        }
    }
    sort(a+1,a+n+1);
    for(int i=1;i<=n;i++)cc[i]=a[i].c;
    int cnt=1;
    for(int i=1;cnt<=k;i++)
        while(cnt<=k&&a[i].c){
            mn[cnt++]={a[i].x,a[i].y,1};
            a[i].c--;
        }
    cnt=k;
    for(int i=n;cnt;i--)
        while(cnt&&cc[i]){
            mx[cnt--]={a[i].x,a[i].y,1};
            cc[i]--;
        }
    for(int i=2;i<=k;i++)
        f[i]=f[i-1]+1.0*mn[i-1].x/mn[i-1].y*(mn[i].y-mn[i].x)/mn[i].y;
    for(int i=k-1;i;i--)
        g[i]=g[i+1]+1.0*mx[i].x/mx[i].y*(mx[i+1].y-mx[i+1].x)/mx[i+1].y;
    long double ans=min(f[k],g[1]);
    for(int s=1;s<k;s++)
        ans=min(ans,f[s]+g[s+1]+1.0*mn[s].x/mn[s].y*(mx[s+1].y-mx[s+1].x)/mx[s+1].y);
    cout<<ans<<'\n';
}

signed main(){
    cin.tie(0)->sync_with_stdio(false);
    int T;cin>>T;
    cout<<fixed<<setprecision(6);
    while(T--)solve();
}
```
