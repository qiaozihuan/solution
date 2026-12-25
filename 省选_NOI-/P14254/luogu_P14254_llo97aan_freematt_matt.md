第一次场切蓝题，写篇题解纪念一下。暨为我稀烂的文化课月考哀悼。

记点 $i$ 的深度为 $d_{i}$，以点 $i$ 为根的子树最大深度为 $md_{i}$。显然 $O(n)$ 即可处理出来。

发现可以首先钦定 $b_1$ 的位置。

有一个结论：对所有的 $i\geq 2$，都有 $d_{b_i}=d_{b_1}$。用反证法。如果 $d_{b_i} < d_{b_1}$，那么不符合题目深度非降的要求。如果 $d_{b_i} > d_{b_1}$，那么以 $b_{i}$ 为根的子树中的节点深度最小也是 $d_{b_i}$，$\bigcap_{i=2}^{k+1} S_i$ 的结果不可能包含 $d_{b_1}$，不符合要求。结论得证。

还有一个结论：对所有得 $i\geq 2$，都有 $md_{b_i} \geq md_{b_1}$。证明与上一个结论类似，如果 $md_{b_i} < md_{b_1}$，那么以 $b_1$ 为根节点的子树中深度最大的节点不可能被 $\bigcap_{i=2}^{k+1} S_i$ 包含。

但是，如果选择的 $b_i$ 全都有 $md_{b_i} > md_{b_1}$（而不存在 $md_{b_i}=md_{b_1}$）的话，$\bigcap_{i=2}^{k+1} S_i$ 就会比 $S_1$ 多出一些元素，依然不符合题目要求。因此可以考虑先强制选择一个 $md_{b_i}=md_{b_1}$ 的点，再选择其他的点。

记 $p$ 是同时满足上述两条结论的 $b_i$ 数量，记 $q$ 是满足第一条结论、$md_{b_i}=md_{b_1}$ 的数量。若 $q=0$，直接跳过当前的 $b_1$（因为 $\bigcap_{i=2}^{k+1} S_i$ 肯定会比 $S_1$ 大）。同时 $b_i$ 不能把 $p$ 全都选完了，要留至少一条给 $1$ 节点。所以当 $p<k$ 时也直接跳过。

在 $p$ 个点中选剩下 $k-1$ 个点的方案数量是 $A_{p}^{k-1}$，完全没选到 $q$ 的方案数量时 $A_{p-q}^{k-1}$，所以合法方案总数就是 ${A_{p}^{k-1}} -A_{p-q}^{k-1}$。特别地，当 $p-q=k-1$ 时答案为 $A_{p}^{k-1}$，因为此时即使所有 $b_i$ 都选到了那 $p-q$ 个点（即 $md_{b_i} > md_{b_1}$），剩下 $q$ 个点全部归 $1$ 节点管，仍然能使 $\bigcap_{i=2}^{k+1} S_i$ 不比 $S_1$ 大。枚举 $b_1$，把各个点的合法方案数量全部加起来就做完了。

可以提前预处理出要用到的所有 $A$ 的值。

将所有点以 $d_i$ 为第一关键字，$md_i$ 为第二关键字升序排序，就可以 $O(n)$ 求出来对于所有的 $1\leq i \leq n$，$b_1=i$ 时 $p$ 与 $q$ 的值。

时间复杂度 $O(n \log n)$，瓶颈在于排序。

```cpp
#include <bits/stdc++.h>

using namespace std;

const int N = 1e6+10, fff=998244353;

#define ll unsigned long long

int n,k, p[N], d[N], md[N], cur, ord[N], ps[N], qs[N];
ll a[N];
vector<int> g[N];

void cad(int x, int v) {
	d[x]=v, md[x]=v;
	for(int j=0;j<g[x].size();j++) {
		cad(g[x][j], v+1);
		md[x]=max(md[x], md[g[x][j]]);
	}
}

void exgcd(int a, int b, int &x, int &y) {
	if(b==0) {
		x=1;
		y=0;
		return;
	}
	exgcd(b,a%b,x,y);
	int x1=y, x2=x-(a/b)*y;
	x=x1, y=x2;
}

int mo(int a) {
	int x,y; exgcd(a,fff,x,y);
	x=x-(x/fff)*fff;
	while(x<0)x+=fff;
	return x%fff;
}

bool cmp(int a, int b) {
	if(d[a]!=d[b])return d[a]<d[b];
	else return md[a]<md[b];
}

int main() {
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	//写了3h 丢死人了. 
	cin>>n>>k;
	ord[1]=1;
	for(int i=2;i<=n;i++) {
		ord[i]=i;
		cin>>p[i];
		g[p[i]].push_back(i);
	}
	a[k]=1;
	for(int i=2;i<=k;i++) {
		a[k]*=i, a[k]%=fff;
	}
	for(int i=k+1;i<=n;i++) {
		a[i]=(i*a[i-1])%fff; a[i]*=mo(i-k+1), a[i]%=fff;
	} 
	cad(1,1);
	sort(ord+1,ord+1+n,cmp);
	int l=2;
	for(int i=2;i<=n;i++) {
		if(i==n||d[ord[i]]!=d[ord[i+1]]) {
			int c=0;
			for(int k=l;k<=i;k++) {
				++c;
				if(k==i||md[ord[k]]!=md[ord[k+1]]) {
					qs[ord[k]]=c;
					c=0;
				}
			}
			c=0;
			for(int k=i;k>=l;k--) {
				if(k!=i&&md[ord[k]]==md[ord[k+1]]) {
					qs[ord[k]]=qs[ord[k+1]];
				}
				if(k==i||md[ord[k]]!=md[ord[k+1]]) c+=qs[ord[k]];
				ps[ord[k]]=c;
			}
			l=i+1;
		}
	}
	ll ans=0;
	for(int i=2;i<=n;i++) {
		int p=ps[i]-1, q=qs[i]-1;
		if(p<k||q==0) continue;
		if(p==q)ans+=a[p], ans%=fff;
		else ans+=(a[p]+fff-a[p-q])%fff, ans%=fff;
	}
	cout<<ans;
	return 0;
}
```

爱人离开我，不说为什么。
