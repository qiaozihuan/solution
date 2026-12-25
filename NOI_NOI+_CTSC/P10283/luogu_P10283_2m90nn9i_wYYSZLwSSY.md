好题，妙题。

因为我很菜，所以题解可能有点啰嗦。
## 题解
给定字符串是最终字符串的前缀，而且判定条件与前缀有关，所以考虑放到 trie 树上。

考虑怎样的 trie 树是符合条件的，显然，需要 trie 树没有不再叶子上的串的结尾，而且一个叶子上只能有一个串的结尾。

加字符的操作其实就是就是把串的结尾向下“推”，“推”到一个空的叶子结点（也就是说之前没有串在这里），需要的步数是深度之差。

关键在于新建空的叶子节点，具体有两种方法：

- 将一个叶子分成两个（把它的两个儿子建出来），一个存放这个叶子上的串结尾，另一个形成空的叶子。
- 将一个仅有一个儿子的节点的“空位”变成一个空的叶子。

这两个方法构建出叶子后填数的操作数为：叶子深度+$1$-结尾节点深度+$1$ 和 叶子深度+$1$-结尾深度。

具体应该怎么做呢？考虑先解决层数深的。因为串的结尾不能被“推”上去。

最先解决的是叶子节点，叶子节点首先会用第一种方法创造一个深度为叶子深度+$1$ 的空叶子（假设这个叶子已经填上东西）。这个位置被填之后会形成两个叶子（一个是新添入的，一个是原来叶子节点被“推”下去的），这两个叶子也成为候选。可以把它们扔到优先队列里面。不断这样填，然后填完原来在这个叶子上的所有东西。

之后处理它的父亲，它的父亲会继承它候选位置组成的优先队列，假设父亲有一个空位，就可以放进优先队列里面。当这个空位拿出来的时候，它会产生一个空叶子，把这个空叶子用上面的方法放进优先队列里面。如果取出的是叶子，就按之前说过的方法。

具体地看代码吧：

## 代码
```cpp
#include<bits/stdc++.h>
#include<ext/pb_ds/priority_queue.hpp>
#define int long long 
using namespace std;
int n,a[1000006];
int pos[1000006][2],rt,cnt;
int ans,deep[1000006];
string s;
void add(string s){
	int len=s.size(),tp=rt;
	for(int i=0;i<len;++i){
		if(pos[tp][s[i]-'0'])tp=pos[tp][s[i]-'0'];
		else{
			pos[tp][s[i]-'0']=++cnt;
			tp=cnt;
		}
	}
	++a[tp];
	return ;
}
__gnu_pbds::priority_queue<pair<int,bool>,greater<pair<int,bool> > >dl[1000006];//pair 中的 int 表示空位的深度，bool 表示产生空位的是一个叶子还是一个只有一个儿子的节点，1 表示是叶子。
void dfs(int x,int fa){
	deep[x]=deep[fa]+1;
	if(pos[x][1] or pos[x][0])for(int i:{0,1}){
		if(pos[x][i]){
			dfs(pos[x][i],x);
			dl[x].join(dl[pos[x][i]]);
		}else dl[x].push({deep[x]+1,0});//deep[x] 有空位
	}else {
		--a[x];
		dl[x].push({deep[x]+2,1});//空位的深度是 deep[x]+1，但是还要动用一步来把原来在叶子上的结尾“推”下去，方便排序写成 deep[x]+2
	}
	for(int i=1;i<=a[x];++i){
		auto tp=dl[x].top();dl[x].pop();
		ans+=tp.first-deep[x];
		++tp.first;
		if(!tp.second)++tp.first,tp.second=1;//空位从单儿子变成叶子
		else dl[x].push(tp);//叶子要产生两个空位，所以要再写一个
		dl[x].push(tp);
	}
	return ;
}
signed main(){
	cin.tie(0)->sync_with_stdio(0);
// 	freopen("1.in","r",stdin);
	cin>>n;
	for(int i=1;i<=n;++i){
		cin>>s;
		add(s);
	}
	dfs(rt,0);
	cout<<ans<<'\n';
	return 0;
}
```
