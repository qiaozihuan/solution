显然我们不能对所有数都算一遍。注意到对于一个 $k$，若存在 $f(x)=k$，则 $k$ 的质因数必然是 $\{2,3,5,7\}$ 的子集。爆搜一下发现满足条件的 $k$ 只有约 $60000$ 个，且若 $x$ 和 $f(x)$ 连边，所有满足条件的数会构成一棵树。

我们对每个 $k$，算出满足 $f(x)=k$ 的数，这个东西可以数位 dp 解决。然后每个点的最终答案就是它的子树的答案和。

但是这样复杂度过高，无法通过。

发现很多数最后会变成 $0$，考虑只算非 $0$ 的子树的答案，发现剩余的点只有 $193$ 个，再做数位 dp 即可通过。$0$ 的答案拿 $n$ 减去剩下的即可。
```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;
ll n,a[60000],val[60000],ord[60005],f[20][60005],s[20][60005],ret[15];
unordered_map<ll,int> id;
int p[4]={2,3,5,7},d[20],tot,t,pa[60000];
vector<int> son[60000],ok;
void dfs(int x,ll now){
	if(x==4){
		a[++tot]=now,id[now]=tot;
		return ;
	}
	for(;;){
		dfs(x+1,now);
		if(now<=150094635296999121ll/p[x])
			now*=p[x];
		else break;
	}
}
ll F(ll x){
	ll res=1;
	while(x) res*=x%10,x/=10;
	return res;
}
void dfs(int x){
	for(int y:son[x]) 
		dfs(y),val[x]+=val[y];
}
void col(int x){
	ok.push_back(x);
	for(int y:son[x])
		col(y);
}
int main(){
	ios::sync_with_stdio(0),cin.tie(0);
	dfs(0,1);
	for(int i=1;i<=tot;i++)
		if(a[i]>9)
			pa[i]=id[F(a[i])],son[pa[i]].push_back(i);
	for(int i=1;i<=9;i++) col(id[i]);
	f[0][1]=1;
	for(int i=1;i<=18;i++)
		for(int j=1;j<=tot;j++){
			for(int k=1;k<=9;k++)
				if(!(a[j]%k))
					f[i][j]+=f[i-1][id[a[j]/k]];
			s[i][j]=s[i-1][j]+f[i][j];	
		}
	cin>>t;
	while(t--){
		cin>>n;
		for(int x:ok) val[x]=0;
		int len=0;ret[0]=n;ll nn=n;
		while(n) d[++len]=n%10,n/=10;
		ll now=1;
		for(int i=len;i;i--){
			if(i==len)
				for(int j:ok) 
					val[j]+=s[i-1][j];
			if(!d[i]) break;
			for(int j=1;j<d[i];j++){
				ll nv=now*j;
				for(int k:ok)
					if(!(a[k]%nv))
						val[k]+=f[i-1][id[a[k]/nv]];
			}
			now*=d[i];
			if(i==1) val[id[now]]++;	
		}
		for(int i=1;i<=9;i++) dfs(id[i]);
		for(int i=1;i<10;i++) ret[i]=val[id[i]],ret[0]-=ret[i];
		for(int i=0;i<10;i++) cout<<ret[i]<<' ';
		cout<<'\n';
	}
	return 0;
} 
```
