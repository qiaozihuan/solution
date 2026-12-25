首先看到这种题，一般会觉得线段树是来唬人的，随便一个二叉树都能做。

然鹅，这题线段树的性质确实是有用的……

首先假装线段树是条链，然后就是区间加区间 rank。

这就是数列分块入门 2。我两年前的写法是 $O(n\sqrt{n}\log n)$（然而你发现这题用这个复杂度过不了，待会再说）。

然后你现在有一棵二叉树，你要对叶子节点这么干，然后非叶子节点的权值是两个儿子的权值加，然后你发现你什么都干不了。

但是我们可以注意到，长度相同的节点事实上可以放在一起处理。

具体的，考虑对于长度一定的节点，只有最左边需要修改的区间和最右边需要修改的区间是需要特殊处理的，其他的就是一个区间加。

注意到每一层只有两种不同的长度，所以把每一层单独处理即可。

看似复杂度是 $O(n\sqrt{n}\log^2n)$，但是事实上可以注意到第 $i$ 层有 $\frac{n}{2^i}$ 个节点，这是一个经典的 $\log$ 消去，$\sum\sqrt{\frac{n}{2^i}}$ 其实就是 $O(\sqrt{n})$ 的，所以我们复杂度变成了 $O(n\sqrt{n}\log n)$。

然后你发现这个东西是过不去的，算出来应该是个 $5\times 10^8$ 的东西，再加上常数爆炸，总之肯定是过不去的，至于有人用这个做法过了，我们暂时忽略这件事情。

反正就是你发现问题在于最开始我们的区间加区间排名太慢了，然后你发现对于散块进行区间加的时候可以 sort 改归并，然后就能做到 $O(n\sqrt{n\log n})$ 了。

以下是我最开始的代码，这份代码又 WA 又 TLE 又 RE，只有 12 分。

