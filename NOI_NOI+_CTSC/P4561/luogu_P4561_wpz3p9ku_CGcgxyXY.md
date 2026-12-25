# [P4561 [JXOI2018] 排序问题](https://www.luogu.com.cn/problem/P4561)
## Description
给定一个 $n$ 个元素的可重集，你可以向其中加入 $m$ 个 $[l,r]$ 之间的整数，求出最终集合排列数最大值对 $998244353$ 取模的结果。

多测，$T$ 组数据，$n \leq 2 \times 10^5,m \leq 10^7,T \leq 10^5, \sum n \leq 2 \times 10^6,a_i,l,r \in [1,10^9],l \leq r$。
## Solution
首先有最终排列数为 $(n+m)!\prod_{x=1}^{10^9}\frac{1}{cnt_x!}$，其中 $cnt_x$ 表示 $x$ 在集合中出现次数。

插入一个 $x$ 之后，排列数变成原来的 $\frac{1}{cnt_x}$。  
所以应该插入 $[l,r]$ 中 $cnt_x$ 最小的 $x$。  

显然这样插入 $m$ 个之后，被插入过的元素的 $cnt_x$ 最多有两种值。  
记较小的为 $y$，那么插入 $m$ 个值相当于把 $i\in [l,r]$ 的 $cnt_i$ 与 $y$ 取 $\max$，再把剩下的部分加到任意的 $cnt_i=y$ 的 $i$ 上面。

把原集合中的 $a_i \in [l,r]$ 单独拉出来，其他部分贡献可以提前计算。

拉出来之后可以直接排序然后二分 $y$，计算答案也是简单的。

注意 $\sum m$ 可能很大，所以要提前计算阶乘和阶乘逆元。

我的实现时间复杂度 $O(maxn+maxm+\sum n\log n+\sum \log(n+m)\log n)$，空间复杂度 $O(maxn+maxm)$。
## Code
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define rep(a,b,c) for(int a=(b);a<=(c);++a)
#define per(a,b,c) for(int a=(b);a>=(c);--a)
const int N=2e5+5,M=10200000,P=998244353;
int fr[M+5],fi[M+5];
int inv(int x,int p=P-2){return p?1LL*inv(1LL*x*x%P,p>>1)*(p&1?x:1)%P:1;}
int T,n,m,l,r;
int len,tmp;
int a[N],b[N];
int cnt[N];
int c[N],s[N];
ll check(int x){
  int p=upper_bound(c+1,c+tmp+1,x)-c-1;
  return 1LL*(p+len-tmp)*x-s[p];
}
int main(){
  ios::sync_with_stdio(0);
  cin.tie(0),cout.tie(0);
  fr[0]=1;
  rep(i,1,M) fr[i]=1LL*fr[i-1]*i%P;
  fi[M]=inv(fr[M]);
  per(i,M-1,0) fi[i]=1LL*fi[i+1]*(i+1)%P;
  cin>>T;
  while(T--){
    cin>>n>>m>>l>>r;
    rep(i,1,n) cin>>a[i],b[i]=a[i];
    sort(b+1,b+n+1);
    int tot=unique(b+1,b+n+1)-(b+1);
    rep(i,1,n) a[i]=lower_bound(b+1,b+tot+1,a[i])-b;
    rep(i,1,tot) cnt[i]=0;
    rep(i,1,n) ++cnt[a[i]];
    ll res=fr[n+m];
    tmp=0,len=r-l+1;
    rep(i,1,tot){
      if(l<=b[i]&&b[i]<=r) c[++tmp]=cnt[i];
      else res=res*fi[cnt[i]]%P;
    }
    sort(c+1,c+tmp+1);
    rep(i,1,tmp) s[i]=s[i-1]+c[i];
    int L=0,R=n+m;
    while(L<R){
      int mid=(L+R+1)>>1;
      if(check(mid)<=m) L=mid;
      else R=mid-1;
    }
    int x=m-check(L);
    int ct=upper_bound(c+1,c+tmp+1,L)-c-1+len-tmp;
    res=res*inv(fi[L],ct-x)%P*inv(fi[L+1],x)%P;
    rep(i,1,tmp) if(c[i]>L) res=res*fi[c[i]]%P;
    cout<<res<<'\n';
  }
  return 0;
}

```
