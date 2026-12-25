# $\text{Description}$

提供一种非常好想的最劣解做法。

[link](https://www.luogu.com.cn/problem/P6260)

简要题意：

有 $n$ 个人，每个人有一个长度为 $m$ 的序列，你需要对于每个 $i \in \{1,2,\dots,n\}$ 确定一个 $l$，让每个人的序列的每个元素对 $l$ 取 $\min$，使得 $i$ 的排名最小，排名定义为小于等于自己的人数（包括自己），只需要求出最小排名。

# $\text{Solution}$

注意到 $n,m$ 都很小，不妨考虑暴力一点的做法。

考虑对于每个二元组 $(i,j)$ 计算想让 $i$ 的排名小于 $j$ 的 $l$ 的集合。

考虑如果固定了 $i,j$ 分别有多少个 $\ge l$ 的元素，记为 $L,R$，那么条件即为：

$$
sum_{i,m-L} + l \times L < sum_{j,m-R} + l \times R
$$

其中 $sum_{i,j}$ 表示第 $i$ 个序列升序排序后前 $j$ 个元素得和，整理得：

$$
(L-R) \times l < sum_{j,m-R} - sum_{i,m-L}
$$

容易发现 $L,R$ 确定时，我们可以解出 $l$ 是一段确定的区间。

我们将 $i,j$ 序列中的元素从小到大排序，我们将相邻两个元素分别视为以其为左右端点区间，则 $(L,R)$ 在 $l$ 在同一区间时不会变化。

于是转变思路枚举区间并计算对应的 $(L,R)$，这个是简单的，于是我们就可以解不等式解出 $l$ 合法的区间。

接下来问题就转化为：我们有若干区间，问最多被多少个区间覆盖，差分维护即可。

显然对于一个二元组 $(i,j)$ 合法的区间个数是 $O(m)$ 的，所以对于每个 $i$，区间个数是 $O(nm)$ 的，故对于一个问题，复杂度为 $O(nm \log nm)$，总复杂度为 $O(n^2m \log nm)$，可以通过。

# $\text{Code}$

解不等式过程中注意变号以及上下界。

```cpp
#include<bits/stdc++.h>
#define INF 1e9
#define ll long long
#define N 505
#define M 105
using namespace std;
int read(){
	int x=0,f=1,ch=getchar();
	for(;!isdigit(ch);ch=getchar()) f=(ch=='-')?-1:1;
	for(;isdigit(ch);ch=getchar()) x=(x<<3)+(x<<1)+(ch^48);
	return x*f;
}
int n,m,a[N][M],buc[M],tot,c[N*M];
ll sum[N][M];
vector<pair<int,int>>vec;
vector<int>bb;
int main(){
	n=read(),m=read();
	for(int i=1;i<=n;++i) for(int j=1;j<=m;++j) a[i][j]=read();
	for(int i=1;i<=n;++i) sort(a[i]+1,a[i]+m+1);
	for(int i=1;i<=n;++i) for(int j=1;j<=m;++j) sum[i][j]=sum[i][j-1]+a[i][j];
	for(int i=1;i<=n;++i){
		vector<pair<int,int>>().swap(vec);
		vector<int>().swap(bb);
		for(int j=1;j<=n;++j){
			if(i==j) continue;
			int p1=1,p2=1;tot=0;
			while(p1<=m && p2<=m){
				if(a[i][p1]<=a[j][p2]) buc[++tot]=a[i][p1],++p1;
				else buc[++tot]=a[j][p2],++p2;
			}
			while(p1<=m) buc[++tot]=a[i][p1],++p1;
			while(p2<=m) buc[++tot]=a[j][p2],++p2;
			buc[++tot]=INF+1,tot=unique(buc+1,buc+tot+1)-(buc+1);
			for(int k=tot,L=m,R=m;k>=1;--k){
				ll l=buc[k-1],r=buc[k]-1;
				while(L>=1 && a[i][L]>=r) --L;
				while(R>=1 && a[j][R]>=r) --R;
				if(L==R){
					if(sum[i][L]<sum[j][R]) vec.push_back({l,r});
					else continue;
				}
				else if(L>R){
					l=max(l,(sum[i][L]-sum[j][R])/(ll)(L-R)+1);
					if(l<=r) vec.push_back({l,r});
				}
				else{
					if(sum[i][L]>=sum[j][R]) continue;
					else{
						r=min(r,(sum[j][R]-sum[i][L]+R-L-1)/(ll)(R-L)-1);
						if(l<=r) vec.push_back({l,r});
					}
				}
			}
		}
		for(auto [l,r]:vec) bb.push_back(l),bb.push_back(r+1);
		sort(bb.begin(),bb.end()),bb.erase(unique(bb.begin(),bb.end()),bb.end());
		for(auto [l,r]:vec){
			int L=lower_bound(bb.begin(),bb.end(),l)-bb.begin()+1;
			int R=lower_bound(bb.begin(),bb.end(),r+1)-bb.begin()+1;
			++c[L],--c[R];
		}
		for(int i=1;i<=bb.size();++i) c[i]+=c[i-1];
		printf("%d\n",n-*max_element(c+1,c+bb.size()+1));
		for(int i=1;i<=bb.size();++i) c[i]=0;
	}
	return 0;
}
```
