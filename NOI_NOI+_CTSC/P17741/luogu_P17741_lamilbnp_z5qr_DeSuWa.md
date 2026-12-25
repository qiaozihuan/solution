鲜花：

这是我这场比赛唯一的贡献 /ll。不要骂我菜。

这期是李超专场。
___

题意不再赘述。

这应该是一个 dp 啊。设 $dp_i$ 表示考虑前 $i$ 个点被完全覆盖需要的最小代价，则答案为 $dp_n$，边界为 $dp_0=0$。

考虑转移。朴素的转移可以很快得到：

$$\displaystyle
dp_i=\min_{1 \le j \le i} \{(x_i-x_j+k)\max_{j \le k \le i} y_k+dp_{j-1} \}
$$

即枚举 $j$ 表示 $[j,i]$ 分一段，用一个矩形覆盖。

这个东西好像不能直接用数据结构之类的优化啊。先优化一下这个后缀 $\max$，可以用单调栈维护，推入 $i$ 之前把 $\le k$ 的位置给弹出掉。

对于单调栈自底而上的每个位置 $1 \le p \le top$，$(stk_{p-1},stk_p]$ 在作为转移的 $j$ 时的 $\max y_k$ 就是 $y_{stk_p}$（默认 $stk_0=0$），也就是说这一段的转移系数是相等的，令其为 $w_p$，则原式变为：

$$\displaystyle
dp_i=\min_{1 \le j \le i} \{(x_i-x_j+k)w_p +dp_{j-1} \}
$$

接下来对于每个 $p$ 单独考虑 $(stk_{p-1},stk_p]$ 的转移。由于固定了 $p$，我们可以把 $(x_i+k)w$ 视为定值提到 $\min$ 的外面，然后考虑 $-x_j w_p+dp_{j-1}$ 的计算。这个式子就是斜率为 $-x_j$，截距为 $dp_{j-1}$ 的直线，对于 $(stk_{p-1},stk_p]$ 我们维护一棵李超线段树就可以快速求出 $W_p=\min \{-x_j w_p+dp_{j-1}\}$。那么这一段区间的转移式的最小值就是 $(x_i+k)w_p+W_p$。

现在的转移式就是：

$$\displaystyle
dp_i=\min_{1 \le p \le top} \{(x_i+k)w_p+W_p\}
$$

现在考虑栈中所有位置的 $(x_i+k)w_p+W_p$ 怎么快速算，你发现这个东西也可以视作斜率为 $w_p$，截距为 $W_p$ 的直线，于是可以再用李超维护。

但单调栈会弹出啊。

把这个维护答案的李超可持久化！

那你怎么维护 $(stk_{top-1},stk_{top}]$ 中所有的 $W_p$ 呢？

比方说最开始只有 $[i,i]$ 的直线，于是新建一棵李超维护。然后开始弹出单调栈栈顶，现在要弹出 $stk_{top}$，那么原本 $(stk_{top-1},stk_{top}]$ 的直线会和 $[i,i]$ 在最终的单调栈的位置中一起考虑，而 $(stk_{top-1},stk_{top}]$ 这一段已经有一个李超在维护 $W_p$ 了。然而这个李超维护的直线的斜率和截距并不会因为单调栈的弹出而发生改变，那你就把这个李超和原本维护 $[i,i]$ 的李超合并不就行了？

于是在弹出过程中把原本栈顶维护的李超和当前的李超做线段树合并，弹出完毕后把它放在栈顶的位置就行了。

当然用于求最终答案的可持久化李超也要用最终栈顶的上一个位置作为副本建立结点。查询在可持久化李超中查 $x_i+k$ 的这个位置，就是 $dp_i$ 的值。

赛时没有考虑这个做法的时间复杂度，接下来分析一下。（不想看可以翻到下面看代码）

设 $V$ 为值域。

按照朴素的线段树合并过程，只有两棵线段树的对应结点都存在才会进行合并。考虑合并的过程，设两个结点分别为 $x,y$，当它们都不为空时，我们将 $y$ 的直线插入 $x$，此时会有两种情况：

1. 其中一条直线不优，但可以下放到左儿子或右儿子。
2. 其中一条直线不优，并且被淘汰。

考虑李超线段树维护直线时，一条直线实际只会控制一个线段树上的结点，那么这条直线要么一直被下放，要么被淘汰。下放次数至多是树高，即 $O(\log V)$ 次，根据势能分析，合并时插入线段的总复杂度是 $O(n \log V)$。

而每次合并递归到当前结点时，要么 $x,y$ 至少有一个为空，要么两个都不为空。前一种就是直接返回，后一种的每次访问都可以对应一个插入直线的操作，所以合并递归访问结点的时间复杂度也是 $O(n \log V)$。

