考虑暴力，不难想到可以先对每一个集合排序，枚举 $i,j$ 再归并一样的统计答案

考虑怎么优化，我们需要思考什么时候一个元素产生了贡献

假设现在考虑到了 $S_i,S_j$，现在有一个元素 $S_{i,x}$ 有贡献，那么 $S_{j,m-x+1 \sim m}$ 都是无法产生贡献的，不难想到充要条件是 $S_{i,x}<S_{j,m-x+1}$，所以 $S_{i,x},S_{j,m-x+1}$ 只有最小值有贡献。

可以根据这个性质列出式子：$\displaystyle\sum_{i=1}^n\sum_{j=i+1}^{n}\sum_{x=1}^{m}\min(S_{i,x},S_{j,m-x+1})$。

这个不好维护，转换为 $\displaystyle\sum_{x=1}^{m}\sum_{i=1}^n\sum_{j=i+1}^{n}\min(S_{i,x},S_{j,m-x+1})$。

这个可以离散配权值树状数组维护，维护方式非常简单，只要维护前缀权值和后缀数量就可以了。

贴个代码：

```cpp
#include<bits/stdc++.h>
// #define int long long
#define ll long long
using namespace std;
/*
#pragma region 哈基米
*/
inline int read(){
	int x=0,f=1;char c=getchar();
	while(c>'9'||c<'0') {if(c=='-')f=-1;if(c==EOF) return 0;c=getchar();}
	while(c>='0'&&c<='9') {x=(x<<3)+(x<<1)+(c^48);c=getchar();}
	return x*f;
}
const int N=1e4+5,M=2e6+5;
int n,m,p,hsl,s[N][105],ls[M],last[N],lst[N];ll ans[N];
struct que{int x,s[105];}q[N];
struct tree{
	ll tr[M];int con[M],tot;
	#define lb x&(-x)
	void add(int x){const int k=ls[x];tot++;while(x<M) tr[x]+=k,con[x]++,x+=lb;}
	void del(int x){const int k=ls[x];tot--;while(x<M) tr[x]-=k,con[x]--,x+=lb;}
	ll sum(int x){ll res=0;while(x) res+=tr[x],x-=lb;return res;}
	int cnt(int x){int res=tot;while(x) res-=con[x],x-=lb;return res;}
}tr;
signed main(){
	// freopen("1.in" ,"r",stdin );
	n=read(),m=read(),p=read();
	for(int i=1;i<=n;i++) for(int j=1;j<=m;j++) s[i][j]=ls[++hsl]=read();
	for(int i=1;i<=p;i++) {q[i].x=read();for(int j=1;j<=m;j++) q[i].s[j]=ls[++hsl]=read();}
	sort(ls+1,ls+hsl+1);hsl=unique(ls+1,ls+hsl+1)-ls-1;
	for(int i=1;i<=n;i++) for(int j=1;j<=m;j++) s[i][j]=lower_bound(ls+1,ls+hsl+1,s[i][j])-ls;
	for(int i=1;i<=p;i++) for(int j=1;j<=m;j++) q[i].s[j]=lower_bound(ls+1,ls+hsl+1,q[i].s[j])-ls;
	for(int i=1;i<=n;i++) sort(s[i]+1,s[i]+m+1);for(int i=1;i<=p;i++) sort(q[i].s+1,q[i].s+m+1);
	for(int j=1;j<=m;j++) {
		for(int i=1;i<=n;i++) lst[i]=s[i][m-j+1],last[i]=s[i][j];
		for(int i=1;i<=n;i++) ans[0]+=tr.sum(last[i]-1)+1ll*ls[last[i]]*tr.cnt(last[i]),tr.add(lst[i]);
		for(int i=1;i<=p;i++) {
			const int x=q[i].x;
			tr.del(lst[x]);ans[i]-=tr.sum(last[x]-1)+1ll*ls[last[x]]*tr.cnt(last[x]);
			last[x]=q[i].s[j],lst[x]=q[i].s[m-j+1];
			ans[i]+=tr.sum(last[x]-1)+1ll*ls[last[x]]*tr.cnt(last[x]);tr.add(lst[x]);
		}
		for(int i=1;i<=n;i++) tr.del(lst[i]);
	}
	for(int i=1;i<=p;i++) ans[i]+=ans[i-1];
	for(int i=0;i<=p;i++) printf("%lld\n",ans[i]);
	return 0;
}
```
