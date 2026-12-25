# Solution of P7316

题意较为简单，说的很清楚。

转换一下大概就是一开始所有草地的值为 $0$，每次操作前所有草地加 $1$。

然后把一块菱形的区域设置为零。

### 思路

让我们开始思考如何快速维护这样的操作。

前来看看要求的东西：最后的草地数量。

我们设第 $i$ 天（$1 \le i \le k$）有多少个草地 **最后一次被置为零的时间** 是第 $i$ 天的答案为 $C_i$。

那么对于每一个 $i$，对最后答案的贡献为 $C_i \times (k-i)$，因为这样的草坪涨了 $k-i$。

再设 $C_0$ 为没有清空的点，贡献为 $k\times C_0$。

我们现在考虑怎么算 $C_i$。

---

考虑按行枚举。

假设我们在第 $x$ 行。

我们可以倒序枚举天数，设现在的天数为 $i$。

那么我们找到在第 $i$ 天的列的上界与下届，设为 $L$ 和 $RR$。

::::info[寻找方法]

首先找到这一行距离修改点的距离 $dx=|x-X_i|$。

设最大的 $dy=|y-Y_i|$

由题一定有 $dx^2+dy^2\le R_i^2$

所以得出 $dx$ 后即可算出 $dy$ 的极限值，及算出 $L,RR$。

:::success[Code]

```cpp
int dx=abs(x-X[i]);
if(dx>R[i]) continue;
int dy2=R[i]*R[i]-dx*dx;
int dy=(int)floor(sqrtl(dy2));
int L=Y[i]-dy,RR=Y[i]+dy;
```

:::

::::

但如果直接叫这段区间的长度加入 $C_i$ 的话会有概率重复加上已经计算过的点（或者说就是有些点在 $i$ 天被改过但不是最后一次，也被加进去了）。

所以我们直接用 vector 维护若干区间，保证按 $L$ 排序且不重合。

这样其实就可以枚举每个区间并把交集部分去掉了。

### Code

```cpp
#include <bits/stdc++.h>
#define endl '\n'
#define int long long
using namespace std;
int n;
int m;
int k;
int c[105];
int X[105],Y[105],R[105];
signed main(){
    cin>>n>>m>>k;
    for(int i=1;i<=k;i++){
        cin>>X[i]>>Y[i]>>R[i];
    }
    for(int x=1;x<=n;x++){
        // cerr<<x<<":"<<endl;
        vector<pair<int,int> > v;
        for(int i=k;i>=1;i--){
            int dx=abs(x-X[i]);
            if(dx>R[i]) continue;
            int dy2=R[i]*R[i]-dx*dx;
            int dy=(int)floor(sqrtl(dy2));
            int L=Y[i]-dy,RR=Y[i]+dy;
            // cerr<<L<<" "<<RR<<endl;
            int sum=0;
            for(auto [l,r] : v){
                if(r<L || l>RR){
                    continue;
                }
                int sub=min(RR,r)-max(L,l)+1;
                sum+=max(0ll,sub);
            }
            sum=RR-L+1-sum;
            if(sum>0){
                c[i]+=sum;
            }
            int p=0;
            while(p<v.size() && v[p].first<L){
                p++;
            }
            v.insert(v.begin()+p,{L,RR});
            while(p>0 && v[p-1].second>=v[p].first-1){
                // cerr<<"erase "<<p<<endl;
                v[p-1].second=max(v[p-1].second,v[p].second);
                v.erase(v.begin()+p);
                p--;
            }
            while(p<v.size()-1 && v[p].second>=v[p+1].first-1){
                // cerr<<"erase "<<p+1<<endl;
                v[p].second=max(v[p].second,v[p+1].second);
                v.erase(v.begin()+p+1);
            }
            // cerr<<"v:\n";
            // for(auto [l,r] : v){
            //     cerr<<l<<" "<<r<<endl;
            // }
            // cerr<<endl;
        }
    }
    int ans=0;
    for(int i=1;i<=k;i++){
        ans+=c[i]*(k-i);
    }
    int sum=0;
    for(int i=1;i<=k;i++){
        sum+=c[i];
    }
    sum=n*m-sum;
    cout<<ans+sum*k<<endl;
    return 0;
}
```

完结散花!!!
