[题目传送门](https://www.luogu.com.cn/problem/P7950)
## 思路
首先发现由于最后只会剩下一堆，所以原来每堆都会与其它堆合并，所以一共会产生
$$\sum_{i=1}^{n}\sum_{j>i}^{n}a_i \cdot a_j$$
的贡献，可是还是很麻烦，不过可以注意到这个式子等价于
$$\frac{1}{2}(S^2-\sum_{i=1}^{n}a_i^2)$$
故原式等于
$$\frac{1}{2}\sum_{\sum{a_i=S}}(S^2-\sum_{i=1}^{n}a_i^2)$$
还是不好做，发现这个
$$\sum_{\sum a_i=S}$$
十分麻烦，于是把它省略掉，使用插板法，原式化成
$$\frac{1}{2}\binom{S-1}{n-1}S^2-\frac{1}{2}n\cdot\sum_{i=1}^{S-n-1}\binom{S-i-1}{n-2}i^2$$
右边是枚举 $a_i$ 来转化的。但是仍然无法通过，主要是对于 $i^2$ 的那个求和最麻烦，若想通过，则需要将 $O(S)$ 的式子变成 $O(1)$ 的，此时发现 $\binom{S-i-1}{n-2}$ 也包含 $i$，如果能将 $i^2$ 化成组合数形式，那是不是可以用范德蒙德卷积优化？是的！我们发现
$$\binom{i}{1}+2\binom{i}{2}=i+i(i-1)=i^2$$
于是原式变为
$$\frac{1}{2}\binom{S-1}{n-1}S^2-\frac{1}{2}n\binom{S}{n}-n\binom{S}{n+1}$$
做完了。
## 代码
::::success[code]
```c++
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=1e6+10;
const ll mod=998244353;
ll inv[N],jc[N];
ll fpow(ll a,ll b){
    ll res=1;
    while(b){
        if(b&1)res=res*a%mod;
        a=a*a%mod;
        b>>=1;
    }
    return res;
}
ll C(ll x,ll y){
    ll res=1;
    for(int i=0;i<y;i++){
        res=res*(x-i)%mod;
    }
    res=res*inv[y]%mod;
    return res;
}
ll s,n;
void work(){
    cin>>n>>s;
    ll res1=C(s-1,n-1)*s%mod*s%mod;
    ll res2=C(s,n)*n%mod;
    ll res3=C(s,n+1)*n%mod*2%mod;
    cout<<((res1-res2+mod)%mod-res3+mod)%mod*inv[2]%mod<<"\n";
}
signed main(){
    jc[0]=1;
    for(int i=1;i<=N-10;i++){
        jc[i]=jc[i-1]*i%mod;
    }
    inv[N-10]=fpow(jc[N-10],mod-2);
    for(int i=N-10-1;i>=0;i--){
        inv[i]=inv[i+1]*(i+1)%mod;
    }
    int tcase;
    cin>>tcase;
    while(tcase--)work();
}
```
::::
## 总结
这种推式子题，就是“哪里麻烦化哪里”，就可以一步步推出最后的答案。
