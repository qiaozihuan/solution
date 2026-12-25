好题。

考虑这样一个构造方案：

- 第一次询问 $\{(0,1),(0,2),(0,3)\}\cup\{(i-1,i)\mid i\in[4,n-1]\}$。
- 第二次询问 $\{(1,2),(2,3),(1,3)\}\cup\{(1,i)\mid i\in[4,n-1]\}$。

记 $\operatorname{sum}(x,y)$ 表示 $a_x+a_y$ 的值。

容易发现，如果我们知道了 $a_1$ 这个值是多少，那么只需要将第二次询问的结果正确分配，$a_4,a_5,\dots,a_{n-1}$ 的值便全部被确定。

因为本题数据在 $[0,10^{18}]$ 范围内随机，所以有个很强的性质，就是 $\operatorname{sum}(x_0,y_0)=\operatorname{sum}(x_1,y_1)$ 这个条件在 $x_0\neq x_1$ 或 $y_0\neq y_1$ 的条件下达成的概率极低，减法是同理的。

把这两次询问返回结果的数列两两求和，，因为 $\operatorname{sum}(0,1)+\operatorname{sum}(2,3)=\operatorname{sum}(0,2)+\operatorname{sum}(1,3)=\operatorname{sum}(0,3)+\operatorname{sum}(1,2)$，且有上述性质，$a_0+a_1+a_2+a_3$ 这个值在这 $(n-1)^2$ 个和里面出现次数是最多的，所以容易找出 $\{\operatorname{sum}(0,1),\operatorname{sum}(0,2),\operatorname{sum}(0,3)\}$ 和 $\{\operatorname{sum}(1,2),\operatorname{sum}(2,3),\operatorname{sum}(1,3)\}$ 这两个无序集合。

因为 $\operatorname{sum}(1,2)+\operatorname{sum}(2,3)+\operatorname{sum}(1,3)=2(a_1+a_2+a_3)$，而 $\operatorname{sum}(0,1)+\operatorname{sum}(0,2)+\operatorname{sum}(0,3)=3a_0+(a_1+a_2+a_3)$，所以可以直接求出 $a_0$ 的值以及 $\{a_1,a_2,a_3\}$ 这个无序集合。

为了分别求出 $a_1,a_2,a_3$，而 $\operatorname{sum}(3,4)-\operatorname{sum}(1,4)=a_3-a_1$，考虑在 $\{(i-1,i)\mid i\in[4,n-1]\}$ 以及 $\{(1,i)\mid i\in[4,n-1]\}$ 这两个询问返回的结果（需要分别把 $\{(0,1),(0,2),(0,3)\}$ 和 $\{(1,2),(2,3),(1,3)\}$ 从结果里面提前去掉）找到 $\operatorname{sum}(3,4)$ 和 $\operatorname{sum}(1,4)$。还是考虑在两个返回数列中各选一个相减，极大概率会只有一种选取方案使得两两相减的结果是 $a_3-a_1$。可以在 $a_1,a_2,a_3$ 这三个数中枚举全排列，然后看是否存在一种合法的选取方案使得相减后结果是 $a_3-a_1$，如果有，那 $a_1,a_2,a_3$ 就可以确定了，出错几率很低，因为前面的性质。

接下来确定剩下的所有数，以 $a_4$ 为例。仍然是两个返回结果中各选一个枚举，如果差是 $a_3-a_1$，则这两个结果大概率就是 $\operatorname{sum}(3,4)$ 和 $\operatorname{sum}(1,4)$ 了。后面的数也是以此类推。

复杂度瓶颈在于最后确定所有数的值，所以是 $\Theta(n^3)$ 的。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
#define fr first
#define sc second
vector<ll>game(int n);
vector<ll>ask(vector<int>x,vector<int>y);
void del(vector<ll>&x,ll k){
    vector<ll>rs;
    bool sb=1;
    for (auto i:x){
        if (sb&&i==k) sb=0;
        else rs.push_back(i);
    }
    x=rs;
}
vector<ll>game(int n){
    vector<int>a1,a2,b1,b2;
    vector<ll>r1,r2,ans(n,0),v123;
    a1={0,0,0},a2={1,2,3};
    for (int i=3;i<n-1;i++)
        a1.push_back(i),a2.push_back(i+1);
    r1=ask(a1,a2);
    b1={1,2,3},b2={2,3,1};
    for (int i=4;i<n;i++)
        b1.push_back(1),b2.push_back(i);
    r2=ask(b1,b2);
    map<ll,vector<pair<ll,ll> > >mp;
    ll mx=0,id=0;
    for (auto i:r1)
        for (auto j:r2){
            mp[i+j].push_back({i,j});
            if (mp[i+j].size()>mx){
                mx=mp[i+j].size();
                id=i+j;
            }
        }
    ll s123=0;
    for (auto i:mp[id]){
        ll x=i.fr,y=i.sc;
        ans[0]+=x,s123+=y;
        del(r1,x),del(r2,y);
    }
    s123>>=1;
    ans[0]=(ans[0]-s123)/3ll;
    for (auto i:mp[id])
        v123.push_back(i.fr-ans[0]);
    bool sb=1;
    for (int i=0;i<=2&&sb;i++)
        for (int j=0;j<=2&&sb;j++){
            if (i==j) continue;
            for (auto x:r1){
                for (auto y:r2)
                    if (x-y==v123[i]-v123[j]){
                        sb=0;
                        ans[1]=v123[j];
                        ans[3]=v123[i];
                        ans[2]=v123[3-i-j];
                        break;
                    }
                if (!sb) break;
            }
        }
    for (int i=4;i<n;i++){
        bool sb=1;
        ll tx=0,ty=0;
        for (auto x:r1){
            for (auto y:r2)
                if (x-y==ans[i-1]-ans[1]){
                    sb=0,tx=x,ty=y;
                    break;
                }
            if (!sb) break;
        }
        del(r1,tx),del(r2,ty);
        ans[i]=tx-ans[i-1];
    }
    return ans;
}
```
