赛时花俩小时想上个题，发现一车人过这个，遂写这个题。

注意到序列长度始终小于 $10^{18}$，所以 $3$ 操作最多执行 $64$ 次，不用去管。

我们发现塞序列这种东西 $\log$ 并不太能做，遂考虑分块。

我们可以先离散化值域，然后按照值域，每 $B$ 个就分一块，分为 $\frac{n}{B}$ 块。

每一块我们都跑一遍树上前缀和来维护链上查询有多少个属于这一块的数。

显然需要维护最近公共祖先。

我们每次询问首先枚举每个块来确定属于哪块，然后枚举枚举块内元素来确定具体值。

所以我们要统计每个点出现次数，链加单查就是单加子树查。

树状数组即可。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
vector<int> s[100009];
int n;
int w[100009];
int p[100009];
bool cmp(int a,int b){
	return w[a]<w[b];
}
int B;
int lx[100009];
int dp[100009][409];
int lcc[100009][29];
int dep[100009];
int inn;
int l[100009];
int r[100009];
void dfs(int t){
	dp[t][lx[t]]++;
	for(int i=0;i<=n/B;i++){
		dp[t][i]+=dp[lcc[t][0]][i];
	}
	l[t]=++inn;
	dep[t]=dep[lcc[t][0]]+1;
	for(auto v:s[t]){
		if(v!=lcc[t][0]){
			lcc[v][0]=t;
			dfs(v);
			
		}
	}
	r[t]=inn;
}
int lca(int u,int v){
	if(dep[u]<dep[v]){
		swap(u,v);
	}
	for(int i=20;i>=0;i--){
		if(dep[lcc[u][i]]>=dep[v]){
			u=lcc[u][i];
		}
	}
	if(u==v){
		return u;
	}
	for(int i=20;i>=0;i--){
		if(lcc[u][i]!=lcc[v][i]){
			u=lcc[u][i],v=lcc[v][i];
		}
	}
	return lcc[u][0];
}
struct szsz{
	int f[100009];
	int lowbit(int t){
		return t&(-t);
	}
	void ps(int t,int k){
		if(t==0){
			return;
		}
		while(t<=n){
			f[t]+=k;
			t+=lowbit(t);
		}
	}
	int cx(int t){
		int ans;
		ans=0;
		while(t){
			ans+=f[t];
			t-=lowbit(t);
		}
		return ans;
	}
	int query(int t){
		return cx(r[t])-cx(l[t]-1);
	}
	void did(int x,int y,int k){
		ps(l[x],k);
		ps(l[y],k);
		ps(l[lcc[lca(x,y)][0]],-k);
		ps(l[lca(x,y)],-k);
	}
	
}f;
int cs[409];
signed main(){
	cin>>n;
	B=sqrt(n);
	if(B<1){
		B=1;
	}
	for(int i=1;i<=n;i++){
		cin>>w[i];
		p[i]=i;
	}
	sort(p+1,p+1+n,cmp);
	for(int i=1;i<=n;i++){
		lx[p[i]]=i/B;
	}
	for(int i=1;i<n;i++){
		int u,v;
		cin>>u>>v;
		s[u].push_back(v),s[v].push_back(u);
	}
	dfs(1);
	for(int j=1;j<=20;j++){
		for(int i=1;i<=n;i++){
			lcc[i][j]=lcc[lcc[i][j-1]][j-1];
		}
	}
	int q;
	cin>>q;
	int cd;
	cd=0;
	while(q--){
		int o;
		cin>>o;
		if(o==1){
			int u,v,k;
			cin>>u>>v>>k;
			f.did(u,v,k);
			int g;
			g=lca(u,v);
			for(int i=0;i<=n/B;i++){
				cs[i]+=(dp[u][i]+dp[v][i]-dp[g][i]-dp[lcc[g][0]][i])*k;
				cd+=(dp[u][i]+dp[v][i]-dp[g][i]-dp[lcc[g][0]][i])*k;
			}
		}else if(o==3){
			if(cd==0){
				continue;
			}
			cd*=2;
			for(int i=0;i<=n/B;i++){
				cs[i]*=2;
			}
			for(int i=0;i<=n;i++){
				f.f[i]*=2;
			}
		}else{
			if(cd==0){
				cout<<1<<endl;
				continue;
			}
			int o;
			o=0;int k;
			k=(cd+1)/2;
			for(int i=0;i<=n/B;i++){
				if(k<=cs[i]){
					o=i;
					break;
				}
				k-=cs[i];
			}
			for(int i=max(o*B,1ll);i<=o*B+B-1&&i<=n;i++){
				int d;
				d=f.query(p[i]);
				if(d>=k){
					cout<<w[p[i]]<<endl;
					break;
				}else{
					k-=d;
				}
			}
		} 
	}
	return 0;
}
```

时间复杂度可以做到 $O(n\sqrt{n\log n})$，但是这样会爆空间，所以这里实现的是 $O(n^{1.5}\log n)$。

赛后经过与群友讨论学到可以做到 $O(n^{1.5})$ 时间和 $O(n)$ 空间，具体的，我们发现我们加操作次数是 $O(m)$ 的，询问次数是 $O(m\sqrt n)$ 的，我们可以分块，达到操作 $O(\sqrt n)$，询问 $O(1)$。

时间就解决了。

空间上，我们可以树分块，然后每个关键点记录每个块的次数前缀和，操作和查询我们找到最近的祖先关键点，然后过程中的直接加。

这样空间就是根号乘根号就是线性的。

于是我们就做完了。
