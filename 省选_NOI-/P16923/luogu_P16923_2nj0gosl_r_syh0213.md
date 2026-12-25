好几个月没写莫队了，复健一下。

## 思路
设一个区间长度为 $len$，颜色 $i$ 出现 $c_i$ 次。\
打乱后序列为 $x_1,x_2,\cdots,x_{len}$，则色段 $S=1+\sum_{i=1}^{len-1} [x_i \ne x_{i+1}]$。\
因为排列是完全随机的，任意相邻两个位置上的颜色分布是对称的，因此每个 $[x_i \ne x_{i+1}]$ 的期望都一样。\
所以期望 $E[S] = 1+(len-1) \cdot P(x_1 \ne x_2)$。

随机排列时，第一个位置选某种颜色的概率与它的数量成正比，所以 $P(x_1 = i) = \frac{c_i}{len}$。\
在第一个位置为颜色 $i$ 的条件下，第二个位置是不同颜色的概率为 $P(x_2 \ne x_1 \mid x_1 = i) = \frac{len-c_i}{len - 1}$。\
所以 $P(x_1 \ne x_2) = \sum_i \frac{c_i}{len} \cdot \frac{len - c_i}{ len - 1} = \frac{\sum_i c_i (len-c_i)}{len(len-1)}$。\
因为 $\sum_i c_i =len$，所以 $\sum_i c_i(len-c_i) = len^2 - \sum_i c_i^2$。\
所以 $P(x_1 \ne x_2) = \frac{len^2-\sum_i c_i^2}{len(len-1)}$。\
于是 $E[S] = 1 + (len-1) \cdot \frac{len^2-\sum_i c_i^2}{len(len-1)} = 1 + len - \frac{\sum_i c_i^2}{len}$。

$c_i^2$ 直接用莫队维护，就 $O(n \sqrt n)$ 做完了。\
写代码注意一下有理数取模和多测清空，这是血的教训。

:::success[代码]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e5+5;
const int mod=998244353;
#define min(a,b) (a>b?b:a)
#define max(a,b) (a>b?a:b)
struct node{
	int l,r,id;
}w[N];
int T,n,m,a[N],t,q,cnt[N],ans[N],sum;
inline bool cmp(node x,node y){
	return (x.l/t!=y.l/t?x.l<y.l:x.r<y.r);
}
inline int fpow(int x,int y){
	int res=1;
	while(y){
		if(y&1) res=res*x%mod;
		x=x*x%mod;
		y>>=1;
	}
	return res;
}
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin >> T;
	while(T--){
		cin >> n >> q;
		t=sqrt(n);
		sum=0;
		for(int i=1;i<=n;i++) cnt[i]=0;
		
		for(int i=1;i<=n;i++) cin >> a[i];
		for(int i=1;i<=q;i++) cin >> w[i].l >> w[i].r,w[i].id=i;
		//莫队 
		sort(w+1,w+q+1,cmp);
		for(int j=w[1].l;j<=w[1].r;j++) sum+=2*cnt[a[j]]+1,cnt[a[j]]++;//右端点右移
		
		ans[w[1].id]=(w[1].r-w[1].l+2-sum%mod*fpow(w[1].r-w[1].l+1,mod-2)%mod+mod)%mod;
		
		for(int i=2;i<=q;i++){
			for(int j=w[i-1].r+1;j<=w[i].r;j++) sum+=2*cnt[a[j]]+1,cnt[a[j]]++;//右端点右移
			for(int j=w[i-1].l-1;j>=w[i].l;j--) sum+=2*cnt[a[j]]+1,cnt[a[j]]++;//左端点左移
			for(int j=w[i].r+1;j<=w[i-1].r;j++) cnt[a[j]]--,sum-=2*cnt[a[j]]+1;//右端点左移
			for(int j=w[i].l-1;j>=w[i-1].l;j--) cnt[a[j]]--,sum-=2*cnt[a[j]]+1;//左端点右移
			
			ans[w[i].id]=(w[i].r-w[i].l+2-sum%mod*fpow(w[i].r-w[i].l+1,mod-2)%mod+mod)%mod;
		}
		
		
		for(int i=1;i<=q;i++) cout << (ans[i]+mod)%mod << '\n';
	}
	return 0;
}
```

:::