细节方面，注意一下每棵树分别对应插入哪些直线，以及查询答案时访问的是 $x_i+k$，值域要开大，就可以了。

代码：

::::success[code]
由于可持久化的李超是直接复制粘贴和小改动的，所以有重复的东西。

```cpp
#include<bits/stdc++.h>
using namespace std;

using ll=long long;
const int N=4e5+5;
const long long inf=0x3f3f3f3f3f3f3f3f;

namespace SGT{//用于维护栈中区间的李超，可持久化
	ll k[N],b[N]={inf};
	int tot,cnt;
	int ls[N*25],rs[N*25],v[N*25];

	inline void add(ll _k,ll _b){
		cnt++;
		k[cnt]=_k;
		b[cnt]=_b;
	}

	inline ll calc(int id,int x){return k[id]*x+b[id];}

	inline void modify(int id,int &x,int l=-2e6,int r=2e6){
		if(!x)x=++tot;
		if(l==r){
			if(calc(id,l)<calc(v[x],l))v[x]=id;
			return;
		}
		const int mid=(l&r)+((l^r)>>1);
		if(calc(id,mid)<calc(v[x],mid))swap(id,v[x]);
		if(calc(id,l)<calc(v[x],l))modify(id,ls[x],l,mid);
		if(calc(id,r)<calc(v[x],r))modify(id,rs[x],mid+1,r);
	}

	inline ll query(int id,int x,int l=-2e6,int r=2e6){
		if(!x)return inf;
		if(l==r)return calc(v[x],id);
		const int mid=(l&r)+((l^r)>>1);
		if(id<=mid)return min(calc(v[x],id),query(id,ls[x],l,mid));
		else return min(calc(v[x],id),query(id,rs[x],mid+1,r));
	}

	inline int merge(int x,int y,int l=-2e6,int r=2e6){
		if(!x||!y)return x+y;
		modify(v[y],x,l,r);
		if(l==r)return;
		const int mid=(l&r)+((l^r)>>1);
		ls[x]=merge(ls[x],ls[y],l,mid);
		rs[x]=merge(rs[x],rs[y],mid+1,r);
		return x;
	}
}

namespace ansSGT{//用于维护答案的李超
	ll k[N],b[N]={inf};
	int tot,cnt;
	int ls[N*25],rs[N*25],v[N*25];

	inline void add(ll _k,ll _b){
		cnt++;
		k[cnt]=_k;
		b[cnt]=_b;
	}

	inline ll calc(int id,int x){return k[id]*x+b[id];}

	inline void modify(int id,int &x,int y,int l=-2e6,int r=2e6){
		x=++tot;
		v[x]=v[y];
		ls[x]=ls[y];
		rs[x]=rs[y];
		if(l==r){
			if(calc(id,l)<calc(v[x],l))v[x]=id;
			return;
		}
		const int mid=(l&r)+((l^r)>>1);
		if(calc(id,mid)<calc(v[x],mid))swap(id,v[x]);
		if(calc(id,l)<calc(v[x],l))modify(id,ls[x],ls[y],l,mid);
		if(calc(id,r)<calc(v[x],r))modify(id,rs[x],rs[y],mid+1,r);
	}

	inline ll query(int id,int x,int l=-2e6,int r=2e6){
		if(!x)return inf;
		if(l==r)return calc(v[x],id);
		const int mid=(l&r)+((l^r)>>1);
		if(id<=mid)return min(calc(v[x],id),query(id,ls[x],l,mid));
		else return min(calc(v[x],id),query(id,rs[x],mid+1,r));
	}
}

int n,k;
int x[N],y[N];

int stk[N],rt[N],Rt[N],top;//rt 表示栈中区间对应的李超的根节点，Rt 表示维护答案的可持久化的李超的根节点
ll dp[N];

int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin>>n>>k;
	for(int i=1;i<=n;i++)
		cin>>x[i]>>y[i];
	for(int i=1;i<=n;i++){
		int newrt=0;
		SGT::add(-x[i],dp[i-1]);
		SGT::modify(i,newrt);
		while(top&&y[stk[top]]<=y[i]){
			newrt=SGT::merge(newrt,rt[top]);
			top--;
		}
		top++;
		stk[top]=i;
		rt[top]=newrt;
		ll W=SGT::query(y[i],rt[top]);
		ansSGT::add(y[i],W);
		// cout<<W<<' ';
		ansSGT::modify(i,Rt[top],Rt[top-1]);
		dp[i]=ansSGT::query(x[i]+k,Rt[top]);
		// cout<<dp[i]<<'\n';
	}
	cout<<dp[n];
	return 0;
}
```
::::
