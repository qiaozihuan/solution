本题约束下，两个点在树上构成的链很难直接描述，但是考虑到树剖求 LCA 过程中“两个点中的较深点跳向其链顶”的一步，你会发现链上除了 $u,v$ 还有一个点是相对固定的，那就是 $\max(u,v)$ 的父亲。

想象一下有这样一个函数 $add(u,v,w)$ 表示将链 $u,v$ 上所有边的边权加 $w$，根据上文的分析，假定 $u<v$，那么函数 $add(u,v,w)$ 调用的效果就是给边 $(fa_v,v)$ 加上 $w$ 后调用 $add(u,fa_v,w)$，如果把处理所有 $u \not = v$ 的 $add(u,v,w)$ 的调用视作一个问题的话，那这个过程中我们把一个问题归纳到了子问题上，所以不妨设 $w_{i,j}$ 表示期望意义下所有形如 $add(i,j,c)$ 的调用中的 $c$ 之和，那么 $w_{i,j}$ 就会以 $\frac{1}{r_j - l_j + 1}$ 的系数转移到 $w_{i,k}$ 其中 $l_j \leq k \leq r_j$，同时会以同样的系数加到边 $k,j$ 其中依然 $l_j \leq k \leq r_j$，假若转移后 $i > j$，那么遍历到这个状态时就把值加到 $w_{j,i}$ 上，转移顺序就是两维均从大到小转移，使用差分优化即可做到 $O(n^2)$。


```cpp
#include<bits/stdc++.h>
using namespace std;
const int mod = 998244353;
const int maxn = 5e3+114;
int pre[maxn][maxn];
int l[maxn],r[maxn],inv[maxn];
int w[maxn][maxn],e[maxn][maxn];
int qpow(int a,int b){
	if(b==0) return 1;
	if(b==1) return a;
	int res=qpow(a,b/2);
	res=1ll*res*res%mod;
	if(b%2==1) res=1ll*res*a%mod;
	return res;
}
int n,m; 
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=2;i<=n;i++) cin>>l[i]>>r[i],inv[i]=qpow(r[i]-l[i]+1,mod-2);
	cin>>m;
	while(m--){
		int u,v,c;
		cin>>u>>v>>c;
		if(v<u) swap(u,v);
		w[u][v]=(1ll*w[u][v]+c)%mod;
	} 
	for(int i=n;i>=1;i--){
		for(int j=n;j>=1;j--){
			pre[i][j]=(1ll*pre[i][j]+pre[i][j+1])%mod;
			w[i][j]=(1ll*w[i][j]+pre[i][j])%mod;
			if(j>i){
				pre[i][r[j]]=(1ll*pre[i][r[j]]+1ll*w[i][j]*inv[j]%mod)%mod;
				pre[i][l[j]-1]=(1ll*pre[i][l[j]-1]+mod-1ll*w[i][j]*inv[j]%mod)%mod;
				e[j][r[j]]=(1ll*e[j][r[j]]+1ll*w[i][j]*inv[j]%mod)%mod;
				e[j][l[j]-1]=(1ll*e[j][l[j]-1]+mod-1ll*w[i][j]*inv[j]%mod)%mod;
			}else if(j<i){
				w[j][i]=(1ll*w[j][i]+w[i][j]);
			}
		}
	}
	for(int i=1;i<=n;i++){
		for(int j=n;j>=1;j--) e[i][j]=(1ll*e[i][j]+e[i][j+1])%mod; 
	}
	for(int i=2;i<=n;i++){
		int res=0;
		for(int j=l[i];j<=r[i];j++) res=(1ll*res+e[j][i]+e[i][j])%mod;
		cout<<res<<' ';
	}
	return 0;
}
```
