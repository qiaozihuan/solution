[题目传送门](https://www.luogu.com.cn/problem/P3294)

------------
## 思路
观察题目，显然有这么一个贪心思路：
> 对于任何单词 $s_i$，优先将其所有后缀单词填入表格。

所以第一步就出来了：找到每个单词 $s_i$ 的所有后缀单词。  
怎么找？[**Trie**](https://oi-wiki.org/string/trie/)。

**Trie** 可以查找一个字符串的前缀，所以，将题目中的所有单词倒序，所有后缀单词就变成了前缀单词。

然后，我们可以建一棵树 $V$，每个节点 $u$ 对应一个单词 $s_u$，每个节点的父节点代表**整个单词表中此单词的长度最长的前缀单词**。（这里的前缀不包括自身，“单词”指倒序处理后的单词。）

上面父节点的定义很长，稍微断一下句：
> 整个单词表中 / 此单词的 / 长度最长的前缀单词。

而那些单词表内没有前缀单词的单词，则将父节点设为节点 $0$。

## 建树 $V$
建树 $V$ 的操作不难，首先将单词按长度由小到大排序，依次插入字典树，过程中顺便找到最长前缀即可。

## 贪心
建树完成后，发现 $V$ 有两个性质：
1. 对于以任何节点 $u$ 为根节点的子树中的任意一个节点 $v$，$s_u$ 为 $s_v$ 的前缀。

2. 对于任意两个不在同一链上的两个节点 $u$、$v$，$s_u$ 不为 $s_v$ 的前缀，$s_v$ 也不为 $s_u$ 的前缀。

回顾贪心思路：**对于任何单词 $s_i$，优先将其所有后缀（倒序处理后为前缀）单词填入表格。**

所以，对于任意一个单词 $s_u$，应先将 $u$ 节点的所有祖先对应的单词放入。

于是我们会惊奇地发现：这不就是对树 $V$ 进行 dfs 吗？  
想到这里，第二步也就出来了：对树 $V$ 进行 dfs，搜索的顺序就是放入单词的顺序。

## dfs
问题来了，如果一个节点 $u$ 有多个子节点，应该先遍历哪个子节点？

因为题目中说：
> 当它的所有后缀都被填入表内的情况下，如果 $1,\dots,x-1$ 的位置上存在是它后缀的单词，所有是它后缀的单词中，序号最大为 $y$，那么你只要吃 $x-y$ 颗泡椒就能把它记住。

再次贪心，对于任意一个倒序后的单词，它的前缀单词离它越近越好；而每放入一个单词，则先放入所有以它为前缀的单词。

而离一个单词最近的前缀单词是它对应树节点的父亲节点，所以贪心思路变为**对于任意一个倒序后的单词，它的父亲单词离它越近越好**。

所以对于有多个子节点的节点，这些子节点离它的距离和应该尽量小。

先说结论：**优先遍历子树大小更小的子节点**。

稍微抽象一点，把放入 $k$ 子节点看作有 $k$ 个人排队打水，每个子节点的大小是每个人打水的时间，要求距离和最小就是要求所有人的总等待时间最小。

就这样，这个问题就被我们转化为了 [P1223 排队接水](https://www.luogu.com.cn/problem/P1223)。（说实话，上面这个思路是很绕的。）

最后，求出结果即可。

## AC 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e5;
int T,n,q,pt,fa[N+5],siz[N+5];
long long ans;
string s[N+5];
string st[N+5];
vector<int>v[N+5];
bool cmp_s(string p,string q){
	return p.size()<q.size();
}
bool cmp_v(int p,int q){
	return siz[p]<siz[q];
}
struct tree{
	int h[26];
	int mark;//mark表示以这个点结尾有一个编号为mark的单词 
}Tree[510005];
void Init(int id){
	Tree[id].mark=0;
	for(int i=0;i<26;i++){
		Tree[id].h[i]=0;
	}
}
void Insert(string t,int ID){
	int siz=t.size();
	int rt=0,id;
	for(int i=0;i<siz;i++){
		id=t[i]-'a';
		if(Tree[rt].h[id]){
			rt=Tree[rt].h[id];
			if(Tree[rt].mark){
				fa[ID]=Tree[rt].mark;
			}
		}
		else{
			Tree[rt].h[id]=++pt;
			rt=pt;
		}
	}
	Tree[rt].mark=ID;
	v[fa[ID]].push_back(ID);//建树 
}
void dfs(int rt){//dfs找子树大小 
	siz[rt]=1;
	for(int i=0;i<v[rt].size();i++){
		dfs(v[rt][i]);
		siz[rt]+=siz[v[rt][i]];
	}
}
void dfs2(int rt){//dfs求答案 
	if(v[rt].size()==0)return;
	sort(v[rt].begin(),v[rt].end(),cmp_v);
	long long add=1ll;
	for(int i=0;i<v[rt].size();i++){
		dfs2(v[rt][i]);
		ans+=add;
		add+=siz[v[rt][i]]*1ll;
	}
}
int main(){
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>st[i];
		for(int j=st[i].size()-1;j>=0;j--){//倒序处理 
			s[i]+=st[i][j];
		}
	}
//	for(int i=1;i<=n;i++){
//		cout<<s[i]<<"\n";
//	}
	sort(s+1,s+n+1,cmp_s); 
	for(int i=1;i<=n;i++){
		Insert(s[i],i);
	}
	dfs(0);
	dfs2(0);
	cout<<ans;
	return 0;
}

```
