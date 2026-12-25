首先有个很明显的性质，就是对于一段连续的同色段，同时修改一定是不劣的。

先把每个同色块处理出来，设第 $i$ 个块的长度为 $a_i$，颜色为 $col_i$，修改它有需要耗费 $ned_i$。

我们可以沿用[种树](https://www.luogu.com.cn/problem/P1484)的反贪思路，对于非两端的点，修改它可以使块减少二，维护一个小根堆，按代价排序，每次取堆顶操作。

对于每次操作，设这个点为 $u$，需要花费 $ned_u$，颜色 $col_u$ 取反，同时这个点与左右相邻的同色块合并，如果还要修改这个段需要耗费 $ned_{pre_u}+ned_{nxt_u}-ned_u$ 的代价，然后与这个点相邻两个点就不能再选了。所以合并这几个块，再把这个整体放入优先队列继续操作。

但是我们发现最左右两端操作一次只会让块减一，不是很好维护，~考场的思路是特判块与目标数差二以内选则堆顶还是两端，或许可以？？？~。怎么办呢？干脆不维护了，直接分四类全部求一边答案。按左右端点是否翻转分成四类，挨个求一边，找到最优的输出即可。

实现方面，可以用链表维护一个点的相邻位置，用线段树维护当前一个段的颜色，当然也可以差分一下。

时间复杂度 $O(n \log n)$，可以通过。

注意实现方面有非常多的细节，少一点点就保龄了。

代码
```
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define PII pair<ll,ll>
const int N=2e5+5;
ll T,n,k,a[N],ned[N],pre[N],nxt[N],col[N];
ll ql[N],qr[N],cnt,new_col[N];
ll tree[N*4],tag[N*4],r[N];
string s;
bool vis[N];
void pushup(ll x)
{
	tree[x]=tree[x<<1]+tree[x<<1|1];
}
void pushdown(ll L,ll R,ll x)
{
	ll mid=(L+R)>>1;
	if(tag[x]!=-1)
	{
		tree[x<<1]=(mid-L+1)*tag[x];
		tree[x<<1|1]=(R-mid)*tag[x];
		tag[x<<1]=tag[x];
		tag[x<<1|1]=tag[x];
		tag[x]=-1;
	}
}
void BuildTree(ll L,ll R,ll x)
{
	tag[x]=-1;
	tree[x]=0;
	if(L==R)
	{
		tree[x]=col[L];
		return ;
	}
	ll mid=(L+R)>>1;
	BuildTree(L,mid,x<<1);
	BuildTree(mid+1,R,x<<1|1);
	pushup(x);
}
void Update(ll L,ll R,ll x,ll l,ll r,ll val)
{
	if(L>r||R<l) return ;
	if(L>=l&&R<=r)
	{
		tree[x]=(R-L+1)*val;
		tag[x]=val;
		return ;
	}
	ll mid=(L+R)>>1;
	pushdown(L,R,x);
	Update(L,mid,x<<1,l,r,val);
	Update(mid+1,R,x<<1|1,l,r,val);
	pushup(x); 
}
ll Query(ll L,ll R,ll x,ll pos)
{
	if(L>pos||R<pos) return 0;
	if(L==R) return tree[x];
	ll mid=(L+R)>>1;
	pushdown(L,R,x);
	return Query(L,mid,x<<1,pos)+Query(mid+1,R,x<<1|1,pos);
}
ll solve(ll l,ll r,ll g)
{
	for(int i=l-1;i<=r;i++)
	{
		vis[i]=false;
	}
	if(g<=0) return 0;
	if(l>r) return 1e18;
	for(int i=l;i<=r;i++)
	{
		pre[i]=i-1;
		nxt[i]=i+1;
		ql[i]=qr[i]=i;
		ned[i]=a[i];
		new_col[i]=col[i];
	}
	priority_queue<PII,vector<PII>,greater<PII> > heap;
	for(int i=l;i<=r;i++)
	{
		heap.push(make_pair(ned[i],i));
	}
	ned[l-1]=ned[r+1]=1e9;
	ll sum=0;
	while(heap.size()&&g)
	{
		PII tp=heap.top();
		heap.pop();
		ll u=tp.second;
		if(vis[u]) continue;
		sum+=tp.first;
		Update(1,cnt,1,ql[u],qr[u],new_col[u]^1);
		new_col[u]^=1;
		ned[u]=ned[pre[u]]+ned[nxt[u]]-ned[u];
		if(pre[u]!=l-1)
		{
			ql[u]=ql[pre[u]];
			vis[pre[u]]=true;
			nxt[pre[pre[u]]]=u;
			pre[u]=pre[pre[u]];
		}
		if(nxt[u]!=r+1)
		{
			qr[u]=qr[nxt[u]];
			vis[nxt[u]]=true;
			pre[nxt[nxt[u]]]=u;
			nxt[u]=nxt[nxt[u]];
		}
		g--;
		heap.push(make_pair(ned[u],u));
	}
	return sum;
}
int main()
{
	//freopen("antarc.in","r",stdin);
	//freopen("antarc.out","w",stdout);
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>T;
	while(T--)
	{
		cin>>n>>k>>s;
		cnt=0;
		for(int i=0,len=1;i<n;i++)
		{
			if(s[i]!=s[i+1]||i==n-1)
			{
				col[++cnt]=s[i]-'0';
				a[cnt]=len;
				len=1;
			}
			else len++;
		}
		k=cnt-k;
		ll ans=1e18,res;
		//左不翻右不翻
		BuildTree(1,cnt,1);
		res=solve(2,cnt-1,(k+1)/2);
		if(res<ans)
		{
			ans=res;
			for(int i=1;i<=cnt;i++)
			{
				r[i]=Query(1,cnt,1,i);
			}
		}
		//左翻右不翻
		BuildTree(1,cnt,1);
		Update(1,cnt,1,1,1,col[1]^1);
		res=solve(3,cnt-1,k/2)+a[1];
		if(res<ans)
		{
			ans=res;
			for(int i=1;i<=cnt;i++)
			{
				r[i]=Query(1,cnt,1,i);
			}
		}
		//左不翻右翻
		BuildTree(1,cnt,1);
		Update(1,cnt,1,cnt,cnt,col[cnt]^1);
		res=solve(2,cnt-2,k/2)+a[cnt];
		if(res<ans)
		{
			ans=res;
			for(int i=1;i<=cnt;i++)
			{
				r[i]=Query(1,cnt,1,i);
			}
		}
		//左右都翻
		BuildTree(1,cnt,1);
		Update(1,cnt,1,1,1,col[1]^1);
		Update(1,cnt,1,cnt,cnt,col[cnt]^1);
		res=solve(3,cnt-2,(k-1)/2)+a[1]+a[cnt];
		if(res<ans)
		{
			ans=res;
			for(int i=1;i<=cnt;i++)
			{
				r[i]=Query(1,cnt,1,i);
			}
		}
		/*cout<<cnt<<endl;
		for(int i=1;i<=cnt;i++)
		{
			cout<<a[i]<<" ";
		}
		cout<<endl;*/
		for(int i=1;i<=cnt;i++)
		{
			for(int j=1;j<=a[i];j++)
			{
				cout<<r[i];
			}
		}
		cout<<"\n";
	}
	return 0;
}
```
