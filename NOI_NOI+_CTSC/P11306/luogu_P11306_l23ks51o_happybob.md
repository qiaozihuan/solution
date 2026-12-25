两个 $\log$ 做法很简单，容易注意到一个点为根子树若不是 BST，则祖先为根的子树也不是。每次倍增即可。

我们来考虑复杂度更优的做法。

我们直接取出整棵树的中序遍历，显然每个点子树的中序遍历是一段区间。问题变成初始给定若干区间，序列单点修改，询问有多少给定区间不降排序。类似 ODT，我们维护若干极长不降连续段，每次单点修改是 $O(1)$ 个段的分裂合并，每个段内的答案是二维数点，在线主席树或离线树状数组都可以做到 $O(n\log n)$。

代码：


```cpp
#include <bits/stdc++.h>
using namespace std;
//#define int long long

using ll = long long;

const int N = 2e5 + 5, MOD = 1e9 + 7, HSMOD = 1610612741, HSMOD2 = 998244353; // Remember to change

int n, q, ls[N],rs[N];
int a[N],ra[N];

int id[N],sz[N],idx,minn[N],maxn[N];

void dfs(int u)
{
	minn[u]=(int)1e9,maxn[u]=0;
	sz[u]=1;
	if(ls[u]) dfs(ls[u]),minn[u]=minn[ls[u]],maxn[u]=maxn[ls[u]];
	id[u]=++idx;
	ra[idx]=a[u];
	minn[u]=min(minn[u],idx);
	maxn[u]=max(maxn[u],idx);
	if(rs[u]) dfs(rs[u]),minn[u]=min(minn[u],minn[rs[u]]),maxn[u]=max(maxn[u],maxn[rs[u]]);
}

class SegmentTree
{
public:
	struct Node
	{
		int ls,rs,sum;
	}tr[N*80];
	int idx;
	int ins(int p,int x, int l,int r)
	{
		int u=++idx;
		tr[u]=tr[p];
		if(l==r)
		{
			tr[u].sum++;
			return u;
		}
		int mid=l+r>>1;
		if(x<=mid)tr[u].ls=ins(tr[p].ls,x,l,mid);
		else tr[u].rs=ins(tr[p].rs,x,mid+1,r);
		tr[u].sum=tr[tr[u].ls].sum+tr[tr[u].rs].sum;
		return u;
	}
	int query(int p,int q,int l,int r,int nl,int nr)
	{
		if(nl>=l&&nr<=r) 
		{
			return tr[q].sum-tr[p].sum;
		}
		int mid=nl+nr>>1,res=0;
		if(l<=mid) res=query(tr[p].ls,tr[q].ls,l,r,nl,mid);
		if(r>mid) res+=query(tr[p].rs,tr[q].rs,l,r,mid+1,nr);
		return res;
	}
}sgt;

int fa[N],rt[N];
vector<int> L[N];

inline int qlr(int l,int r)
{
	if(l>r||l<0) return 0;
	return sgt.query(rt[l-1],rt[r],l,r,1,n);
}

int main()
{
	//freopen("D:\\模拟赛\\MX NOIP13 连测\\2024.8.4\\additional_file_1216_2\\3.in", "r", stdin);
	//freopen("D:\\模拟赛\\MX NOIP13 连测\\2024.8.4\\additional_file_1216_2\\3.ans", "w", stdout);
	ios::sync_with_stdio(0), cin.tie(0);
	cin>>n>>q;
	for(int i=1;i<=n;i++)
	{
		cin>>ls[i]>>rs[i];
		if(ls[i]) fa[ls[i]]=i;
		if(rs[i]) fa[rs[i]]=i;
	}
	for(int i=1;i<=n;i++) cin>>a[i];
	dfs(1);
	for(int i=1;i<=n;i++)
	{
		L[maxn[i]].emplace_back(minn[i]);
	} 
	for(int i=1;i<=n;i++)
	{
		int lst=rt[i-1];
		for(auto&j:L[i])
		{
			lst=sgt.ins(lst,j,1,n);
		}
		rt[i]=lst;
	}
	set<pair<int, int>> st;
	int ans=0;
	for(int i=1;i<=n;i++)
	{
		for(int j=i+1;j<=n+1;j++)
		{
			if(j==n+1||ra[j-1]>ra[j])
			{
				st.insert(make_pair(i,j-1));
				ans+=qlr(i,j-1);
				i=j-1;
				break;
			}
		}
	}
	auto add=[&](int l,int r)
	{
		if(l>r) return;
		ans+=qlr(l,r);
		st.insert(make_pair(l,r));
	};
	auto del=[&](int l,int r)
	{
		if(l>r||!st.count(make_pair(l,r))) return;
		ans-=qlr(l,r);
		st.erase(make_pair(l,r));
	};
	while(q--)
	{
		int k,x;
		cin>>k>>x;
		k=id[k];
		auto it=st.upper_bound(make_pair(k,(int)1e9));
		--it;
		int l=it->first,r=it->second;
		int prel=-1,prer=-1;
		int nxtl=-1,nxtr=-1;
		if(it!=st.begin())
		{
			--it;
			prel=it->first,prer=it->second;
			++it;
		}
		if(it!=--st.end())
		{
			++it;
			nxtl=it->first,nxtr=it->second;
			--it;
		}
		ans-=qlr(l,r)+qlr(prel,prer)+qlr(nxtl,nxtr);
		st.erase(it);
		if(st.count(make_pair(prel,prer))) st.erase(make_pair(prel,prer));
		if(st.count(make_pair(nxtl,nxtr))) st.erase(make_pair(nxtl,nxtr));
		ra[k]=x;
		if(prer!=-1&&ra[prer+1]>=ra[prer])
		{
			if(nxtl!=-1&&ra[nxtl-1]<=ra[nxtl])
			{
				add(prel,nxtr);
			}
			else
			{
				if(ra[k]<=ra[k+1]||k==r)
				{
					add(prel,r);
					add(nxtl,nxtr);
				}
				else
				{
					add(prel,l),add(l+1,r),add(nxtl,nxtr);
				}
			}
		}
		else if(nxtl!=-1&&ra[nxtl-1]<=ra[nxtl])
		{
			if(ra[k-1]<=ra[k])
			{
				add(prel,prer);
				add(l,nxtr);
			}
			else
			{
				add(prel,prer);
				add(l,r-1);
				add(r,nxtr);
			}
		}
		else
		{
			if(k==l&&k==r)
			{
				add(l,r);
				add(prel,prer);
				add(nxtl,nxtr);
			}
			else
			{
				if(k==l)
				{
					if(ra[k]<=ra[k+1])
					{
						add(prel,prer);
						add(l,r);
						add(nxtl,nxtr);
					}
					else
					{
						add(prel,prer);
						add(l,l);
						add(l+1,r);
						add(nxtl,nxtr);
					}
				}
				else if(k==r)
				{
					if(ra[k-1]<=ra[k])
					{
						add(prel,prer);
						add(l,r);
						add(nxtl,nxtr);
					}
					else
					{
						add(prel,prer);
						add(l,r-1);
						add(r,r);
						add(nxtl,nxtr);
					}
				}
				else
				{
					bool lt=(ra[k-1]<=ra[k]),rt=(ra[k]<=ra[k+1]);
					if(lt&&rt)
					{
						add(prel,prer);
						add(l,r);
						add(nxtl,nxtr);
					}
					else if(lt&&!rt)
					{
						add(prel,prer);
						add(l,k);
						add(k+1,r);
						add(nxtl,nxtr);
					}
					else if(rt&&!lt)
					{
						add(prel,prer);
						add(l,k-1);
						add(k,r);
						add(nxtl,nxtr);
					}
					else
					{
						add(prel,prer);
						add(l,k-1);
						add(k,k);
						add(k+1,r);
						add(nxtl,nxtr);
					}
				}
			}
		}
		cout<<ans<<"\n";
	}
	return 0;
}
```
