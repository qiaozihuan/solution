### P8290 [省选联考 2022] 填树

恩，毒瘤题目，或许我做这种已经古老到基本不会再考的算法真是证明了我的无能。

在一棵树上选择一个点，然后不断地走，不能走回头路（就像我的 OI 一样），简单来说，最后会形成一条链，然后求最后形成的链的数量和所有可能的点权和，然后每到一个节点都可以将其的点权更新为 $[l_i,r_i]$ 区间的一个数，要求最后的链上的点的极差必须小于 $k$。

感觉链上点权的值域是一个十分令人头疼的东西，感觉如果可以将其固定，必然是一件好事，然后观察数据，发现 $n\le 200$，预估本题目是一个 $O(n^3)$ 的算法，然后进一步推测可以用一维来枚举区间最小值，但是明显是错误的，所以决定先思考 $O(nk)$ 的 $40$ 分。

固定这个链上的所有点权位于 $[z,z+k]$ 之间，这样就可以保证其极差是小于 $k$ 的，这个是很容易做的，只需要将点原来的取值范围 $[l_i,r_i]$ 与 $[z,z+k]$ 取交集，这就是其目前的取值范围。

目前的模型就是：先对每个点都有其取值范围 $[nl_i,nr_i]$，$nl_i$ 和 $nr_i$ 表示点 $i$ 与 $[z,z+k]$ 取交集后全新的取值范围，然后求树上的所有链的可能个数和所有可能链的点权和。

这就是一个十分普通的树型 DP 问题了，设 $f_i$ 表示在 $i$ 的子树内以点 $i$ 为端点的可能链的个数，$g_i$ 为在 $i$ 的子树内以点 $i$ 为端点的可能链的点权和。

设 $cnt$ 是点 $i$ 可能的取值，然后 $sum$ 是点 $i$ 可能取值的点值和。

然后显然，设 $S_i$ 为 $i$ 的儿子集合，$f_i=cnt(1+\sum_{j\in S_i}f_j)$，就是在以儿子为端点的链上加一个点和自己作为一个链。

恩，$g_i=sum(1+\sum_{j\in S_i}f_j)+cnt\sum_{j\in S_i}g_j$。

对于总答案感觉就和用树形 DP 求最长链一样，感觉比较简单，就是用合并前的 $f_i$ 和 $f_j(j\in S_i)$ 以及用合并前的 $g_i$ 和 $g_j(j\in S_i)$ 进行合并。

具体的，下文的 $an1$ 表示个数，$an2$ 表示点权和。

$$an1=an1+f_if_j(j\in S_i)$$

$$an2=an2+cnt\times g_j+sum\times f_j(j\in S_i)$$

这样我们就求出了当所有点权处于 $[z,z+k]$ 的答案了。

吗？

实际上不是的，因为重复了，$[z,z+k]$ 和 $[z+1,z+k+1]$ 是重复的，所以我们应强制要求点权最小值就是 $z$，这实际不难维护，直接对着原来的树形 DP 再来一遍，求出所有点权为于 $[z+1,z+k]$ 的答案，然后将两个一减就出来了。

设当最小值为 $i$ 时，其答案是 $F_i$ 和 $G_i$。

但是现在的复杂度是 $O(nk)$ 的，是无法通过的，然而我们可以进行优化，如何优化，感觉可以一段一段的求。

怎么分段是一个问题，观测做法，感觉最难去除的是取交集的 $\min$ 和 $\max$ 操作，然后进行一个经典 trick，用分段法使得对于每一个点本段内的所有 $[z,z+k]$ 与 $[l,r]$ 的相对位置一致。

然后发现每次在段内移动 $z$，$cnt$ 和 $sum$ 的变化都是呈现一次函数式的，所以以最高次来计算，最后的答案相当于最多 $n$ 个一次函数相乘又接近 $n$ 个相加，所以答案相当于一个 $n+1$ 次的多项式，这就有规律了，但显然不是一个一个算，取前缀和，多项式的前缀和显然还是多项式，但是幂次加一，所以是一个最多 $n+2$ 次的多项式，所以我们将段头前 $n+3$ 个暴力求出转化点值表示法，然后自然就可以直接求出这个段尾的答案也就是本段的答案。

