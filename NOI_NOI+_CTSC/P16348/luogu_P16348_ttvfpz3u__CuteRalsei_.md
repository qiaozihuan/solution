省流：暴力复杂度对的。

***

模拟赛 $4$ 道全是 DP。

注意答案结构为大区间挂小区间。（大区间至少满足 $l_i\neq r_i$）

$dp_i$：考虑区间 $[1,i]$ 的答案。

设 $cnt(l,r)=\sum_{i=1}^n[l_i=l,r_i=r]$。第一种转移就是 $dp_i=dp_{i-1}+cnt(i,i)$。只考虑单点区间。

考虑如何挂小区间：设挂了 $k$ 个区间。

一定是 $[l,x_i]$ 挂到左边，$[y_i,r]$ 挂到右边。设挂到左边的区间的右端点集合为 $\mathbb X$，挂到右边的区间的左端点集合为 $\mathbb Y$，则存在分界点 $k$，满足 $\forall x\in \mathbb X,x\le k,\forall y\in \mathbb Y,y\ge k$。

因为如果两边的线段有交，那么只能是重合。

那么第二种转移：考虑选大区间 $[j,i]$，那么：

  $$dp_i=dp_j+cnt(j,i)+\max_{k=j}^i\left(\sum_{x=j}^kcnt(j,x)+\sum_{y=k}^icnt(y,i)\right)-cnt(i,i)$$


为什么要减去 $cnt(i,i)$ 呢？

因为第二个 $\sum$ 一定会算到他，就重复了。

不过这样还不能直接算。

设 $f(k)=L(k)+R(k)=\sum_{x=j}^kcnt(j,x)+\sum_{y=k}^icnt(y,i)$。设 $S(l)=\{r|[cnt(l,r)>0]\},T(r)=\{l|[cnt(l,r)>0]\}$。再设 $g(k)=f(k)-f(k-1)$。

计算一下，$g(k+1)=f(k+1)-f(k)=cnt(j,k+1)-cnt(k,i)$。

下面的 $S,T$ 都指的是区间的 $S_j,T_i$。

:::success[证明：对于 $k\neq i,k\neq j$，$f$ 的最大值 $\in S\cap T$]{open}
反证。

考虑严格最大值 $s\in S,s\notin  T$。则 $cnt(s,i)=0$

$g(s+1)=cnt(j,s+1)-cnt(s,i)\ge 0$。所以 $s$ 不是严格最大。

$s\in T,s\notin S$ 同理。
:::

然后就枚举即可，$O(\min(|S|,|T|))$。


**不过实现起来，建议不在 $f$ 中处理 $[i,i]$，最后单独处理。**
:::success[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn=1e6+10;
struct seg{
	int l,r;
}a[maxn];
int dp[maxn];
map<pair<int,int>,int> t;
vector<int> S[maxn],T[maxn];
int f(int i,int j,int k){
	int L=upper_bound(S[j].begin(),S[j].end(),k)-upper_bound(S[j].begin(),S[j].end(),j);//(j,k]
	int R=lower_bound(T[i].begin(),T[i].end(),i)-lower_bound(T[i].begin(),T[i].end(),k);//[k,i)
	return L+R;
}
signed main(){
	// freopen("band.in","r",stdin);
	// freopen("band.out","w",stdout);
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	int Test;
	cin>>Test;
	while(Test--){
		int n;
		cin>>n;
		t.clear();
		for(int i=1;i<=n*2;i++){
			S[i].clear();
			T[i].clear();
		}
		for(int i=1;i<=n;i++){
			cin>>a[i].l>>a[i].r;
			t[{a[i].l,a[i].r}]++;
			S[a[i].l].push_back(a[i].r);
			T[a[i].r].push_back(a[i].l);
		}
		for(int i=1;i<=n*2;i++){
			sort(S[i].begin(),S[i].end());
			sort(T[i].begin(),T[i].end());
		}
		memset(dp,0,sizeof(dp));
		for(int i=1;i<=n*2;i++){
			dp[i]=max(dp[i],dp[i-1]+t[{i,i}]);
			for(int j:T[i]){//[j,i]
				if(j==i)continue;
				int ans=0;
				ans=max(ans,f(i,j,i)-t[{j,i}]);
				ans=max(ans,f(i,j,j)-t[{j,i}]);
				if(S[j].size()<=T[i].size()){
					for(int k:S[j]){
						if(k>j&&k<i)ans=max(ans,f(i,j,k));
					}
				}
				else{
					for(int k:T[i]){
						if(k>j&&k<i)ans=max(ans,f(i,j,k));
					}
				}
				dp[i]=max(dp[i],dp[j]+ans+t[{j,i}]+t[{i,i}]);
			}
		}
		cout<<dp[n*2]<<endl;
	}


	return 0;
}
```
:::


:::info[枚举复杂度证明]{open}

似乎是经典结论。我不会。

建边 $r\to l$。$id(x),od(x)$ 分别为 $x$ 的入度出度。$deg(x)=id(x)+od(x)$。

- $\sum_{\langle u,v\rangle}1\le deg(u)$。
- $\sum_{u=1}^{2n}[deg(u)\ge d]\le\frac{2n}{d}$。



$$\begin{aligned}& O\left(\sum_{[l,r]}\min(id(l),od(r))\right)\\\le &O\left(\sum_{[l,r]}\min(deg(l),deg(r))\right)\\\le&O\left(\sum_{u=1}^{2n}deg(u)\cdot\sum_{\substack{v=1\\v\neq l}}^{2n}[deg(v)>deg(u)]\right) \\\le&O\left(\sum_{u=1}^{2n}deg(u)\cdot\min\left(deg(u),\dfrac{2n}{deg(u)}\right)\right)\\=&O\left(\sum_{u=1}^{2n}\min\left(deg(u)^2,2n\right)\right)\end{aligned}$$

对于 $deg(u)>O(\sqrt n)$，这种点只有 $<O(\sqrt n)$ 个，代价 $O(n\sqrt n)$。

对于 $deg(u)<O(\sqrt n)$，贡献 $O\left(\sum_{u=1}^{2n}deg(u)^2\right)\le O(2n\sum_{u=1}^ndeg(u))\le O(n\sqrt n)$。

综上枚举复杂度 $O(n\sqrt n)$，总复杂度 $O(n\sqrt n\log n)$。
:::
