## 前言

随机跳题立大功。

高质量换根 dp 及树哈希练手题。

## 思路

首先应该考虑钦定一个根，然后利用树形 dp 维护每一个子树的轴对称情况。

如何转移？发现对于某个节点，取出所有以它儿子为代表的子树，只有两种情况，要么两个相同的互相配对，要么留下一个本身就是轴对称的子树放在对称轴上。前者可以直接树哈希，后者随便记录一下就做完了。

当然还有种很阴的情况就是对称轴上没有点，而是在一条边上，这个是简单的，判掉即可。

然后我们就获得了 7 分。

要是原数据范围不得直接过了...

先贴个部分分代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define ul unsigned long long
const int N=1e4+10;
vector<int> h[N];
int n,c[N],can,is[N];
ul f[N];
map<ul,vector<int>> e;
ul F(ul x){
	x^=x<<13;
	x^=x>>7;
	x^=x<<17;
	return x;
}
void dfs(int u,int fa){
	f[u]=F(F(c[u]));
	is[u]=1;
	for(int v:h[u]){
		if(v==fa)continue;
		dfs(v,u);
		f[u]+=F(f[v]);
	}
	e.clear();
	for(int v:h[u]){
		if(v==fa)continue;
		e[f[v]].push_back(v);
	}
	int fl=0;
	for(auto &[x,r]:e){
		if(!(r.size()&1))continue;
		if(fl){
			is[u]=0;
			return;
		}
		for(int v:r){
			if(is[v]==1){
				fl=1;
				break;
			}
		}
		if(!fl){
			is[u]=0;
			return;
		}
	}
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	int T;
	cin>>T;
	for(int t=1;t<=T;t++){
		can=0;
		for(int i=1;i<=n;i++){
			h[i].clear();
		}
		cin>>n;
		for(int i=1;i<=n;i++){
			char x;
			cin>>x;
			c[i]=x-'A'+1;
		}
		for(int i=1;i<n;i++){
			int u,v;
			cin>>u>>v;
			h[u].push_back(v);
			h[v].push_back(u);
		}
		int fl=0;
		for(int i=1;i<=n;i++){
			dfs(i,0);
			if(is[i]){
				cout<<"Case #"<<t<<": SYMMETRIC\n";
				fl=1;
				break;
			}
		}
		for(int u=1;u<=n;u++){
			if(fl)break;
			for(int v:h[u]){
				dfs(u,v);
				int f1=f[u];
				dfs(v,u);
				int f2=f[v];
				if(f1==f2){
					cout<<"Case #"<<t<<": SYMMETRIC\n";
					fl=1;
					break;	
				}
			}
		}
		if(!fl){
			cout<<"Case #"<<t<<": NOT SYMMETRIC\n";
		}
	}
	return 0;
}
```

然后显然就是要做换根 dp 了，如果你选择了合适的树哈希，换根是简单的，关键在于第二种情况。

可以看到，上面的代码中使用了 map 记录每个节点的子节点子树情况，思考一下会发现这个东西非常不适合做换根。不过我稍微感受了一下，如果额外记录好多东西也是可以爆做的，注意不要让复杂度退化。

那一坨东西狗都不写，必须得上技巧了。考虑到适合换根的东西应该是要支持快速加删的，所以 map 不好做是因为检查是否轴对称是需要遍历整个 map 的。

主播主播，还有什么简单又好写的方法吗？

有的有的。

看到两两配对的时候，本能想到异或。诶那就很好做了，我们设定一个检查值 $ck$，将儿子子树的哈希值异或起来，最后假如没有剩余或者只剩了一个轴对称的儿子子树那就是合法的。

接下来可以直接记录哈希值和检查值以及轴对称情况，换根是容易的。

当然你也可以学习我魔改一下树哈希，将轴对称情况的记录也塞在哈希值里，具体实现如下。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define ul unsigned long long
const int N=1e4+10;
vector<int> h[N];
int n,c[N],can,is[N],t;
ul f[N],ck[N];
map<ul,int> e[N];
ul F(ul x){
	x^=x<<13;
	x^=x>>7;
	x^=x<<17;
	return x;
}
void check(int u){
	if(!ck[u]||(ck[u]&1)&&(e[u].find(ck[u])!=e[u].end())&&(e[u][ck[u]])){
		is[u]=1;
		f[u]|=1;
	}else{
		is[u]=0;
		f[u]>>=1;
		f[u]<<=1;
	}
}
void dfs(int u,int fa){
	f[u]=F(F(c[u]))<<1;
	ck[u]=0;
	e[u].clear();
	for(int v:h[u]){
		if(v==fa)continue;
		dfs(v,u);
		f[u]+=F(f[v])<<1;
		ck[u]^=f[v];
		e[u][f[v]]++;
	}
	check(u);
}
void out(){
	cout<<"Case #"<<t<<": SYMMETRIC\n";
	can=1;
}
void link(int u,int v){
	e[u][f[v]]++;
	ck[u]^=f[v];
	f[u]+=F(f[v])<<1;
	check(u);
}
void cut(int u,int v){
	e[u][f[v]]--;
	ck[u]^=f[v];
	f[u]-=F(f[v])<<1;
	check(u);
}
void dp(int u,int fa){
	if(can)return;
	if(is[u]){
		out();
		return;
	}
	for(int v:h[u]){
		if(v==fa)continue;
		if(can)return;
		cut(u,v);
		if(f[v]==f[u]){
			out();
			return;
		}
		link(v,u);
		dp(v,u);
		cut(v,u);
		link(u,v);
	}
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	int T;
	cin>>T;
	for(t=1;t<=T;t++){
		can=0;
		for(int i=1;i<=n;i++){
			h[i].clear();
		}
		cin>>n;
		for(int i=1;i<=n;i++){
			char x;
			cin>>x;
			c[i]=x-'A'+1;
		}
		for(int i=1;i<n;i++){
			int u,v;
			cin>>u>>v;
			h[u].push_back(v);
			h[v].push_back(u);
		}
		dfs(1,0);
		dp(1,0);
		if(!can){
			cout<<"Case #"<<t<<": NOT SYMMETRIC\n";
		}
	}
	return 0;
}
```