对于不会拉插的同学，推销一下我的博客 [拉插学习笔记](https://www.cnblogs.com/Kcjhdsq/p/21456370)。

比较坑的点感觉就是在那些地方去断点，画一下图就只知道这个 $\max$ 和 $\min$ 在 $l-1,l-k,r-k+1,r,r+1$ 这 $5$ 处会有变化，所以取这五处断点即可。

给一下代码，自认为马蜂优良。

```
#include<bits/stdc++.h>
using namespace std;
const int N=205;
const int mod=1e9+7;
int n;
vector<int>e[N];
pair<int,int>p[N];
int f[N],g[N];
int b[N*5],bb[N*5],tt=0,tot=0;
int an1,an2;
int x1[N],x2[N];
int jc[N],inv[N];
void dfs(int x,int fax,int z,int k) {
	int cnt,sum;
	if(min(p[x].second,z+k)<max(p[x].first,z))cnt=0,sum=0;
	else {
		cnt=max(0,min(p[x].second,z+k)-max(p[x].first,z)+1);
		sum=(max(0ll,(long long)((long long)min(p[x].second,z+k)+max(p[x].first,z))*cnt/2)%mod);
	}
	f[x]=cnt,g[x]=sum;
	an1=((long long)an1+cnt)%mod,an2=((long long)an2+sum)%mod;
	for(auto y:e[x]) {
		if(y==fax)continue;
		dfs(y,x,z,k);
		an1=((long long)an1+(long long)f[x]*f[y]%mod)%mod;
		an2=((long long)an2+(long long)f[x]*g[y]%mod+(long long)f[y]*g[x]%mod)%mod;
		f[x]=((long long)f[x]+(long long)cnt*f[y]%mod)%mod;
		g[x]=((long long)g[x]+(long long)cnt*g[y]%mod+(long long)f[y]*sum%mod)%mod;
	}
}
int poww(int a,int b){
	int an=1;
	while(b){
		if(b&1)an=(long long)an*a%mod;
		a=(long long)a*a%mod;
		b>>=1;
	}
	return an;
}
int main() {
	int k;
	cin>>n>>k;
	jc[0]=inv[0]=1;
	for(int i=1;i<=n+3;i++)jc[i]=(long long)jc[i-1]*i%mod;
	inv[n+3]=poww(jc[n+3],mod-2);
	for(int i=n+2;i>=1;i--)inv[i]=(long long)inv[i+1]*(i+1)%mod;
	for(int i=1; i<=n; i++)cin>>p[i].first>>p[i].second;
	for(int i=1; i<=n; i++)b[++tt]=max(p[i].first-1,1);
	for(int i=1; i<=n; i++)b[++tt]=max(p[i].first-k,1);
	for(int i=1; i<=n; i++)b[++tt]=max(p[i].second-k+1,1);
	for(int i=1; i<=n; i++)b[++tt]=max(p[i].second,1);
	for(int i=1; i<=n; i++)b[++tt]=max(p[i].second+1,1);
	b[0]=1;
	sort(b,b+1+tt);
	for(int i=0; i<=tt; i++)if(i==0||b[i]!=b[i-1])bb[++tot]=b[i];
	for(int i=1; i<n; i++) {
		int u,v;
		cin>>u>>v;
		e[u].push_back(v);
		e[v].push_back(u);
	}
	int ans1=0,ans2=0;		
	for(int i=2; i<=tot; i++) {
		int l=bb[i-1],r=bb[i]-1;
		if(r-l+1<=n+3) {
			for(int j=l; j<=r; j++) {
				for(int o=1; o<=n; o++)f[o]=g[o]=0;
				an1=0,an2=0;
				dfs(1,0,j,k);
				ans1=((long long)ans1+an1)%mod;
				ans2=((long long)ans2+an2)%mod;
				an1=0,an2=0;
				dfs(1,0,j+1,k-1);
				ans1=((long long)ans1+(mod-an1)%mod)%mod;
				ans2=((long long)ans2+(mod-an2)%mod)%mod;
			}
		}
		else{
			int to=0;
			int qz1=0,qz2=0;
			for(int j=l; j<=l+n+2; j++) {
				for(int o=1; o<=n; o++)f[o]=g[o]=0;
				an1=0,an2=0;
				dfs(1,0,j,k);
				int a1=an1,a2=an2;
				an1=0,an2=0;
				dfs(1,0,j+1,k-1);
				a1=((long long)a1+(mod-an1)%mod)%mod;
				a2=((long long)a2+(mod-an2)%mod)%mod;	
				++to;
				qz1=((long long)qz1+a1)%mod;
				qz2=((long long)qz2+a2)%mod;
				x1[to]=qz1,x2[to]=qz2;
			}
			int lc=1;
			int x=r-l+1;
			for(int j=1;j<=to;j++)lc=((long long)lc*(x-j))%mod;
			int ans=0;
			for(int j=1;j<=to;j++){
				if((to-j)&1)ans=((long long)ans+((long long)mod-((long long)x1[j]*lc%mod*inv[j-1]%mod*inv[to-j]%mod*poww(x-j,mod-2)%mod)%mod))%mod;
				else ans=((long long)ans+((long long)x1[j]*lc%mod*inv[j-1]%mod*inv[to-j]%mod*poww(x-j,mod-2)%mod))%mod;
			}
			ans1=((long long)ans1+ans)%mod;
			ans=0;
			for(int j=1;j<=to;j++){
				if((to-j)&1)ans=((long long)ans+((long long)mod-((long long)x2[j]*lc%mod*inv[j-1]%mod*inv[to-j]%mod*poww(x-j,mod-2)%mod)%mod))%mod;
				else ans=((long long)ans+((long long)x2[j]*lc%mod*inv[j-1]%mod*inv[to-j]%mod*poww(x-j,mod-2)%mod))%mod;
			}
			ans2=((long long)ans2+ans)%mod;
		}
	}
	cout<<ans1<<'\n'<<ans2<<"\n";
	return 0;
}
```
