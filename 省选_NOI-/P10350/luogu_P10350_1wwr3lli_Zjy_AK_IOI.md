## [题目传送门](https://www.luogu.com.cn/problem/P10350)
## 题意
没什么好说的，自己看题吧。
## 思路
题面中有一句话：可以确定的是，电脑被送到了目前还没有电脑的居民手中。

所以根据推理显然若这几个居民成为了环（假设每个 $+ \space a_i \space b_i$ 是在 $a_i$ 到 $b_i$ 建无向边）那么环上所有居民都将有 $1$ 台电脑。

那么电脑坏了的操作该怎么写呢？显然是要把边删掉的。

所以考虑使用并查集。
## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n,q,fa[1300001],id[1300001],sz[1300001],l,ans[1300001];
int find(int x){
	if(fa[x]==x) return x;
	return fa[x]=find(fa[x]);
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin>>n>>q;
	l=n;
	for(int i=1;i<=n+q;i++) fa[i]=i;
	for(int i=1;i<=n;i++) id[i]=i,sz[i]=1;
	while(q--){
		char op;
		int x,y;
		cin>>op>>x;
		if(op=='?'){
			x=id[x];
			int fx=find(x);
			if(sz[fx]==1) cout<<ans[fx];
			else{
				if(ans[fx]) cout<<1;
				else cout<<'?';
			}
		}
		if(op=='+'){
			cin>>y;
			x=id[x],y=id[y];
			int fx=find(x),fy=find(y);
			if(fx==fy) ans[fx]=1;
			else sz[fx]+=sz[fy],ans[fx]|=ans[fy],fa[fy]=fx;
		}
		if(op=='-'){
			int fx=find(id[x]);
			l++;
			sz[fx]--,id[x]=l,sz[l]++;
		}
	}
}

```
