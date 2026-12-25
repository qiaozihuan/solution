首先你得学会树哈希，不然就会像我一样在考场上试图发明 qwq。

考虑最朴素的，变成字符串，每次给子树排序，然后用特殊字符分割父子关系，复杂度一个 $\log$，似乎是可以接受的。

但是有更简单的实现方式，考虑给我们带来麻烦的两个信息就是我们要求最好不同子树之间的信息有可交换性，例如 $x+y=y+x$，而且不同层级的信息之间不会因为这个可交换性而受到干扰。

构造一个线性双射函数，即可以对 $x$ 和 $y$ 分别双射过后再加入哈希，这样可以在保证 $x+y=y+x$ 的同时不会产生 $(x-1)+(y+1)=x+y$。另外的，对子树，我们可以每一层双射一次体现父子关系。

总之给我的感觉就是构造足够合理的双射函数，~~然后相信概率和哲学~~。

具体的，双射函数可以这样进行，其中的异或、加法和对奇数的乘法在自然溢出意义下都是有逆操作的。

```cpp
const ull msk = 4876078367843976ull;
ull f(ull x){
	x+=msk;
	x^=x>>23;
	x*=msk|1ull;
	x^=x>>29;
	return x;
}
```

然后我们可以愉快地用一个 `unsigned long long` 表示子树的信息，而且非常好维护。

```cpp
void dfs(int u,int fa){
	dfn[u]=++tot;
	siz[u]=1;
	son[u]=f(col[u]);
	for(auto v:g[u]){
		if(v==fa) continue;
		dfs(v,u);
		siz[u] += siz[v];
		son[u] += f(son[v]);
	}
}
```

-----

接下来就是考虑这个题目的一些性质。首先发现由于对称，所以重心一定在轴上，相对应的我们也就可以把重心当作根节点。

当然，重心不只一个，对于两个重心的，可能是两个重心横过来，即重心 $x$ 和 $y$ 对称，$x$ 的子树和 $y$ 的子树对称，这种情况增加虚拟节点 $z$ 连接 $x$ 和 $y$，再断开 $x$ 和 $y$ 维持树结构即可。

还有可能是竖起来的，但是这种和一个重心无异，不用管（对应的，我们也可以像第一个一样增加虚拟节点，因为是没有影响的）。

然后重心一个的情况，考虑可以有左右对称的若干组，还有正下方和正上方可以有两个没有与其对称的，但是其自身对称的，递归处理即可。

如果明白树哈希怎么写其实这一题并不是很难，但是我太弱了没见过。参考代码如下：

```cpp
#include <bits/stdc++.h>
using namespace std;

const int maxn = 2e4+10;
using ull = unsigned long long;

int col[maxn];
int n;
vector<int> g[maxn];
void addedge(int x,int y,bool flag=true){
	g[x].push_back(y);
	if(flag) g[y].push_back(x);
}

const ull msk = 4876078367843976ull;
ull f(ull x){
	x+=msk;
	x^=x>>23;
	x*=msk|1ull;
	x^=x>>29;
	return x;
}

int dfn[maxn],tot=0;
int siz[maxn];
ull son[maxn];
vector <int> cen;
void findc(int u,int fa){
	siz[u]=1;
	int maxx=0;
	for(auto v:g[u]){
		if(v==fa) continue;
		findc(v,u);
		siz[u]+=siz[v];
		maxx=max(maxx,siz[v]);
	}
	if(maxx <= n/2 && (n-siz[u])<=n/2) cen.push_back(u);
}
void dfs(int u,int fa){
	dfn[u]=++tot;
	siz[u]=1;
	son[u]=f(col[u]);
	for(auto v:g[u]){
		if(v==fa) continue;
		dfs(v,u);
		siz[u] += siz[v];
		son[u] += f(son[v]);
	}
}

bool check(int z,int fa,int limi){
	//cout<<z<<" "<<fa<<" "<<limi<<"\n";
	vector< pair<ull,int> > b;
	vector<ull> c;
	for(auto v:g[z]){
		if(v==fa) continue;
		b.push_back({son[v],v});
	}
	if(b.size()==0) return true;
	if(b.size()==1) return check(b[0].second,z,1);
	sort(b.begin(),b.end());
	for(int i=1;i<b.size();i++){
		if(b[i].first!=b[i-1].first) c.push_back(b[i-1].second);
		else i++;
		if(i==b.size()-1) c.push_back(b[i].second);
	}
	if(c.size() > limi) return false;
	for(auto v:c){
		if(check(v,z,1)==0) return false;
	}
	return true;
}

int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);

	//freopen("_.in","r",stdin);

	int t;
	cin>>t;
	for(int k=1;k<=t;k++){
		cin>>n;
		for(int i=1;i<=n;i++){
			char ch;cin>>ch;
			col[i]=ch-'A'+2;
		}
		for(int i=1;i<n;i++){
			int x,y;cin>>x>>y;
			addedge(x,y);
		}
		findc(1,0);
		
		int z;


		if(cen.size()==2){
			int x=cen[0] , y=cen[1];
			g[x].erase(find(g[x].begin(),g[x].end(),y));
			g[y].erase(find(g[y].begin(),g[y].end(),x));
			//++tot;
			z=n+1;
			addedge(z,x) , addedge(z,y);
		}else z=cen[0];

		dfs(z,0);
		//cout<<z<<"\n";

		if(check(z,0,2)) cout<<"Case #"<<k<<": SYMMETRIC\n";
		else cout<<"Case #"<<k<<": NOT SYMMETRIC\n";

		for(int i=1;i<=n+1;i++) g[i].clear();
		cen.clear();
		tot=0;
	}

	return 0;
}
```

本文使用 ChatGPT 辅助检查错别字并规范 Markdown、LaTeX 排版。
