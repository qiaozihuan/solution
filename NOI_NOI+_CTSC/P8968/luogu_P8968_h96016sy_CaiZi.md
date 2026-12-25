[简单版本题解](/article/x7r7rlna)，关于博弈的部分全部在那篇题解里，这篇题解只讲述数据结构优化，建议看一眼最后一段，一些记号会在这篇题解中用到。

考虑优化向上跳的过程。如果某次 $t\le s_v$，则我们可以直接向上跳一次，$t$ 变为自身 $2$ 倍。

然后考虑使用一种非常巧妙的方式平衡复杂度，记 $g_{i,k}$ 表示点 $i$ 中最大的满足以下条件的祖宗：
- 记该点的兄弟的子树和为 $s_j$，满足 $s_j>2^k$。特别的，若某个点没有兄弟，则总是不满足这个条件。

这个的转移是容易的，如果点 $i$ 本身就满足条件，那很显然 $g_{i,k}=i$；否则 $g_{i,k}=g_{fa_i,k}$；若找不到这个点记为 $1$ 即可。

若某次向上跳时 $t$ 无法翻倍，则跳到 $g_{i,\lfloor\log t\rfloor}$，可以用类似前缀和的东西快速求出这一段之间的贡献。然后你会发现，因为 $2^{\lfloor\log t\rfloor}\ge\frac{1}{2}t$，所以跳后 $t$ 至少变为自身的 $\frac{3}{2}$ 倍。

然后就做完了，时间复杂度 $O(n\log V)$。

代码：
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,t,f[1000001],s[1000001],u[1000001],w[1000001],l[1000001],g[1000001][61];
signed main(){
	cin.tie(nullptr)->sync_with_stdio(0);
	cin>>n;
	for(int i=2;i<=n;i++){
		cin>>f[i];
	}
	for(int i=1;i<=n;i++){
		cin>>s[i];
	}
	for(int i=n;i>=1;i--){
		s[f[i]]+=s[i];
	}
	for(int i=2;i<=n;i++){
		if(l[f[i]]==0){
			l[f[i]]=i;
		}
		else{
			u[l[f[i]]]=s[i];
			u[i]=s[l[f[i]]];
		}
	}
	for(int k=0;k<=60;k++){
		g[1][k]=1;
	}
	for(int i=2;i<=n;i++){
		w[i]=w[f[i]];
		for(int k=0;k<=60;k++){
			g[i][k]=g[f[i]][k];
		}
		if(u[i]!=0){
			for(int k=0;k<=60;k++){
				if(u[i]>(1ll<<k)){
					g[i][k]=i;
				}
			}
			w[i]+=u[i];
		}
	}
	for(int i=1,j,k;i<=n;i++){
		j=i;
		t=s[i];
		while(j!=1){
			if(u[j]!=0&&t<=u[j]){
				t*=2;
				j=f[j];
			}
			else{
				k=g[j][__lg(t)];
				t+=w[j]-w[k];
				j=k;
				if(u[j]!=0&&t>=u[j]){
					t+=u[j];
					j=f[j];
				}
			}
		}
		cout<<t<<' ';
	}
	return 0;
}
```
