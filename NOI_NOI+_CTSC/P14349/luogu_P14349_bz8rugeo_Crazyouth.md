## 分析

选好 $m$ 个物品后，显然从小到大组环最优，否则会多出某个物品的 $C$ 值两次。因此从小到大按 $C$ 排序后区间 $[l,r]$ 中选物品的答案 $w(l,r)=\displaystyle\max_{S\in[l,r],|S|=m}\left(\sum S\right)-2(C_r-C_l)$。考虑四边形不等式 $w(a,c)+w(b,d)\ge w(a,d)+w(b,c)$（$a<b<c<d$） 是否满足。我们发现两边的 $C$ 部分一样，可以消掉，剩下的 $V$ 部分能在右侧选出的 $2m$ 个数左侧必定也能选出来，所以该不等式是成立的，直接决策单调性分治即可。区间前 $m$ 大的和不难用主席树做到 $O(n\log n)$，然后套上分治的复杂
度可以得到总复杂度 $O(n\log^2n)$。

## AC Code
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N=200010;
struct node
{
	int v,c;
}a[N];
struct sgt
{
	int ls,rs,val,cnt;
}tr[N<<5];
int rt[N],tot=0,ori[N],n,m,len;
int build(int s=1,int t=len)
{
	int d=++tot;
	if(s==t) return d;
	int m=s+t>>1;
	tr[d].ls=build(s,m);
	tr[d].rs=build(m+1,t);
	return d;
}
int insert(int k,int p,int s=1,int t=len)
{
	int d=++tot;
	tr[d]=tr[p];
	tr[d].val+=ori[k];
	tr[d].cnt++;
	if(s==t) return d;
	int m=s+t>>1;
	if(k<=m) tr[d].ls=insert(k,tr[p].ls,s,m);
	else tr[d].rs=insert(k,tr[p].rs,m+1,t);
	return d;
}
int qry(int l,int r,int x=m,int s=1,int t=len)
{
	if(s==t) return x*ori[s];
	int mid=s+t>>1;
	if(x<=tr[tr[r].rs].cnt-tr[tr[l].rs].cnt) return qry(tr[l].rs,tr[r].rs,x,mid+1,t);
	else return tr[tr[r].rs].val-tr[tr[l].rs].val+qry(tr[l].ls,tr[r].ls,x-(tr[tr[r].rs].cnt-tr[tr[l].rs].cnt),s,mid);
}
inline int w(int l,int r)
{
	return qry(rt[l-1],rt[r])-2*(a[r].c-a[l].c);
}
int ans=-1e18;
void solve(int l=1,int r=n,int s=1,int t=n)
{
	if(l>r||s>t) return;
	int pos=s,mid=l+r>>1,res=-1e18;
	for(int i=s;i<=min(t,mid-m+1);i++)
	{
		if(w(i,mid)>res)
		{
			res=w(i,mid);
			pos=i;
		}
	}
	ans=max(ans,res);
	solve(l,mid-1,s,pos);
	solve(mid+1,r,pos,t);
}
signed main()
{
	cin>>n>>m;
	for(int i=1;i<=n;i++) cin>>a[i].v>>a[i].c,ori[++len]=a[i].v;
	sort(a+1,a+n+1,[](node x,node y){return x.c<y.c;});
	sort(ori+1,ori+len+1);
	len=unique(ori+1,ori+len+1)-ori-1;
	rt[0]=build();
	for(int i=1;i<=n;i++) rt[i]=insert(lower_bound(ori+1,ori+len+1,a[i].v)-ori,rt[i-1]);
	solve();
	cout<<ans;
}
