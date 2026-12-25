感谢 [q1uple](https://www.luogu.com.cn/user/539133) 大蛇讲解杨表做法。

首先根据杨表构造的那个算法你可以知道样表的第一行就是这个排列的最长上升子序列。

然后你又知道一个定理：任意两个相同形状的杨表（填数可能不同），可以与排列建立一一对应。

那么思路就很明显了，枚举所有形状的杨表，用勾长公式求出杨表数量，杨表数量乘上杨表第一行长度的和除以总方案数即为答案。

写成式子即为：

$$
\dfrac{\sum\limits_{\lambda \vdash n} d_{\lambda}^2 \ \lambda_1}{n!}
$$

其中 $ d_{\lambda} $ 为勾长公式求出的杨表数，$ \lambda_1 $ 为杨表第一行的长度。

那两个定理的具体证明可以看 2019 年的集训队论文。

由于杨表的数量就是拆分数的数量，在 $ n=28 $ 的时候只有几千，所以跑的飞快。

### Code 
```cpp
//私は灰の魔女イレーナです
#include<bits/stdc++.h>
#define int long long 
#define pii pair<int,int>
#define pb push_back 
#define eb emplace_back
#define rep(i,a,b) for (int i=(a);i<=(b);i++) 
#define Rep(i,a,b) for (int i=(a);i>=(b);i--)
using namespace std;
const int N=2e5+10;
const int mod=998244353;

int n,m,e[N],res,cnt[N],fac=1,len[N],invn;
inline int qpow(int x,int y) {
    int res=1;
    while (y) {
        if (y&1) res=res*x%mod;
        x=x*x%mod,y>>=1;
    }
    return res;
}
inline int inv(int x) {return qpow(x,mod-2);}
inline void dfs(int rest,int dep,int lst) {
    if (!rest) {
        int ans=fac;
        rep(i,1,dep-1) rep(j,1,len[i]) ans=ans*inv((len[i]-j)+(cnt[j]-i)+1)%mod;
        res=(res+ans*ans%mod*len[1]%mod)%mod;
        return ;
    }
    rep(i,1,min(rest,lst)) {
        cnt[i]++,len[dep]=i;
        dfs(rest-i,dep+1,i);
    }
    rep(i,1,min(rest,lst)) cnt[i]--;
    return ;
}
inline void init() {
    rep(i,1,n) fac=fac*i%mod;
    invn=qpow(fac,mod-2);
    return ;
}
signed main() {
	cin>>n;
    init();
    dfs(n,1,n);
    cout<<(res*invn%mod)<<endl;
	return (0-0);
}

```
