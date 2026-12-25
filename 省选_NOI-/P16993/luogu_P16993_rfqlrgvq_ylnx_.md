## 思路

令 $c$ 为最大值的数量，按照题目的意思贪一下可以得出：每次操作让 $\lfloor c/2 \rfloor$ 个最大值和其他值一起操作，剩下最大值一起不操作。

然后对于每个值都相等的长度为 $n$ 的序列，操作几下就能发现：每经过 $\lfloor \log_2 n \rfloor + 1$ 次，这个值会增加 $\lfloor \log_2 n \rfloor$。这也特别容易证明，因为增加的过程每个数都会成为一次最大值，不然不是一个周期，那显然 $\lfloor \log_2 n \rfloor + 1$ 次过后就都成为过一次最大值了，就完成一次周期了。

然后模拟一下这个周期。对于任意一个取值只有一个序列的序列，经过 $k$ 次后的状态都是可预测的，所以维护一下这个东西即可。肯定是从大到小维护，因为有可能小的变大的时候大的变得更大了，处理到大的时候乱七八糟不好处理，所以从大到小维护，每次把一个值的所有数都抬起来，每次维护完后维护后的数都是一个值。

具体来说这个模拟：当前前面有一段长度为 $l_1$、值为 $x$ 的序列，当前一个长度为 $l_2$、值为 $y$ 的序列。每操作 $\lfloor \log_2 l_1 \rfloor + 1$ 次，$y$ 的值会加上 $\lfloor \log_2 l_1 \rfloor + 1$，但 $x$ 只加 $\lfloor \log_2 l_1 \rfloor$，所以选择操作 $x-y$ 个周期，也就是 $(x-y)\bigl(\lfloor \log_2 l_1 \rfloor + 1\bigr)$，让 $x$ 和 $y$ 一样大合并起来。然后每次判一下有没有超过第一个数就行了。超了怎么计算答案呢？再观察一下上面说的周期，其实只有最后一次操作最大值没有变，所以操作和最大值的差的次数就可以超过最大值了。然后这个显然需要满足和最大值的差不超过 $\log$，所以把整个序列抬到差小于 $\log$ 的值就行了，这个很好抬，然后没什么难度了，就是别把自己绕死。

代码：
```cpp
#include<bits/stdc++.h>
#define int long long
#define rep(i,l,r) for(int i=l;i<=r;i++)
#define per(i,l,r) for(int i=l;i>=r;i--)
#define pb push_back
#define ull unsigned long long
using namespace std;
const int N=1e5+5;
int n;
int a[N];
int lg[N];
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n;
    rep(i,2,n)lg[i]=lg[i>>1]+1;
    rep(i,1,n)cin>>a[i];
    sort(a+1,a+1+n,greater<int>());
    int tp=0;
    int ts=0;
    int ans=0;
    int pos=2;
    int opos=pos;
    while(pos<=n&&a[pos+1]==a[pos])pos++;
    opos=pos++;
    while(pos<=n){
        while(pos<=n&&a[pos+1]==a[pos])pos++;
        if(pos==opos)break;
        int d=a[2]+tp-a[pos]-ts;
        if(a[2]+tp+d*lg[opos-1]>a[1]){
            int cnt=(a[1]-a[2]-tp)/lg[opos-1]*(lg[opos-1]+1);
            ans+=cnt+(a[1]-a[2]-tp)%lg[opos-1];
            cout<<ans;
            return 0;
        }
        tp+=d*lg[opos-1];
        ts+=d*(lg[opos-1]+1);
        ans+=d*(lg[opos-1]+1);
        opos=pos++;
    }
    int d=a[1]-a[2]-tp;
    int cnt=(d)/lg[n-1]*(lg[n-1]+1);
    ans+=cnt+d%lg[n-1];
    cout<<ans;
    return 0;
}
```
