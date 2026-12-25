好题啊。

你考虑简化问题，很明显异或是不好维护的那你就把异或 ban 掉，也就是考虑去掉全局异或的 3 操作之后的做法。

对于每一个时刻的数组一定都是前缀（可能为空）排好序后缀乱序的状态，对于询问区间在排好序的序列的部分，我们可以线段树二分找到 $l$ 的位置对应的值然后求一个后缀和，对于尚未排序的部分我们在插入的时候处理一个前缀和拼起来即可。

至于插入，在某一次排序结束之后把所有的未插入的值插入线段树就好了。

加上异或操作，套路的去考虑拆位，那么查询区间和等价于这一段区间里 $2^i$ 在当前的全局异或下是否有贡献以及有多少次贡献，我们用 $sum_{i,j}$ 表示前 $i$ 个数第 $j$ 位为 $1$ 的数的个数即可。

这样的话如果没有排序操作我们可以在 $O(q \log V)$ 的复杂度解决这道题。

现在有了排序操作，根据上文将询问区间拆成排序和未排序这两个部分，未排序的部分你用 $sum$ 数组去计算就好了这里不加赘述，排序的部分等价于你要用第 $r$ 大的前缀和减去第 $l$ 大的前缀和，容易想到数据结构上二分，这里使用 01trie 维护。

对于 01trie 的每个节点，维护 $cnt$ 表示子树内有多少数被插入，$sum$ 维护每一位上在子树内有多少个（抱歉重名了），$val$ 维护真正的值（每一个数插入 trie 的末尾维护即可）。

对于查询，只需要在 trie 上求异或意义下的第 $k$ 大值，这应该是简单的。

详见代码。

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
int n,a[200005],m,sum[200005][35],id=1,stk[100005],top,tot,r=0,now;
struct node{
	int son[2],sum[35],cnt,val;
	bool flag;
}tr[3500005];
void insert(int val)
{
	int p=1,last=val;
	int len=0;
	while(val)
	{
		tr[p].sum[len]+=(val&1);
		val>>=1,len++;
	}
	val=last,tr[p].cnt++;
	for(int i=31;i>=0;i--)
	{
		int x=(val>>i)&1;
		if(!tr[p].son[x]) tr[p].son[x]=(++id);
		p=tr[p].son[x];
		len=0;
		while(val)
		{
			tr[p].sum[len]+=(val&1);
			val>>=1,len++;
		}
		val=last,tr[p].cnt++;		
	}
	tr[p].val=val,tr[p].flag=1;
}
void solve()
{
	for(int i=r+1;i<=n;i++) insert(a[i]);
	r=n,now=tot;
}
void ins(int pos,int val)
{
	for(int i=0;i<=31;i++)
	{
		if((val>>i)&1) sum[pos][i]=sum[pos-1][i]+1;
		else sum[pos][i]=sum[pos-1][i];
	}
}
ll find(int p,int pos,int bit)
{
	if(tr[p].flag&&bit<0&&pos>0) return (tr[p].val^tot)*min(pos,tr[p].cnt);
	if(p<=0||pos<=0) return 0;
	ll ans=0;
	if(pos>=tr[p].cnt)
	{
		for(int i=0;i<=31;i++)
		{
			if((tot>>i)&1) ans+=(tr[p].cnt-tr[p].sum[i])*(1ll<<i);
			else ans+=tr[p].sum[i]*(1ll<<i);
		}
		return ans;
	}
	ans+=find(tr[p].son[(now>>bit)&1],pos,bit-1);
	int w=(now>>bit)&1,s=tr[p].son[w];
	int sum=pos-tr[s].cnt;
	ans+=find(tr[p].son[w^1],sum,bit-1);
	return ans;
}
ll ask(int pos)
{
	if(pos<=r) return find(1,pos,31);
	ll ans=0;
	for(int i=31;i>=0;i--)
	{
	    if((tot>>i)&1) ans+=(pos-sum[pos][i])*(1ll<<i);
	    else ans+=sum[pos][i]*(1ll<<i);
	}
	return ans;
}																										
signed main()
{
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	cin>>n;
	for(int i=1;i<=n;i++) cin>>a[i];
	for(int i=1;i<=n;i++)
	{
		for(int j=0;j<=31;j++)
		{
			if((a[i]>>j)&1) sum[i][j]=sum[i-1][j]+1;
			else sum[i][j]=sum[i-1][j];	
		}	
	} 
	cin>>m;
	while(m--)
	{
		int op,x,l,r;
		cin>>op;
		if(op==1) cin>>x,x^=tot,a[++n]=x,ins(n,x);
		else if(op==3) cin>>x,tot^=x;
		else if(op==4) solve();
		else{int l,r;cin>>l>>r;cout<<ask(r)-ask(l-1)<<"\n";}
	}
	return 0;
}
