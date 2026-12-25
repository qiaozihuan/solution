首先看到这道题，他只有连通这一个要求，那就可以想到并查集，并查集又是怎么判断连通的呢，那就是代表元相同对吧，所以我们把每个点的代表元存下来。若两个点在所有图中的代表元均相同，那么他们就是可以组成满足要求数对。

在并查集中，两个集合并起来，我们要改点的代表元，此时我们启发式合并，改小的那个集合的代表元，这便是达到了我们的要求。但是该如何快速判断呢，我们发现每次修改一个点，只会改他一个图中的代表元，此时便能用字符串哈希的方法快速单点修改哈希值，两个点分别对他们的所有图中的代表元哈希的值相同，我们便能认为他们在所有图中连通，然后用哈希表判断即可。


```cpp
#include <bits/stdc++.h>
using namespace std;
unordered_map<unsigned long long,int> ma;
long long ans=0,f[205][6005],siz[205][6005];
unsigned long long Hash[1919810];
vector<int> g[205][6005];
unsigned long long sum[1919810],base=1299709;
int find(int id,int x){
	if(f[id][x]==x){
		return x;
	}
	return find(id,f[id][x]);
}
void merge(int x,int y,int z){
	x=find(z,x);
	y=find(z,y);
	if(x==y){
		return;
	}
	if(siz[z][x]<siz[z][y]){
		swap(x,y);
	}
	for(int id:g[z][y]){
		ans-=ma[Hash[id]]*2-1;
		ma[Hash[id]]--;
		Hash[id]-=sum[z-1]*f[z][id];
		Hash[id]+=sum[z-1]*x;
		ma[Hash[id]]++;
		ans+=ma[Hash[id]]*2-1;
		f[z][id]=x;
		g[z][x].push_back(id);
	}
	siz[z][x]+=siz[z][y];
	siz[z][y]=0;
	g[z][y].clear();
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	int d,n,m;
	cin>>d>>n>>m;
	sum[0]=1;
	for(int i=1;i<=300;i++){
		sum[i]=sum[i-1]*base;
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=d;j++){
			Hash[i]+=sum[j-1]*i;
			f[j][i]=i;
			siz[j][i]=1;
			g[j][i].push_back(i);
		}
		ma[Hash[i]]++;
		ans++;
	}
	for(int i=1;i<=m;i++){
		int a,b,k;
		cin>>a>>b>>k;
		merge(a,b,k);
		cout<<ans<<"\n";
	}
	return 0;
} 
```
