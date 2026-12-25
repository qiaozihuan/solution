#### 思路分析

容易发现树是假的，当你在钦定某一点为根时，答案如下：


$$2+\sum_{i=2}^{n}([s_i\not = r]+[s_{i+1}\not = r]) \times[s_i\not = s_{i+1}]$$

其中中括号为艾弗森括号，即满足为 $1$，否则为 $0$，$r$ 为钦定的根。

考虑图论建模，由于序列内贡献好算，将每个序列的第一个数与最后一个数连边，设 $q$ 为最少链的数目能将所有边都走一遍，容易发现它等于 $\sum oud_i+ind_i$ 除以 $2$，还要加上所有点都满足 $oud_i=ind_i$ 的连通块的数量，因为它们也要一条边来覆盖。

在不钦定根的情况下，答案即为序列内的贡献加上 $2\times q$。

考虑钦定一个点为根，设它为 $r$，则序列间的答案减掉它可以省掉的步数，不难发现它等于 $|ind_r-oud_r|$，当然若它所在连通块全为 $ind_i=oud_i$ 的点，省掉的步数就为 $2$。

序列间的贡献比较好维护，用一个数组 $d$ 记录一下即可，这里不再讨论。

时间空间复杂度均为 $\mathcal{O}(n)$，注意判掉一个连通块只有一个点的情况。


#### 完整代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define lli long long
#define db long double
#define ull unsigned long long
#define F(i,k,n) for (int i=k;i<=n;i++)
#define R(i,k,n) for (int i=k;i>=n;i--)
#define pu push_back
#define mpr make_pair
#define ins insert
#define lowb(x) (x&(-x))
#define ls(p) (p<<1)
#define rs(p) (p<<1|1)
#define mes(a,b) memset(a,b,sizeof a)
const int N=1e6+10;
const int mod=1e9+7;
const int inf=1e18;
int fa[N],sz[N];
int k,m,ans=inf,a;
int len[N],ind[N],oud[N],d[N];
vector<int>vec[N];
int find(int x){
	return fa[x]==x?x:fa[x]=find(fa[x]);
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>k>>m;
	F(i,1,m) fa[i]=i;
	F(i,1,k){
		cin>>len[i];
		F(j,1,len[i]){
			cin>>a;
			vec[i].pu(a);
		}
		F(j,1,len[i]-1){
			if (vec[i][j-1]!=vec[i][j]){
				d[vec[i][j-1]]++;
				d[vec[i][j]]++;
			}
		}
		sz[find(vec[i][0])]-=abs(ind[vec[i][0]]-oud[vec[i][0]]);
		sz[find(vec[i][len[i]-1])]-=abs(ind[vec[i][len[i]-1]]-oud[vec[i][len[i]-1]]);
		ind[vec[i][0]]++;
		oud[vec[i][len[i]-1]]++;
		sz[find(vec[i][0])]+=abs(ind[vec[i][0]]-oud[vec[i][0]]);
		sz[find(vec[i][len[i]-1])]+=abs(ind[vec[i][len[i]-1]]-oud[vec[i][len[i]-1]]);
		if (find(vec[i][0])!=find(vec[i][len[i]-1])){
			sz[find(vec[i][0])]+=sz[find(vec[i][len[i]-1])];
			fa[find(vec[i][len[i]-1])]=find(vec[i][0]);
		}
	}
	int sum=2;
	F(i,1,m){
		if (find(i)==i && sz[i]==0 && (ind[i] || oud[i])) sum+=2;
		sum+=abs(ind[i]-oud[i]);
		sum+=d[i];
	}
	ans=sum;
	F(i,1,m){
		if (sz[find(i)]==0 && (ind[i] || oud[i])){
			ans=min(ans,sum-d[i]-2);
		}
		else{
			ans=min(ans,sum-d[i]-abs(ind[i]-oud[i]));
		}
	}
	cout<<ans;
	return 0;
}
```
