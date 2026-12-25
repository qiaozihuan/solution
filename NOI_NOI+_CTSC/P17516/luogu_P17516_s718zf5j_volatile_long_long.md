SPJ 题目的样例参考价值不大。

首先容易想到通过正三角形拼接来构造。但这样子的线的数量大约是 $O(n)$ **级别**的，粗略算一下在 $n=5000$ 时会差一万条边左右。这个做法没什么优化空间。

然后观察一下家中常备的立方体，将它以一个角度（我没算，但肯定存在）投影到平面上（相当于穿过留下痕迹），可以让 $8$ 个顶点连接出 $12$ 条边。之后我们可以堆叠立方体来实现，但数量还是不够。

:::info[推导]
设每边 $n$ 个点，那么总边数显然是 $3n(n+1)^2$，换成总点数 $x$ 后得到 $3x+6x^{\frac{2}{3}}+3x^{\frac{1}{3}}$，代入后仍少。
:::

三维不够，那我们就升高维。每次将整个图形沿上次角度的一半复制，延长 $1$ 长度，这样数量是足够的。

:::info[推导]
设 $x+1$ 维时有 $f(x)$ 条边，那么显然有：

$$f(x)=2f(x-1)+2^x$$


当然，$f(0)=1$。

不停代入，得到：

$$f(x)=(x+1)2^x$$

再换成总数 $n$：

$$n(\log_2n+1)$$

显然比题目那个大。
:::

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const double pi=3.1415926535897932;
const double p2=2*pi;
const ll S=8660254037844;
const ll P=5000000000000;
const ll O=10000000000000;
const ll T=7071067811865;
const ll mul=1e13;
map<pair<ll,ll>,bool>mp;
void work(){
    mp.clear();
    int n;
    cin>>n;
    queue<pair<ll,ll>>q;
    while(!q.empty()) q.pop();
    q.push({0,0});
    ll now=1,cnt=0;
    double aph=pi;
    while(n){
        auto [x,y]=q.front();
        q.pop();
        // cout<<now<<" "<<cnt<<" "<<aph<<"\n";
        if(!mp[{x,y}]){
            cout<<x<<" "<<y<<"\n";
            n--;
        }
        mp[{x,y}]=1;
        cnt++;
        if(cnt>now){
            aph/=2.0;
            now*=2;
            cnt=1;
        }
        q.push({x,y});
        q.push({x+1e13*sin(aph),y+1e13*cos(aph)});
    }
}
int main(){
    int T;
    cin>>T;
    while(T--) work();
    return 0;
}
```
