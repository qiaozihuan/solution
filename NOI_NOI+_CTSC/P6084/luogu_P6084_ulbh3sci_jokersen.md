分两部分来做：求出无向树的简化树的判断无根树同构。

对于第一部分，可以先任意钦定一个点为根，用一个函数 $\operatorname{top}(x)$ 表示 $x$ 子树内离它最近的一个真结点。

遍历整棵树，对于所有简化树的连边，在真结点处考虑。

对于真结点 $x$，遍历它的所有儿子 $p\in son_x$，连边 $x\lrarr \operatorname{top}(p)$。

对于假结点 $x$，它只有一个儿子。$\operatorname{top}(x)=\operatorname{top}(son_x)$，无需连边。

但会发现 $x$ 为假结点是只有一个儿子的判断是不完全对的，当 $x$ 为根结点的话会有问题。

解决方法有二：

- 先遍历一遍树找到一个真结点作为根。
- 在处理过程中特判根节点为假结点的情况。

代码用的是后一种方法。

---

判断无根树同构可以求出重心（注意可能有 $2$ 个），将重心作为根节点转为有根树同构。

判断有根树同构使用的是树哈希。具体地，定义点 $x$ 的子树的哈希值为 $h(x)$：

$$
h(x)=\sum_{p\in son_x} f(h(p))+C
$$

其中 $f(x)$ 是一个随机函数，可以理解为返回一个随机数但传入相同的 $x$ 时返回值相同。

这种树哈希的优点是好写且支持换根。

```cpp
#include<bits/stdc++.h>
#define N 500005
#define Pr pair<T,T>
#define T unsigned long long
using namespace std;
vector<int>rt,ans,s[N],G[N];
constexpr T A=1e9+7,B=1e9+9;
map<pair<Pr,Pr>,int>mp;int n,m,mn;
void add(vector<int>*a,int x,int y){
	a[x].emplace_back(y),a[y].emplace_back(x);
}T f(T x){return x^=20120412,x^=x<<17,x^=x>>9,x^=x<<23;}
int init(int x=1,int fa=0){
	if(s[x].size()==2)
		if(fa) return init(s[x][0]^fa?s[x][0]:s[x][1],x);
		else return add(G,init(s[x][0],x),init(s[x][1],x)),0;
	for(auto p:s[x]) if(p^fa) add(G,x,init(p,x));return x;
}
int find(int x,int fa=0){
	int mx=0,siz=1;for(auto p:G[x]) if(p^fa)
	{int t=find(p,x);mx=max(mx,t),siz+=t;}
	if((mx=max(mx,m-siz))<mn) mn=mx,rt={x};
	else if(mx==mn) rt.emplace_back(x);
	return siz;
}
Pr Hash(int x,int fa=0){
	T a=A,b=B;for(auto p:G[x]) if(p^fa)
		{auto [u,v]=Hash(p,x);a+=f(u),b+=f(v);}
	return {a,b};
}
int main(){
	int Task;for(scanf("%d",&Task);Task--;){scanf("%d",&n);
		for(int i=1;i<=n;i++) s[i].clear(),G[i].clear();
		for(int i=1,u,v;i<n;i++) scanf("%d%d",&u,&v),add(s,u,v);
		init(),m=0,mn=INT_MAX;int tmp=0;rt.clear();
		for(int i=1;i<=n;i++) if(!G[i].empty()) tmp=i,m++;
		find(tmp);if(rt.size()^2) rt.emplace_back(0);
		Pr x=Hash(rt[0]),y=Hash(rt[1]);mp[{min(x,y),max(x,y)}]=m;
	}for(auto [_,x]:mp) ans.emplace_back(x);
	printf("%zu\n",ans.size()),sort(ans.begin(),ans.end());
	for(auto p:ans) printf("%d ",p);
	return 0;
}
```
