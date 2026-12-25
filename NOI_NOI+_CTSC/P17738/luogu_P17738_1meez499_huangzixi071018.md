# 做法：

本题首先要明确怎么样是可以拼出来的，假设当前从 $0$ 到 $ans$ 都可以拼出来，那么所有在 $0$ 到 $ans+1$ 之间的数的和到 $0$ 之间的数全部都可以拼出来。这很好证明。

所以我们计算的时候就可以不断往下扩展。扩展的次数不会特别多，最多只有 $\log$ 级别。

现在，我们需要考虑如何维护 $l$ 到 $r$ 之间的数小于等于 $x$ 的数的和。没有修改的话可以考虑主席树，但是本题需要树套树。用一种最好写的树状数组套树状数组的写法。

因为空间存不下，我们只需要保留有用的节点就可以了，提前预处理一下。

# 代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=2e5+5,up=2e5;
int a[N],n;
vector<int>e[N],g[N];
vector<ll>tree[N];
struct node{
	int o,x,y;
}b[N];
int lowbit(int x){
	return x&(-x);
}
void update(int x,int y,int o){
	for(int i=x;i<=n;i+=lowbit(i)){
		int p=lower_bound(g[i].begin(),g[i].end(),y)-g[i].begin()+1;
		for(int j=p;j<=g[i].size();j+=lowbit(j)){
			tree[i][j]+=y*o;
		}
	}
}
ll query(int x,int y){
	ll res=0;
	for(int i=x;i>=1;i-=lowbit(i)){
		int p=upper_bound(g[i].begin(),g[i].end(),y)-g[i].begin();
		for(int j=p;j>=1;j-=lowbit(j)){
			res+=tree[i][j];
		}
	}
	return res;
}
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	int q;
	cin>>n>>q;
	for(int i=1;i<=n;i++){
		cin>>a[i];
		e[i].push_back(a[i]);
	}
	for(int i=1;i<=q;i++){
		cin>>b[i].o>>b[i].x>>b[i].y;
		if(b[i].o==1){
			e[b[i].x].push_back(b[i].y);
		}
	}
	for(int i=1;i<=n;i++){
		for(int j=i;j<=n;j+=lowbit(j)){
			for(int x:e[i]){
				g[j].push_back(x);
			}
		}
	}
	for(int i=1;i<=n;i++){
		sort(g[i].begin(),g[i].end());
		g[i].erase(unique(g[i].begin(),g[i].end()),g[i].end());
		tree[i].resize(g[i].size()+1);
	}
	for(int i=1;i<=n;i++){
		update(i,a[i],1);
	}
	for(int i=1;i<=q;i++){
		int o=b[i].o,x=b[i].x,y=b[i].y;
		if(o==1){
			update(x,a[x],-1);
			a[x]=y;
			update(x,a[x],1);
		}else{
			ll ans=0;
			while(1){
				ll c;
				if(ans+1>up){
					c=query(y,up)-query(x-1,up);
				}else{
					c=query(y,ans+1)-query(x-1,ans+1);
				}
				if(c==ans)break;
				ans=c;
			}
			ans++;
			cout<<ans<<"\n";
		}
	}
	return 0;
}
```