```
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,m,d,c,c1,c2,p1,p2,len[40],L[40],R[40],t1[1300],t2[1300],id1[1300],id2[1300],ln[200005],rn[200005],a[200005],b[200005],id[200005],blk[200005];
vector<int>vec[100005];
struct block
{
	int num,n,B,lf[100],rg[100],lz[100];
	void init()
	{
		B=sqrt(n*log2(n))+1;
		for(int i=1;i<=n;i++)
		{
			blk[L[num]+i-1]=i/B;
			id[L[num]+i-1]=i;
		}
		for(int i=1;i<=blk[R[num]];i++)
		{
			lf[i]=(i-1)*B+1;
			rg[i]=min(n,i*B);
		}
	}
	void mergesort(int bl,int l,int r)
	{
		c1=c2=c=0;p1=p2=1;
		for(int i=lf[bl];i<=rg[bl];i++)
		{
			if(id[i]>=l&&id[i]<=r)
			{
				t1[++c1]=b[L[num]+i-1];
				id1[c1]=id[L[num]+i-1];
			}
			else
			{
				t2[++c2]=b[L[num]+i-1];
				id2[c2]=id[L[num]+i-1];
			}
		}
		while(p1<=c1||p2<=c2)
		{
			c++;
			if(p2>c2||t1[p1]<t2[p2])
			{
				id[L[num]+c-1]=id1[p1];
				b[L[num]+c-1]=t1[p1++];
			}
			else
			{
				id[L[num]+c-1]=id2[p2];
				b[L[num]+c-1]=t2[p2++];
			}
		}
	}
	void update(int l,int r,int w)
	{
		if(blk[l]==blk[r])
		{
			for(int i=l;i<=r;i++)a[L[num]+i-1]+=w;
			mergesort(blk[l],l-lf[blk[l]]+1,r-lf[blk[l]]+1);
			return;
		}
		for(int i=l;i<=rg[blk[l]];i++)a[L[num]+i-1]+=w;
		for(int i=r;i>=lf[blk[r]];i--)a[L[num]+i-1]+=w;
		mergesort(blk[l],l,n);mergesort(blk[r],1,r);
		for(int i=blk[l]+1;i<blk[r];i++)lz[i]+=w;
	}
	int query(int l,int r,int w)
	{
		int res=0;
		if(blk[l]==blk[r])
		{
			for(int i=l;i<=r;i++)res+=a[L[num]+i-1]+lz[blk[l]]<=w;
			return res;
		}
		for(int i=l;i<=rg[blk[l]];i++)res+=a[L[num]+i-1]+lz[blk[l]]<=w;
		for(int i=r;i>=lf[blk[r]];i--)res+=a[L[num]+i-1]+lz[blk[r]]<=w;
		for(int i=blk[l]+1;i<blk[r];i++)res+=upper_bound(b+L[num]+lf[i]-1,b+L[num]+rg[i],w-lz[i])-b-L[num]-lf[i]+1;
		return res;
	}
}tr[40];
void build(int l,int r)
{
	vec[r-l+1].push_back(l);
	if(l==r)return;int mid=l+r>>1;
	build(l,mid);build(mid+1,r);
}
void init()
{
	for(int i=1;i<=n;i++)if(!vec[i].empty())
	{
		len[++d]=i;L[d]=R[d-1]+1;
		R[d]=L[d]+vec[i].size()-1;
		for(int j=0;j<vec[i].size();j++)
		{
			ln[L[d]+j]=vec[i][j];
			rn[L[d]+j]=vec[i][j]+i-1;
		}
	}
	for(int i=1;i<=d;i++)
	{
		tr[i].num=i;
		tr[i].n=R[i]-L[i]+1;
		tr[i].init();
	}
}
void update(int l,int r,int w)
{
	for(int i=1,ll,rr;i<=d;i++)
	{
		ll=lower_bound(ln+L[i],ln+R[i]+1,l)-ln-L[i];
		rr=upper_bound(rn+L[i],rn+R[i]+1,r)-rn-L[i]+1;
		if(ll==rr)
		{
			tr[i].update(ll,rr,w*(r-l+1));
			continue;
		}
		if(l!=ln[ll+1])tr[i].update(ll,ll,(ln[ll+1]-l)*w);
		if(r!=rn[rr-1])tr[i].update(rr,rr,(r-rn[rr-1])*w);
		if(rr-ll>1)tr[i].update(ll+1,rr-1,len[i]*w);
	}
}
int query(int l,int r,int w)
{
	int res=0;
	for(int i=1,ll,rr;i<=d;i++)
	{
		ll=lower_bound(ln+L[i],ln+R[i]+1,l)-ln-L[i];
		rr=upper_bound(rn+L[i],rn+R[i]+1,r)-rn-L[i]+1;
		if(rr-ll>1)res+=tr[i].query(ll+1,rr-1,w);
	}
	return res;
}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0); 
	cin>>n>>m;build(1,n);init();
	for(int i=1,op,l,r,a;i<=m;i++)
	{
		cin>>op>>l>>r>>a;
		if(op==1)update(l,r,a);
		else cout<<query(l,r,a)<<'\n';
	}
}
```

---

这部分内容写于 2026.4.15，注意本文发布时间是 2026.2.11。

首先写出来一个没有经过卡常过的代码，然后你有可能又 RE 又 WA 又 TLE，然后你就会像我一样调两个月。

