题目链接：[P4561](https://www.luogu.com.cn/problem/P4561)

## 题意简述

Gobo sort 的流程是：每次等概率随机生成一个全排列 $p$，用 $b_i=a_{p_i}$ 得到打乱后的序列，检查 $b$ 是否有序；有序就返回，否则重来。操作轮数即步骤 2 的执行次数。

给定长度为 $n$ 的序列 $x$，允许在其后追加 $m$ 个 $[l,r]$ 内的正整数，希望新序列的期望操作轮数尽量大，输出这个最大值对 $998244353$ 取模。

数据范围：$T\le 10^5$，$n\le 2\times 10^5$，$m\le 10^7$，$1\le l\le r\le 10^9$，$1\le a_i\le 10^9$，$\sum n\le 2\times 10^6$。

## 思路

直接观察样例解释便可猜出：
$$\mathbb{E}[\text{轮数}]=\frac1p=\frac{(n+m)!}{\prod_v cnt_v!}$$

$N!$ 是定值，最大化期望等价于最小化 $\prod_v cnt_v!$。
::::info[关于此结论的证明]
设最终序列长度为 $N=n+m$，值 $v$ 出现了 $cnt_v$ 次，则 $\sum_v cnt_v=N$。

一次随机排列能直接得到有序结果，当且仅当这个排列把每种值的 $cnt_v$ 个数恰好送到有序序列中该值占据的那 $cnt_v$ 个位置上，满足条件的排列有 $\prod_v cnt_v!$ 个（这是由于每种值内部可以任意换位）。所以一轮成功的概率

$$p=\frac{\prod_v cnt_v!}{N!}.$$

每轮互相独立、同分布，轮数服从几何分布，于是

$$\mathbb{E}[\text{轮数}]=\frac1p=\frac{N!}{\prod_v cnt_v!},$$

也就是这个多重集的排列数。
::::

$[l,r]$ 之外的值出现次数完全不能改变，先把它们的 $cnt_v!$ 统计入答案。需要决策的是：把 $m$ 个元素分别取 $[l,r]$ 上的哪些值。一个很显然的观察是，这些元素，连同区间中本来出现的元素，他们的 $cnt_v$ 要尽可能接近，这便是我们添加数的策略。


具体的，把 $[l,r]$ 内出现过的原数组的数的出现次数从小到大排序，依次把前面所有数的 $cnt_v$ 全部变为当前这一个数的 $cnt_v$；若剩下的 $m$ 不足以支持此操作，就把剩下的操作平均分配到这些数上。

## 复杂度分析

预处理阶乘及逆元 $O(n+m)$。

离散化 $O(n\log n)$，对区间 $[l,r]$ 内操作复杂度 $O(n\log n)$。

空间复杂度 $O(n+m)$。

总复杂度 $O(n+m+\sum n\log n)$，可以通过。

## 参考代码

```cpp
#include<bits/stdc++.h>
#define ll long long
const int N=2e5+10;
const int M=2e7+10;
const int mod=998244353;
using namespace std;
int n,m,l,r,T;
int a[N],t[N],cnt[N],cnt1[N];
ll fac[M],inv[M];
ll qpow(ll a,ll n){
    ll res=1;
    while(n){
        if(n&1) res=res*a%mod;
        a=a*a%mod;
        n>>=1;
    }
    return res;
}
int main(){
    std::ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    fac[0]=1;
    for(int i=1;i<M;i++) fac[i]=fac[i-1]*i%mod;
    inv[M-1]=qpow(fac[M-1],mod-2);
    for(int i=M-2;i>=0;i--) inv[i]=inv[i+1]*(i+1)%mod;
    cin>>T;
    while(T--){
        cin>>n>>m>>l>>r;
        long long ans=fac[n+m];
        int maxx=0;
        for(int i=1;i<=n;i++) {
            cin>>a[i];
            maxx=max(a[i],maxx);
            t[i]=a[i];
        }
        t[n+1]=l;
        t[n+2]=r;
        sort(t+1,t+1+n+2);
        int len=unique(t+1,t+1+n+2)-t-1;
        for(int i=1;i<=len;i++) cnt[i]=0;
        for(int i=1;i<=n;i++){
            int t1=lower_bound(t+1,t+1+len,a[i])-t;
            cnt[t1]++;
        }
        int lenc1=0;
        for(int i=1;i<=len;i++){
                if(t[i]>=l&&t[i]<=r){
                    cnt1[++lenc1]=cnt[i];
                    continue;
                }
                ans=ans*inv[cnt[i]]%mod;
            }
        }
        if(lenc1==0){
            int yc=m/(r-l+1),rem=m%(r-l+1);
            ans*=qpow(inv[yc],r-l+1-rem);
            ans%=mod;
            ans*=qpow(inv[yc+1],rem);
            ans%=mod;
        }
        else{
            sort(cnt1+1,cnt1+1+lenc1);
            int tp=r-l+1-lenc1;
            bool istp=0;
            for(int i=1;i<=lenc1;i++){
                if(tp*(cnt1[i]-cnt1[i-1])>m){
                    int yc=m/tp,rem=m%tp;
                    ans*=qpow(inv[cnt1[i-1]+yc],tp-rem);
                    ans%=mod;
                    ans*=qpow(inv[cnt1[i-1]+yc+1],rem);
                    ans%=mod;
                    for(int j=i;j<=lenc1;j++){
                        ans*=inv[cnt1[j]];
                        ans%=mod;
                    }
                    istp=1;
                    break;
                }
                else{
                    m-=tp*(cnt1[i]-cnt1[i-1]);
                    tp++;
                }
            }
            if(!istp){
                int base=cnt1[lenc1];
                int yc=m/(r-l+1),rem=m%(r-l+1);
                ans*=qpow(inv[yc+base],r-l+1-rem);
                ans%=mod;
                ans*=qpow(inv[yc+base+1],rem);
                ans%=mod;
            }
        }
        cout<<ans<<endl;
    }
    return 0;
}
```
