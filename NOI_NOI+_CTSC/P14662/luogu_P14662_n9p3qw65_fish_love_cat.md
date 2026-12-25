Update：3.15 修改了一处公式的格式错误。

---

经典结论：

对于函数

$$f(n)=\operatorname\oplus_{i=1}^ni$$

我们有

$$f(n) = \left\{\begin{aligned} n \space (n \equiv 0 \pmod 4) \\ 1 \space (n \equiv 1 \pmod 4) \\n+1 \space (n \equiv 2 \pmod 4) \\0 \space (n \equiv 3\pmod 4) \end{aligned}\right.$$

怎么证都可以，你手动模拟几位会发现出现了这样的循环，于是一定是对的。

当然打表也可以说明 $n\le 100$ 时有这样的规律。

---

回到本题，没什么思路不妨先写点显然的部分分。

下述分讨中，如果存在 $x$ 满足某个正在讨论的情况，但它同时也满足在前文已经讨论过的某个情况，那么当做先讨论的那种情况处理。

当 $n=1$ 显然没有边就是对的。

考虑 $n=2^k$ 的情况，注意到 $n$ 最高位的这个 $1$ 别人眼里无法消去，自己眼里无法得到，于是必爆。

考虑 $f(n)=0$，显然可以构造一棵菊花，此时所有点获得的权都是根。

考虑菊花的本质，其实是把点分成了异或和相同的两组，然后互相连边。所以事实上不止菊花是对的。

然而当 $f(n)\ne0$，我们无法得到这样的分组方案。容易发现偶数组是不可能分出来的。

那就分奇数组试试。考虑一个最简单的，分成三组。

如果可以分成功，我们让每一个点向非同组的所有点连边，于是就能做到所有点获得的权都是 $0$。

那么就让我们开分吧。

根据异或性质，显然有每一组的异或和均为 $f(n)$。

然后卡住了。因为 $f(n)$ 千变万化似乎找不到一个统一的分组算法。

……吗？

$f(n)$ 的规律就在开头，考察选手有没有背过经典结论或者试着打表或者 OEIS 神力。

之前做过应用这个结论的题，于是开始我常常追忆过去了。

有了这个结论这题就变成一眼的了。~~我写挂了于是少了 20pts /qd~~

让我们进行一个讨的分。

当 $f(n)=n$ 时，把 $n$ 单独拎出来做一组，然后设 $d=\text{lowbit}(n)$，我们把 $n-d$ 和 $d$ 单独拎出来做一组，剩下的做一组。

当 $f(n)=1$ 时，把 $1$ 单独拎出来做一组，把 $2$ 和 $3$ 单独拎出来做一组，剩下的做一组。

当 $f(n)=n+1$ 时，把 $1$ 和 $n$ 拉出来做一组，$2$ 和 $n-1$ 拉出来做一组，剩下的做一组。

当 $f(n)=0$ 时，见上文。

结合每个分支的 $n$ 的二进制下的特点，容易发现构造是正确的。

于是做完了啊。

```cpp
#include<bits/stdc++.h>
#define lowbit(x) x&(-x)
using namespace std;
bool check(int x){
    int sum=0;
    while(x){
        sum+=x&1;
        x>>=1;
    }
    return sum==1;
}
bool xo(int n){
    int ans=0;
    for(int i=1;i<=n;i++)ans^=i;
    return ans;
}
void s0lve(int n){
    cout<<n-1<<'\n';
    for(int i=1;i<n;i++)
    cout<<i<<' '<<n<<'\n';
}
void solve(){
    int n;
    cin>>n;
    if(n==1){
        puts("0");
        return;
    }
    if(check(n)){
        puts("-1");
        return;
    }
    if(xo(n)==0){
        s0lve(n);
        return;
    }
    vector<pair<int,int>>ans;
    if(n%4==1){
        for(int i=2;i<=n;i++)ans.push_back({1,i});
        for(int i=4;i<=n;i++)ans.push_back({2,i});
        for(int i=4;i<=n;i++)ans.push_back({3,i});
    }
    if(n%4==2){
        for(int i=2;i<n;i++)
        ans.push_back({1,i}),
        ans.push_back({n,i});
        for(int i=3;i<n-1;i++)
        ans.push_back({2,i}),
        ans.push_back({n-1,i});
    }
    if(n%4==0){
        for(int i=1;i<n;i++)
        ans.push_back({i,n});
        int a=lowbit(n);
        int b=n-a;
        for(int i=1;i<n;i++)
        if(i!=a&&i!=b)
        ans.push_back({i,a}),
        ans.push_back({i,b});
    }
    cout<<ans.size()<<'\n';
    for(int i=0;i<ans.size();i++)cout<<ans[i].first<<' '<<ans[i].second<<'\n';
}
int main(){
    int t;
    cin>>t;
    while(t--)solve();
    return 0;
}
//「史旺坎德尔的确很厉害。不过他的厉害之处不在于即兴组成咒迹，也不在于能够控制自律展开的咒迹。这些终究只是才华，是他能力之下的附属品。」

//『……能力？』

//「一旦认准自己该做什么，他就会采取最妥善的方法，以最短的距离朝目标勇往直前，舍弃其他一切珍贵、不想失去的事物。这才是史旺最厉害的地方。最强咒迹师这个头衔对他而言，也不过是一张方便使用的手牌罢了。」
```