```
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,m,d,c,c1,c2,p1,p2,len[40],L[40],R[40],t1[1300],t2[1300],id1[1300],id2[1300],ln[200005],rn[200005],a[200005],b[200005],id[200005],rk[200005],blk[200005];
vector<int>vec[100005];
struct block
{
	int num,n,B,lf[100],rg[100],lz[100];
	void init()
	{
		B=sqrt(n*log2(n))+1;
		for(int i=1;i<=n;i++)
		{
			blk[L[num]+i-1]=(i-1)/B+1;
			id[L[num]+i-1]=rk[L[num]+i-1]=i;
		}
		for(int i=1;i<=blk[R[num]];i++)
		{
			lf[i]=(i-1)*B+1;
			rg[i]=min(n,i*B);
		}
	}
	void mergesort(int bl,int l,int r)
	{
		c1=c2=c=0;p1=p2=1;
		for(int i=lf[bl];i<=rg[bl];i++)
		{
			if(id[L[num]+i-1]>=l&&id[L[num]+i-1]<=r)
			{
				t1[++c1]=b[L[num]+i-1];
				id1[c1]=id[L[num]+i-1];
			}
			else
			{
				t2[++c2]=b[L[num]+i-1];
				id2[c2]=id[L[num]+i-1];
			}
		}
		while(p1<=c1||p2<=c2)
		{
			c++;
			if(p1<=c1&&(p2>c2||t1[p1]<t2[p2]))
			{
				id[L[num]+lf[bl]+c-2]=id1[p1];
				b[L[num]+lf[bl]+c-2]=t1[p1++];
			}
			else
			{
				id[L[num]+lf[bl]+c-2]=id2[p2];
				b[L[num]+lf[bl]+c-2]=t2[p2++];
			}
		}
		for(int i=lf[bl];i<=rg[bl];i++)rk[L[num]+id[L[num]+i-1]-1]=i;
	}
	void update(int l,int r,int w)
	{
		if(blk[L[num]+l-1]==blk[L[num]+r-1])
		{
			for(int i=l;i<=r;i++)
			{
				a[L[num]+i-1]+=w;
				b[L[num]+rk[L[num]+i-1]-1]+=w;
			}
			mergesort(blk[L[num]+l-1],l,r);
			return;
		}
		for(int i=l;i<=rg[blk[L[num]+l-1]];i++)
		{
			a[L[num]+i-1]+=w;
			b[L[num]+rk[L[num]+i-1]-1]+=w;
		}
		for(int i=r;i>=lf[blk[L[num]+r-1]];i--)
		{
			a[L[num]+i-1]+=w;
			b[L[num]+rk[L[num]+i-1]-1]+=w;
		}
		mergesort(blk[L[num]+l-1],l,n);mergesort(blk[L[num]+r-1],1,r);
		for(int i=blk[L[num]+l-1]+1;i<blk[L[num]+r-1];i++)lz[i]+=w;
	}
	int query(int l,int r,int w)
	{
		int res=0;
		if(blk[L[num]+l-1]==blk[L[num]+r-1])
		{
			for(int i=l;i<=r;i++)res+=a[L[num]+i-1]+lz[blk[L[num]+l-1]]<=w;
			return res;
		}
		for(int i=l;i<=rg[blk[L[num]+l-1]];i++)res+=a[L[num]+i-1]+lz[blk[L[num]+l-1]]<=w;
		for(int i=r;i>=lf[blk[L[num]+r-1]];i--)res+=a[L[num]+i-1]+lz[blk[L[num]+r-1]]<=w;
		for(int i=blk[L[num]+l-1]+1;i<blk[L[num]+r-1];i++)res+=upper_bound(b+L[num]+lf[i]-1,b+L[num]+rg[i],w-lz[i])-b-L[num]-lf[i]+1;
		return res;
	} 
}tr[40];
void build(int l,int r)
{
	vec[r-l+1].push_back(l);
	if(l==r)return;int mid=l+r>>1;
	build(l,mid);build(mid+1,r);
}
void init()
{
	for(int i=1;i<=n;i++)if(!vec[i].empty())
	{
		len[++d]=i;L[d]=R[d-1]+1;
		R[d]=L[d]+vec[i].size()-1;
		for(int j=0;j<vec[i].size();j++)
		{
			ln[L[d]+j]=vec[i][j];
			rn[L[d]+j]=vec[i][j]+i-1;
		}
	}
	for(int i=1;i<=d;i++)
	{
		tr[i].num=i;
		tr[i].n=R[i]-L[i]+1;
		tr[i].init();
	}
}
void update(int l,int r,int w)
{
	for(int i=1,ll,rr;i<=d;i++)
	{
		ll=lower_bound(ln+L[i],ln+R[i]+1,l)-ln-L[i];
		rr=upper_bound(rn+L[i],rn+R[i]+1,r)-rn-L[i]+1;
		if(ll==rr)
		{
			tr[i].update(ll,rr,w*(r-l+1));
			continue;
		}
		if(ll&&l<=rn[L[i]+ll-1])tr[i].update(ll,ll,(rn[L[i]+ll-1]-l+1)*w);
		if(rr!=R[i]-L[i]+2&&r>=ln[L[i]+rr-1])tr[i].update(rr,rr,(r-ln[L[i]+rr-1]+1)*w);
		if(rr-ll>1)tr[i].update(ll+1,rr-1,len[i]*w);
	}
}
int query(int l,int r,int w)
{
	int res=0;
	for(int i=1,ll,rr;i<=d;i++)
	{
		ll=lower_bound(ln+L[i],ln+R[i]+1,l)-ln-L[i];
		rr=upper_bound(rn+L[i],rn+R[i]+1,r)-rn-L[i]+1;
		if(rr-ll>1)res+=tr[i].query(ll+1,rr-1,w);
	}
	return res;
}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>m;build(1,n);init();
	for(int i=1,op,l,r,a;i<=m;i++)
	{
		cin>>op>>l>>r>>a;
		if(op==1)update(l,r,a);
		else cout<<query(l,r,a)<<'\n';
	}
}
```

