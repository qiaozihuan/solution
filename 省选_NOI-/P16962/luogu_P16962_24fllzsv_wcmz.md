## QOJ18472. 交换余生
### 做法:
[题目链接](https://qoj.ac/problem/18472)

首先观察到可以把整个数组都除以 $\gcd(a_{1},a_{2},\dots,a_{n})$，假如说现在数组中出现两个或以上的 $1$，那么肯定不行。
::::info[为什么不行]

- 两个 $1$ 在分割点两侧：
两侧 $\gcd$ 均为 $1$，故肯定不行。
- 两个 $1$ 在同侧：
可以将分割点移到两个 $1$ 中间，转化为情况 $1$，故不行。
::::

考虑构造最终序列，可以挑选两个质数 $p$ 和 $q$，最终序列如下：
$$
pk_{1},pk_{2},\dots,r,qo_{1},qo_{2},\dots,qo_{x}
$$
中间那个 $r$ 可以有也可以没有，但是我们代码中是算只删一个，因为 $r$ 左侧的也全是 $q$ 倍数，$r$ 右边也全是 $p$ 倍数，而 $r$ 也是 $p$ 或 $q$ 倍数，不影响结果。

然后我们只用选出最前面的两个 $a_{i}$ 并且这两个数都不是 $1$（已经除了整个数组的 $\gcd$ 了），这样可以找到 $p$。因为 $r$ 只有一个，那么找两个哪怕其中一个是 $r$，剩下一个必然是 $p$ 或 $q$ 的倍数。然后把这些因数含 $p$ 的去掉，判断剩下的数删掉一个之后能否满足其他数全是 $q$ 的倍数即可。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;

ll gcd(ll a,ll b){return b?gcd(b,a%b):a;}

vector<ll> factor(ll x){
    vector<ll> res;
    if(x==1) return res;
    for(ll i=2;i*i<=x;i++){
        if(x%i==0){
            res.push_back(i);
            while(x%i==0) x/=i;
        }
    }
    if(x>1) res.push_back(x);
    return res;
}

int main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    int t;cin>>t;
    while(t--){
        int n;cin>>n;
        vector<ll> a(n);
        ll G=0;
        for(int i=0;i<n;i++){
            cin>>a[i];
            G=gcd(G,a[i]);
        }
        vector<ll> c(n);
        for(int i=0;i<n;i++) c[i]=a[i]/G;

        if(n==2){
            cout<<(c[0]!=c[1]?"YES\n":"NO\n");
            continue;
        }

        int cnt1=0;
        for(auto x:c) if(x==1) cnt1++;
        if(cnt1>=2){
            cout<<"NO\n";
            continue;
        }

        set<ll> P;
        int got=0;
        for(auto x:c){
            if(x!=1){
                auto fac=factor(x);
                for(auto p:fac) P.insert(p);
                got++;
                if(got>=2) break;
            }
        }

        bool ok=false;
        for(auto p:P){
            vector<ll> S;
            for(auto x:c){
                if(x%p!=0) S.push_back(x);
            }
            if(S.size()<=1){
                ok=true;
                break;
            }
            int m=S.size();
            vector<ll> pre(m),suf(m);
            pre[0]=S[0];
            for(int i=1;i<m;i++) pre[i]=gcd(pre[i-1],S[i]);
            suf[m-1]=S[m-1];
            for(int i=m-2;i>=0;i--) suf[i]=gcd(suf[i+1],S[i]);

            for(int i=0;i<m;i++){
                ll cur;
                if(i==0) cur=suf[1];
                else if(i==m-1) cur=pre[m-2];
                else cur=gcd(pre[i-1],suf[i+1]);
                if(cur>1){
                    ok=true;
                    break;
                }
            }
            if(ok) break;
        }

        cout<<(ok?"YES\n":"NO\n");
    }
    return 0;
}

```
