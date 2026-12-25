[查看原题戳这里](https://www.luogu.com.cn/problem/P8454)
## 题意：
从 $[1,n]$ 选出若干数划分为 $m$ 个集合，要求不存在空集或完全相等的集合，且每个被选出的数字必须在所有集合里一共出现**偶数次**。
## 思路：
首先我们通过高中数学课本知道，从 $[1,n]$ 选出若干数一共可以组合为 $2^{n}-1$ 个非空集合。\
我们采用动态规划的思想，记 $f_u$ 表示从 $[1,n]$ 选出若干数划分为 $u$ 个集合的方案数，考虑转移，由于我们发现从 $f_{u-1}$ 很难转移到 $f_u$，所以我们可以考虑**容斥**。\
首先由于第三条规定要求所有出现过的数字应该出现偶数次，所以若我们选出来前 $u-1$ 个集合，那么第 $u$ 个集合已经确定了，就是所有出现次数为奇数次的数字组成的集合，贡献即为 $A_{2^{n}-1}^{i-1}$。对于空集，贡献就是 $f_{u-1}$ 表示第 $u$ 个集合为空，对于重复的集合，我们发现 $f_{u-2}$ 即为合法的方案，而第 $u$ 个集合一共有 $\left(2^{n}-i+1\right)$ 种重复方案，与其重复的集合又有 $i-1$ 种位置，所以综上所诉，**转移方程**即为：
$$f[i]=A_{2^{n}-1}^{i-1}-f[i-1]-f[i-2] \times(i-1) \times\left(2^{n}-i+1\right)$$
最后我们还有除以 $m!$，类似消序法，消去同种音乐带来的影响。
```
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const int N = 1e6+100,mod=1e8+7;
int A[N],f[N];
int n,m;
int qmi(int a,int b){
    int res=1;
    while(b){
        if(b&1) res=1ll*res*a%mod;
        a=1ll*a*a%mod;
        b>>=1;
    }
    return res;
}
signed main(){
    ios::sync_with_stdio(false);
    cin>>n>>m;
    int tot=1,mx=1;
    tot=(qmi(2,n)-1+mod)%mod;
    A[0]=1;
    for(int i=1;i<=m;i++){
        A[i]=1ll*A[i-1]*(tot-i+1%mod)%mod;
        mx=1ll*mx*i%mod;
    }
    f[0]=1;
    for(int i=2;i<=m;i++){
        f[i]=(A[i-1]-f[i-1]+mod-1ll*f[i-2]*(tot-(i-2)+mod)%mod*(i-1)%mod)%mod;
    }
    cout<<1ll*f[m]*qmi(mx,mod-2)%mod<<endl;
}
```