这是调完之后的代码，读者自行和我最开始的代码比对，我错的地方也很有可能是正在读这篇题解的大家错的地方。这份代码获得了 24 分，剩下的就是卡常了。

本来以为很困难的，然后把块长除个二，过了？

最后代码：

```
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,m,d,c,c1,c2,p1,p2,len[40],L[40],R[40],t1[2700],t2[2700],id1[2700],id2[2700],ln[200005],rn[200005],a[200005],b[200005],id[200005],rk[200005],blk[200005];
vector<int>vec[100005];
struct block
{
	int num,n,B,lf[200],rg[200],lz[200];
	void init()
	{
		B=sqrt(n*log2(n))/2+1;
		for(int i=1;i<=n;i++)
		{
			blk[L[num]+i-1]=(i-1)/B+1;
			id[L[num]+i-1]=rk[L[num]+i-1]=i;
		}
		for(int i=1;i<=blk[R[num]];i++)
		{
			lf[i]=(i-1)*B+1;
			rg[i]=min(n,i*B);
		}
	}
	void mergesort(int bl,int l,int r)
	{
		c1=c2=c=0;p1=p2=1;
		for(int i=lf[bl];i<=rg[bl];i++)
		{
			if(id[L[num]+i-1]>=l&&id[L[num]+i-1]<=r)
			{
				t1[++c1]=b[L[num]+i-1];
				id1[c1]=id[L[num]+i-1];
			}
			else
			{
				t2[++c2]=b[L[num]+i-1];
				id2[c2]=id[L[num]+i-1];
			}
		}
		while(p1<=c1||p2<=c2)
		{
			c++;
			if(p1<=c1&&(p2>c2||t1[p1]<t2[p2]))
			{
				id[L[num]+lf[bl]+c-2]=id1[p1];
				b[L[num]+lf[bl]+c-2]=t1[p1++];
			}
			else
			{
				id[L[num]+lf[bl]+c-2]=id2[p2];
				b[L[num]+lf[bl]+c-2]=t2[p2++];
			}
		}
		for(int i=lf[bl];i<=rg[bl];i++)rk[L[num]+id[L[num]+i-1]-1]=i;
	}
	void update(int l,int r,int w)
	{
		if(blk[L[num]+l-1]==blk[L[num]+r-1])
		{
			for(int i=l;i<=r;i++)
			{
				a[L[num]+i-1]+=w;
				b[L[num]+rk[L[num]+i-1]-1]+=w;
			}
			mergesort(blk[L[num]+l-1],l,r);
			return;
		}
		for(int i=l;i<=rg[blk[L[num]+l-1]];i++)
		{
			a[L[num]+i-1]+=w;
			b[L[num]+rk[L[num]+i-1]-1]+=w;
		}
		for(int i=r;i>=lf[blk[L[num]+r-1]];i--)
		{
			a[L[num]+i-1]+=w;
			b[L[num]+rk[L[num]+i-1]-1]+=w;
		}
		mergesort(blk[L[num]+l-1],l,n);mergesort(blk[L[num]+r-1],1,r);
		for(int i=blk[L[num]+l-1]+1;i<blk[L[num]+r-1];i++)lz[i]+=w;
	}
	int query(int l,int r,int w)
	{
		int res=0;
		if(blk[L[num]+l-1]==blk[L[num]+r-1])
		{
			for(int i=l;i<=r;i++)res+=a[L[num]+i-1]+lz[blk[L[num]+l-1]]<=w;
			return res;
		}
		for(int i=l;i<=rg[blk[L[num]+l-1]];i++)res+=a[L[num]+i-1]+lz[blk[L[num]+l-1]]<=w;
		for(int i=r;i>=lf[blk[L[num]+r-1]];i--)res+=a[L[num]+i-1]+lz[blk[L[num]+r-1]]<=w;
		for(int i=blk[L[num]+l-1]+1;i<blk[L[num]+r-1];i++)res+=upper_bound(b+L[num]+lf[i]-1,b+L[num]+rg[i],w-lz[i])-b-L[num]-lf[i]+1;
		return res;
	} 
}tr[40];
void build(int l,int r)
{
	vec[r-l+1].push_back(l);
	if(l==r)return;int mid=l+r>>1;
	build(l,mid);build(mid+1,r);
}
void init()
{
	for(int i=1;i<=n;i++)if(!vec[i].empty())
	{
		len[++d]=i;L[d]=R[d-1]+1;
		R[d]=L[d]+vec[i].size()-1;
		for(int j=0;j<vec[i].size();j++)
		{
			ln[L[d]+j]=vec[i][j];
			rn[L[d]+j]=vec[i][j]+i-1;
		}
	}
	for(int i=1;i<=d;i++)
	{
		tr[i].num=i;
		tr[i].n=R[i]-L[i]+1;
		tr[i].init();
	}
}
void update(int l,int r,int w)
{
	for(int i=1,ll,rr;i<=d;i++)
	{
		ll=lower_bound(ln+L[i],ln+R[i]+1,l)-ln-L[i];
		rr=upper_bound(rn+L[i],rn+R[i]+1,r)-rn-L[i]+1;
		if(ll==rr)
		{
			tr[i].update(ll,rr,w*(r-l+1));
			continue;
		}
		if(ll&&l<=rn[L[i]+ll-1])tr[i].update(ll,ll,(rn[L[i]+ll-1]-l+1)*w);
		if(rr!=R[i]-L[i]+2&&r>=ln[L[i]+rr-1])tr[i].update(rr,rr,(r-ln[L[i]+rr-1]+1)*w);
		if(rr-ll>1)tr[i].update(ll+1,rr-1,len[i]*w);
	}
}
int query(int l,int r,int w)
{
	int res=0;
	for(int i=1,ll,rr;i<=d;i++)
	{
		ll=lower_bound(ln+L[i],ln+R[i]+1,l)-ln-L[i];
		rr=upper_bound(rn+L[i],rn+R[i]+1,r)-rn-L[i]+1;
		if(rr-ll>1)res+=tr[i].query(ll+1,rr-1,w);
	}
	return res;
}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>m;build(1,n);init();
	for(int i=1,op,l,r,a;i<=m;i++)
	{
		cin>>op>>l>>r>>a;
		if(op==1)update(l,r,a);
		else cout<<query(l,r,a)<<'\n';
	}
}
```
