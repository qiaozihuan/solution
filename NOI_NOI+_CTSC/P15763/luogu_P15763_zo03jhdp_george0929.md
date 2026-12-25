给一个暴力构造的做法。

首先不带脑子的给出 $n=71$ 构造：

> 使用 $8$ 进制，即利用 $8^{10}>10^9$，进行 $8$ 进制组合构造。
>
> 具体地，构造一个菊花套链，即只有根节点度数 $>2$，根节点连出的第 $i$ 个链包含 $7$ 个父边权为 $8^{i-1}$ 的点。
>
> 查询时拆为 $10$ 个到根链，然后合并为 $5$ 个路径。

考虑优化上述构造，本质是我们只利用了到根链，没有使用所有路径。

因此考虑将构造改为一个菊花套 $5$ 个链，每个链可以选择一个区间。由于限制 $n\leq 65$，因此链的长度应是四个边数为 $13$ 的链加上一个边数为 $12$ 的链，这些链共用一个端点。

那么我们需要解决的问题是：构造一个长为 $len$ 的数列 $a$，最大化 $x$ 使得 $\left([1,x]\cap \Z\right)\in\{s|\exist{l,r},\sum\limits_{i=l}^{r}a_i=s\}$。

直觉上 $a$ 应该呈指数分布，但事实与直觉相反，通过爆搜 $len\leq 5$ 的情况，我们发现最优解满足以下两个性质：

- $\max a$ 不会很大。
- $a$ 的不同数字个数为 $O(1)$。

因此，对 $\max a$ 和 $a$ 的不同数字个数这两个维度，进行迭代加深搜索，可以在 $\max a=8$，不同数字个数 $=4$ 的情况下得到可以覆盖 $10^9$ 的解。

::::info[搜索代码]

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
int n,a[100005],vis[105],lim,limdif;
int res=0,ans[100005];
void dfs(int p,int dif){
	if(dif>limdif) return;
	if(p>n){
		memset(vis,0,sizeof(vis));
		for(int i=1;i<=n;i++){
			int s=0;
			for(int j=i;j<=n;j++){
				s+=a[j];
				vis[s]=1;
			}
		}
		int p=100;
		for(int i=1;i<=100;i++){
			if(!vis[i]){
				p=i-1;
				break;
			}
		}
		if(p>res){
			res=p;
			for(int i=1;i<=n;i++) ans[i]=a[i];
		}
		return; 
	}
	for(int i=1;i<=lim;i++){
		a[p]=i;
		dfs(p+1,dif+(i!=a[p-1]));
		a[p]=0;
	}
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>n;
	limdif=4;
	for(lim=1;;lim++){
		int preres=res;
		a[1]=1;
		dfs(2,0);
		if(res==preres) break;
	}
	cout<<res<<"\n";
	for(int i=1;i<=n;i++){
		cout<<ans[i]<<" ";
	}
}
```

::::

::::info[搜索代码输出]

```
n=13:
64
1 3 3 3 3 8 8 8 8 8 8 2 5
n=12:
56
1 3 3 3 3 8 8 8 8 8 2 5
```

::::



然后将 $x$ 拆为 $A65^4+B65^3+C65^2+D65+E$，其中 $B,C,D,E\leq 64$，$A\leq 56$，直接做混合进制拆分即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n=65;
int p64[13]={1,3,3,3,3,8,8,8,8,8,8,2,5};
int p56[12]={1,3,3,3,3,8,8,8,8,8,2,5};
struct rg{
	int l,r;
};
rg solve56(int x){
	for(int i=0;i<12;i++){
		int sum=0;
		for(int j=i;j<12;j++){
			sum+=p56[j];
			if(sum==x) return {i+1,j+2};
		} 
	}
	return {0,0};
}
rg solve64(int x){
	for(int i=0;i<13;i++){
		int sum=0;
		for(int j=i;j<13;j++){
			sum+=p64[j];
			if(sum==x) return {i+1,j+2};
		} 
	}
	return {0,0};
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cout<<n<<"\n";
	int now=1;
	int coef=1;
	for(int i=1;i<=4;i++){
		int l=now+1,r=now+13;
		cout<<1<<" "<<l<<" "<<p64[0]*coef<<"\n";
		for(int j=l+1;j<=r;j++){
			cout<<j-1<<" "<<j<<" "<<p64[j-l]*coef<<"\n";
		}
		now+=13;
		coef*=65;
	}
	int l=now+1,r=now+12;
	cout<<1<<" "<<l<<" "<<p56[0]*coef<<"\n";
	for(int j=l+1;j<=r;j++){
		cout<<j-1<<" "<<j<<" "<<p56[j-l]*coef<<"\n";
	}
	cout<<endl;
	int q;
	cin>>q;
	while(q--){
		int x;
		cin>>x;
		vector<rg> ans;
		int offset=0;
		for(int i=0;i<4;i++){
			if(x%65){
				rg t=solve64(x%65);
				if(t.l!=1) t.l+=offset;
				t.r+=offset;
				ans.push_back(t);
			}
			x/=65;
			offset+=13;
		}
		if(x%57){
			rg t=solve56(x%57);
			if(t.l!=1) t.l+=offset;
			t.r+=offset;
			ans.push_back(t);
		}
		cout<<ans.size()<<"\n";
		for(auto x:ans){
			cout<<x.l<<" "<<x.r<<"\n";
		}
		cout<<endl;
	}
} 
```
