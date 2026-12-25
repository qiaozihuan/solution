## 引入

AC 自动机，可以理解为利用 Trie 在多个串上跑 KMP。

首先记住我们要求的是一个文本串 $t$ 中包含了几个模式串 $s_i$、分别包含了多少次等信息。

重点在于构建 fail 指针，令 $f_u$ 表示节点 $u$ 的 fail 指针，则 $f_u$ 指向 $u$ 表示的字符串的最长 border（并不严谨，因为此处指所有模式串中的 border，不过这样便于理解）。

令 $p_u$ 为 $u$ 的父亲，$c$ 为连接 $p_u,u$ 的边。那么类似于 KMP，一直跳 $p_u$ 的 fail 直到跳到一个 $v$ 满足 $v$ 有字符 $c$ 这个儿子，此时 $f_u$ 就是 $v$ 的这个儿子。边界条件是跳到根结点，我们可以认为根结点的 $|\Sigma|$ 个儿子都存在，且它们的 fail 指针都指向根结点。

但是这样复杂度太不优秀了，每次都要重复地跳 fail，所以考虑记忆化。当一个节点 $v$ 没有 $c$ 这个儿子的时候，我们令 $v$ 的边 $c$ 指向 $f_v$ 的儿子 $c$，这样就可以一步到位，直接由 $u$ 跳到 $f_u$。

那 $f_v$ 的儿子 $c$ 如果不存在怎么办呢？这很不好处理，所以要避免。具体地，可以发现 $f_v$ 在 Trie 中的深度一定小于 $v$ 的深度，所以可以通过 bfs 来建 fail，这样就不会出现上述情况了。

匹配文本串是简单的，参照 KMP 的思想，对于文本串的每一个前缀，都匹配一遍，也就是跳一遍 fail，那么显然满足跳到的每一个点都是当前前缀的后缀，都加上就好了。同时，当遇到文本串的某个前缀不在 Trie 中的时候，也需要跳 fail。

构建 fail 指针的时间复杂度是 $O(|\Sigma| \sum |S_i|)$，查询复杂度最坏情况下是 $O(|T| \sum |S_i|)$。

## 优化

显然，这个复杂度在本题是无法接受的，所以要优化这个过程。

注意到我们复杂度的开销主要是在每个节点暴力跳 fail 导致的，所以考虑优化这里。

可以发现，如果把所有 fail 指针拿出来，会组成一棵仅由 fail 指针构成的树，满足每个节点 $u$ 的父亲是 $f_u$。考虑 $f_u$ 在 Trie 中的深度（即该点表示的字符串的长度）一定小于 $u$ 的深度，即可证明。

所以在匹配文本串的时候，就不用每个位置暴力跳一遍 fail 了，只需要打个标记，最后每个节点的出现次数就是这个节点的子树和，这个直接用拓扑排序或者 dfs 求就好了。

这样，查询复杂度就被优化到了 $O(|T| + \sum |S_i|)$。

## 代码

```cpp
int n,ans[N];
string s[N],t;

struct __ACAM
{
	static const int L=2e5+5;
	
	struct node
	{
		signed son[26],fail,deg; bool cnt;
		node():son{},fail(0),deg(0),cnt(0){}
		il void clear(){memset(son,0,sizeof(son)),fail=deg=cnt=0;}
	} v[L];
	int tot=1; bool isbuild=0;
	int id[N];
	
	__ACAM():tot(1),isbuild(0),id{}{}
	il void clear(){rep(i,1,tot) v[i].clear(); memset(id,0,sizeof(id)),tot=1,isbuild=0;}
	
	il void ins(string s,int x)
	{
		int pos=1;
		for(auto c:s)
		{
			v[pos].son[c-'a'] || (v[pos].son[c-'a']=++tot);
			pos=v[pos].son[c-'a'];
		}
		v[pos].cnt=1,id[x]=pos;
	}
	
	il void bui()
	{
		isbuild=1;
		queue <int> q;
		rep(i,0,25) v[1].son[i] ? (q.emplace(v[1].son[i]),v[v[1].son[i]].fail=1,++v[1].deg) : (v[1].son[i]=1);
		int u;
		while(!q.empty())
		{
			u=q.front(),q.pop();
			rep(i,0,25)
			{
				if(v[u].son[i]) v[v[u].son[i]].fail=v[v[u].fail].son[i],++v[v[v[u].fail].son[i]].deg,q.emplace(v[u].son[i]);
				else v[u].son[i]=v[v[u].fail].son[i];
			}
		}
	}
	
	int cnt[L]; signed deg[L];
	
	il void topo()
	{
		queue <int> q;
		rep(i,1,tot) v[i].deg || (q.emplace(i),1);
		int u;
		while(!q.empty())
		{
			u=q.front(),q.pop();
			cnt[v[u].fail]+=cnt[u];
			--deg[v[u].fail] || (q.emplace(v[u].fail),1);
		}
	}
	
	il void sol(string s,int *ans,int n)
	{
		rep(i,1,tot) cnt[i]=0,deg[i]=v[i].deg;
		isbuild || (bui(),1);
		int pos=1;
		for(auto c:s) pos=v[pos].son[c-'a'],++cnt[pos];
		topo();
		rep(i,1,n) ans[i]=cnt[id[i]];
	}
} ac;

il void solve()
{
	read(n); rep(i,1,n) read(s[i]),ac.ins(s[i],i),ans[i]=0;
	
	ac.bui();
	read(t),ac.sol(t,ans,n);
	rep(i,1,n) write(ans[i],'\n');
}
```

华风夏韵，洛水天依！
