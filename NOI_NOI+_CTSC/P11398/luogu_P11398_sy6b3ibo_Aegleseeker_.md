**Trick：倍增分块。**

观察一下我们要求什么，肯定没有什么办法能同时处理乘法和异或，注意到有 $\sum k\le 5\times 10^7$ 的限制，那么可以宣称复杂度肯定是带 $\sum k$ 的了。

从高往低枚举 $k$，需考虑如何快速求位置 $k$ 的权值。在线区间众数通常考虑分块，维护如下信息：

- $cnt_{i,j}$：前 $i$ 个块中数 $j$ 的出现次数。
- $s_i$：前 $i$ 个块的众数。

其中 $s_i$ 可以通过 $s_{i-1}$ 与当前块的 $O(B)$ 个元素求出。

单点改只需将后面所有块的对应信息修改，前缀查询只需拆成前缀的若干整块和一个散块，用递推 $s_i$ 的类似方法将散块中的数加入临时桶即可求出前缀众数。

这样我们就可以做到 $O((n+m+\sum k)\sqrt n)$ 了，无法通过。

显然每次做前缀查询的时候我们都可以顺便求出一整个块的前缀众数，考虑从后往前依次枚举每个块，并算出块内答案，若块内存在符合要求的 $k$ 就结束。这样每次至多需枚举长度为 $O(k+B)$ 的后缀，可以做到 $O(\sum k+(n+m)\sqrt n)$ 了，可能无法通过。

目前的劣势在于若 $k$ 在块内最右侧时就会额外造成 $O(B)$ 的贡献，我们希望让多计算的这部分贡献尽量少。注意到 $\sum k$ 有保证，那么能否设计一种分块，使得 $k$ 所在块长为 $O(n-k+1)$ 级别？

考虑倍增分块。具体来说，从右往左，令块的大小分别为 $2^0,2^1,\dots,2^i$，类比倍增的思想。那么对于倒数第 $x$ 个位置，显然 $x$ 到 $2x$ 内必会出现块的分界点，因此 $x$ 所在块长为 $O(x)$ 级别。

根据以上分析，使用倍增分块即可做到 $O(\sum k+(n+m)\log n)$，可以通过！

```cpp
//代码中为了好写，块的编号是倒着的
#include<bits/stdc++.h>
using namespace std;
const int N=3e5+5;
const int M=25;
#define int long long
int n,m,T,tot;
int vala[N],valb[N];
int L[M],R[M],belong[N],s[M];
long long cnt[M][N],val[N];
void build(){
	int i=n;
	for(int j=0;i>=1;j++){
		L[++tot]=max(1ll,i-(1<<j)+1),R[tot]=i;
		for(int k=L[tot];k<=R[tot];k++) belong[k]=tot;
		i-=(1<<j);
	}
	for(int i=tot;i>=1;i--){
		s[i]=s[i+1];
		for(int j=1;j<=n;j++) cnt[i][j]=cnt[i+1][j];
		for(int j=L[i];j<=R[i];j++){
			cnt[i][valb[j]]+=vala[j];
			int u=cnt[i][valb[j]],v=cnt[i][s[i]];
			if(u>v||(u==v&&valb[j]>s[i])) s[i]=valb[j];
		}
	}
}
void update(int x,int y){
	vala[x]+=y;
	for(int i=belong[x];i>=1;i--){
		cnt[i][valb[x]]+=y;
		int u=cnt[i][valb[x]],v=cnt[i][s[i]];
		if(u>v||(u==v&&valb[x]>s[i])) s[i]=valb[x];
	}
}
int solve(long long q){
	long long res=0;
	for(int i=1;i<=tot;i++){
		int tmps=s[i+1];
		for(int j=L[i];j<=R[i];j++){
			cnt[i+1][valb[j]]+=vala[j];
			int u=cnt[i+1][valb[j]],v=cnt[i+1][tmps];
			if(u>v||(u==v&&valb[j]>tmps)) tmps=valb[j];
			val[j]=1ll*tmps*vala[j];
		}
		for(int j=L[i];j<=R[i];j++) cnt[i+1][valb[j]]-=vala[j];
		for(int j=R[i];j>=L[i];j--){
			res^=val[j];
			if(res==q) return n-j+1;
		}
	}
	assert(0);
	return n;
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cin>>T>>n>>m;
	for(int i=1;i<=n;i++) cin>>vala[i]>>valb[i];
	build();
	while(m--){
		int op;
		cin>>op;
		if(op==1){
			int x,y;
			cin>>x>>y;
			update(x,y);
		}else{
			long long q;
			cin>>q;
			cout<<solve(q)<<'\n';
		}
	}
	return 0;
}
```
