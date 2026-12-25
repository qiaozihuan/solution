看到这个东西你就会想在 trie 树上贪心。

先 $x$ 减去 $1$ 变为小于等于。

先正常建一颗 trie 树，从高往低位贪心。

考虑你当前在 $u$ 节点，之前的位都是满的，向下分叉考虑的是第 $k$ 位，若 $x$ 本位为 $0$，则你只能往某一侧走。

否则你发现你可以全选左子树，全选右子树或者两边都选一些，你发现你分裂了，于是扩展状态为二元组 $(u,v)$ 表示从这两个子树中选数的最大数量。

与上面类似，如果 $x$ 本位为 $0$ 你的 $u,v$ 要么均走 $0$ 子树，要么均走 $1$ 子树，为 $1$ 则走各自相反的方向（走相同子树已经不满了，直接选即可）。

特别的，你当前位 $2^k<x$，你可以直接选择整个 $u/v$ 子树（之前高位全是 $0$）。

注意到这个过程中 $u$ 一直是唯一对应一个 $v$ 的，任何一边为空都可以直接跑路，故这么扫一遍是 $O(n\log v)$ 的。

你会了 $q=0$，优化是简单的，注意到你修改仅仅影响了 trie 树上 $O(\log v)$ 个点的子树大小，对这些点重新跑即可（即记忆化一下就可以了），时间复杂度 $O((n+q)\log v)$。

洛谷数据非常水。。。

代码：

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
ll t;
ll n,m,k;
ll a[100005];
struct tree
{
	int son[2];
	ll sz;
	ll dp;
	#define ls(id) tr[id].son[0]
	#define rs(id) tr[id].son[1]
}tr[12800005];
bool vis[12800005]; 
ll cot;
void insert(int &id,ll val,ll sz,ll dep)
{
	if(!id)id=++cot;
	vis[id]=0;
	tr[id].sz+=sz;
	if(dep==-1)return;
	if((val>>dep)&1)insert(rs(id),val,sz,dep-1); 
	else insert(ls(id),val,sz,dep-1); 
}
ll get_ans(ll id1,ll id2,ll dep)
{
	if(!id1||!id1||dep==-1)return ((id1==id2)?tr[id1].sz:tr[id1].sz+tr[id2].sz);
	if(vis[id1]&&vis[id2])return tr[id1].dp;
	vis[id1]=vis[id2]=1;tr[id1].dp=0;
	if((k>>dep)&1)
	{
		if(id1==id2)tr[id1].dp=get_ans(ls(id1),rs(id1),dep-1);
		else tr[id1].dp=max(max(tr[id1].sz,tr[id2].sz),get_ans(ls(id1),rs(id2),dep-1)+get_ans(rs(id1),ls(id2),dep-1));
	}
	else
	{
		tr[id1].dp=max(get_ans(ls(id1),ls(id2),dep-1),get_ans(rs(id1),rs(id2),dep-1));
		if((1ll<<dep)<k)tr[id1].dp=max(tr[id1].dp,max(tr[id1].sz,tr[id2].sz));
	}
	return tr[id1].dp;
}
void solve()
{
	for(ll i=1;i<=cot;++i)vis[i]=ls(i)=rs(i)=tr[i].sz=tr[i].dp=0;
	cot=0;
	int rt=0;
	cin>>n>>m>>k;
	if(k==0)
	{
		++m;while(m--)cout<<1<<'\n';
		return;
	}
	--k; 
	for(ll i=1;i<=n;++i)cin>>a[i],insert(rt,a[i],1,59);
	cout<<get_ans(rt,rt,59)<<'\n';
	ll x,val;
	while(m--)cin>>x>>val,insert(rt,a[x],-1,59),insert(rt,a[x]=val,1,59),cout<<get_ans(rt,rt,59)<<'\n';
}
int main()
{
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
//	cin>>t;while(t--)
	solve();
}
```
