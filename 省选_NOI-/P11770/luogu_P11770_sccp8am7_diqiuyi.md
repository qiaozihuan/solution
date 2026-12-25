考虑三个数 $i,j,k(i<j<k)$，若 $i\mid j\land j\mid k$，那么显然 $k$ 的最大值不会从 $i$ 处转移来。因为只考虑 $i$ 处的转移时 $j$ 的答案比 $k$ 大，那么 $j$ 转移到 $k$ 显然只会更大。

设 $f(i)$ 表示最后 $i$ 处最大雪团的体积。

所以 $i$ 的答案会从 $\dfrac{i}{p}$ 转移而来，即 $f(i)=\max f(\dfrac{i}{p})+\dfrac{n}{\frac{i}{p}}-p+1$。这可以看成是一条从 $i$ 走到 $1$ 的路径，显然所有的 $-p+1$ 都是要走到的，那么我们只要 $\dfrac{n}{\frac{i}{p}}$ 最大，所以 $i$ 会从 $\dfrac{i}{\operatorname{maxp}(i)}$ 处转移而来。

此时我们已经写出了 $f(i)$ 的计算方法，每次直接做就是 $O(Tn\log\log n)$ 的。

考虑优化，我们从小到大枚举 $n$，那么我们首先要加上 $f(n)$ 的贡献。然后我们需要考虑维护出 $\dfrac{n}{\frac{i}{p}}$ 的变化。显然这个东西变化当且仅当 $\frac{i}{p}$ 是 $n$ 的因数，它的贡献是它在所有 $f$ 的路径中出现的次数，直接枚举因数计算就可以做到 $O(T+n\log n)$。

但是直接存储所有因数会炸空间，我们存下每个数的最小质因子，然后质因数分解每个数，再 dfs 出所有因数即可。
```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;
int t,n,tot,p[30],k[30],len,prime[214514],cnt[2000005],minp[2000005];
bitset<2000005> vis;
ll ans[2000005];
void dfs(int x,int now,int P){
	if(x>len){
		ans[P]+=cnt[now];
		return ;
	}
	for(int i=0;i<=k[x];i++){
		dfs(x+1,now,P);
		if(i<k[x]) now*=p[x];
	}
}
int main(){
	ios::sync_with_stdio(0),cin.tie(0);
	for(int i=2;i<=2000000;i++){
		if(!vis[i]) prime[++tot]=i,minp[i]=i;
		for(int j=1;prime[j]*i<=2000000;j++){
			vis[i*prime[j]]=1,minp[i*prime[j]]=prime[j];
			if(j==minp[i]) break;
		}
	}
	ans[1]=cnt[1]=1;
	for(int i=2;i<=2000000;i++){
		ans[i]=ans[i-1],len=0;
		int j=i,now,lst=0;
		while(j>1){
			if(minp[j]==lst) now++;
			else{
				if(lst) p[++len]=lst,k[len]=now;
				lst=minp[j],now=1;
			}
			j/=minp[j];
		}
		p[++len]=lst,k[len]=now;
		for(int o=len,nw=i;o;o--)
			for(int z=1;z<=k[o];z++)
				ans[i]+=i/(nw/p[o])-p[o]+1,nw/=p[o];
		dfs(1,1,i);
		for(int o=len,nw=i;o;o--)
			for(int z=1;z<=k[o];z++)
				cnt[nw/=p[o]]++;
	}
	cin>>t;
	while(t--) cin>>n,cout<<ans[n]<<'\n';
	return 0;
}
```
