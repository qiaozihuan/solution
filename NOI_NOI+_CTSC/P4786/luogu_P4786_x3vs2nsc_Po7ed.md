其他题解大部分使用了两遍贪心 + 推式子，这里提供一个一遍贪心的方法。

首先是题意转化，将 `C` 看成 $1$，`T` 看成 $-1$，则可将原串转化为一个 $\pm 1$ 序列 $a$，我们先只考虑查询一整个串的情况，题面要求即为每个前缀和、后缀和非负。

这里定义前后缀和：$pre_i=\sum_{j=1}^{i}a_j\;(1\le i\le n),\,suf_i=\sum_{j=i+1}^{n}a_j\;(0\le i<n)$。注意后缀和定义与一般情况不同。

可以发现，删掉 $1$ 不会增加前后缀和，必然不优，因此只考虑删掉 $-1$ 的情况。删掉一个 $a_k=-1$ 时，将 $a_k\gets 0$，考虑该操作对前后缀和的贡献。不难发现是 $pre_i\gets pre_i+1\;(k\le i\le n),\,suf_i\gets suf_i+1\;(0\le i<k)$。

因为 $pre,suf$ 的最小值都需要消掉，不妨大胆猜测答案为 $-\min_i pre_i-\min_i suf_i$。但显然这是错误的，因为当 $\argmin_isuf_i<\argmin_ipre_i$ 时，可能存在一个中间的位置使得可以同时消到两个最小值。

那就再加上限制，再次大胆猜测答案为 $-\min_{i\le j}\{pre_i+suf_j\}$。显然它是答案的一个下界，因为想要消完必须消掉 $pre_i,suf_j$，而它们无法同时消。

尝试证明它是答案的上界，也就是说存在一个方案使得该方案消除 $-\min_{i\le j}\{pre_i+suf_j\}$ 次，并可以消除所有 $pre,suf$。

:::info[证明]{open}

这里只证 $pre$，对于 $i\le k\le j$，显然有 $pre_k\ge pre_i$，反之不满足最小值的条件。因此消 $pre_i$ 时会同时消掉 $pre_k$。

对于 $k<i$，仍然有 $pre_k\ge pre_i$，此时直接在 $k$ 处消 $pre_k$ 次，$pre_i\gets pre_i-pre_k$，也会被消到。剩下的继续消即可。可以发现总次数仍然是 $pre_i$ 次。

这样我们成功证明了操作次数即为 $-\min_{i\le j}\{pre_i+suf_j\}$。

:::

这个东西可以用总和减去最大子段和算，其他题解讲得很清楚了，不再赘述。

:::success[代码]

```cpp
#include <bits/stdc++.h>

using std::cin;
typedef long long ll;
constexpr int N=5e5+114;
int n,q;
int a[N];
struct sgt
{
	struct node{int sum,pre,suf,ans;};
	node t[N*4];
	node merge(node x,node y)
	{
		return
		{
			x.sum+y.sum,
			std::max(x.pre,x.sum+y.pre),
			std::max(y.suf,y.sum+x.suf),
			std::max({x.ans,y.ans,x.suf+y.pre})
		};
	}
	void build(int u=1,int l=1,int r=n)
	{
		if(l==r)
		{
			if(a[l]>0)t[u]={a[l],a[l],a[l],a[l]};
			else t[u]={a[l],0,0,0};
			return;
		}
		build(u*2,l,(l+r)/2);
		build(u*2+1,(l+r)/2+1,r);
		t[u]=merge(t[u*2],t[u*2+1]);
	}
	node query(int ql,int qr,int u=1,int l=1,int r=n)
	{
		if(ql<=l&&r<=qr)return t[u];
		if(qr<=(l+r)/2)return query(ql,qr,u*2,l,(l+r)/2);
		if((l+r)/2<ql)return query(ql,qr,u*2+1,(l+r)/2+1,r);
		return merge(query(ql,qr,u*2,l,(l+r)/2),\
			query(ql,qr,u*2+1,(l+r)/2+1,r));
	}
};
sgt t;

int main()
{
	cin.tie(nullptr)->sync_with_stdio(false);
	std::string s;
	cin>>n>>s;
	for(int i=1;i<=n;i++)
	{
		a[i]=s[i-1]=='C'?1:-1;
	}
	t.build();
	cin>>q;
	for(int l,r;q--;)
	{
		cin>>l>>r;
		sgt::node res=t.query(l,r);
		printf("%d\n",res.ans-res.sum);
	}
	return 0;
}
```

:::
