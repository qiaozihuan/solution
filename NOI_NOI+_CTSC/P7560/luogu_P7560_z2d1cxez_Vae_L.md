首先观察到查询 3 的本质是不考虑删除操作的第 $sum+B$ 个人，其中 $sum$ 为删除人数，所以我们可以不显性删去人，直接维护加入总人数和当前人数减去即可得到删去人数。

至于这两个东西怎么维护，只有单点查询所以你区间减区间和 $0$ 求 $\max$ 即可。

查询离线之后在加入操作里整体二分。

具体的，你按查询操作前一次加入操作分成左右向下分治，若前一次加入在右侧只需要考虑左侧的所有加入操作有没有加入第 $sum+B$ 个人，如果加入了说明在左侧的加入操作否则在右侧。

树状数组维护前缀和即可。

```cpp
#include<bits/stdc++.h>
#define int long long
#define lowbit(x) (x&(-x))
using namespace std;
const int INF=9e18;
int n,m,q,bit[250005],ans[250005];
int sum; 
struct que{
	int l,r,c,k,id,qid,typ,last;
}w[250005]; 
vector<que>vec,sol;
void change(int pos,int x)
{
	while(pos<=n) bit[pos]+=x,pos+=lowbit(pos);
}
int solve(int pos)
{
	int res=0;
	while(pos) res+=bit[pos],pos-=lowbit(pos);
	return res;
}
struct node{
	int l,r,ma,sum,add;
	#define l(p) tr[p].l
	#define r(p) tr[p].r
	#define ma(p) tr[p].ma
	#define sum(p) tr[p].sum
	#define add(p) tr[p].add
}tr[4000005];
void build(int p,int l,int r)
{
	ma(p)=-INF,l(p)=l,r(p)=r;
	if(l==r) return ;
	int mid=(l+r)>>1;
	build(p*2,l,mid),build(p*2+1,mid+1,r);
}
void pushdown(int p)
{
	if(add(p))
	{
		add(p*2)+=add(p),add(p*2+1)+=add(p);
		sum(p*2)+=add(p),sum(p*2+1)+=add(p);
		if(ma(p*2)>-INF) ma(p*2)+=add(p);
		if(ma(p*2+1)>-INF) ma(p*2+1)+=add(p);
		add(p)=0;
	}
	if(ma(p)>-INF)
	{
		ma(p*2)=max(ma(p),ma(p*2));
		ma(p*2+1)=max(ma(p),ma(p*2+1));
		sum(p*2)=max(ma(p),sum(p*2));
		sum(p*2+1)=max(ma(p),sum(p*2+1));
		ma(p)=-INF;
	}
}
void change1(int p,int l,int r,int x)
{
	if(l>r) return ;
	if(l<=l(p)&&r(p)<=r){add(p)+=x,sum(p)+=x;if(ma(p)>-INF) ma(p)+=x;return ;}
	pushdown(p);
	int mid=(l(p)+r(p))>>1;
	if(l<=mid) change1(p*2,l,r,x);
	if(mid<r) change1(p*2+1,l,r,x);
}
void change2(int p,int l,int r,int x)
{
	if(l>r) return ;
	if(l<=l(p)&&r(p)<=r){ma(p)=max(ma(p),x),sum(p)=max(sum(p),x);return ;}
	pushdown(p);
	int mid=(l(p)+r(p))>>1;
	if(l<=mid) change2(p*2,l,r,x);
	if(mid<r) change2(p*2+1,l,r,x);
}
int ask(int p,int pos)
{
	if(l(p)==r(p)) return sum(p);
	pushdown(p);
	int mid=(l(p)+r(p))>>1;
	if(pos<=mid) return ask(p*2,pos);
	else return ask(p*2+1,pos);
}
void find(vector<que>now,int l,int r)
{
	if(now.empty()) return ;
	if(l==r)
	{
		if(l<=vec.size()-2) change(vec[l].l,vec[l].k),change(vec[l].r+1,-vec[l].k);
		for(auto it:now)
		{
			int sum=solve(it.l);
			if(sum>=it.r&&it.last) ans[it.qid]=l; 
		}
		if(l<=vec.size()-2) change(vec[l].l,-vec[l].k),change(vec[l].r+1,vec[l].k);
		return ;
	}
	int mid=(l+r)>>1,len=vec.size()-2;
	for(int i=l;i<=min(mid,len);i++) change(vec[i].l,vec[i].k),change(vec[i].r+1,-vec[i].k);
	vector<que>nowl,nowr;
	for(auto it:now)
	{
		if(it.last<=mid) nowl.push_back(it);
		else
		{
			int cnt=solve(it.l);
			if(cnt>=it.r) nowl.push_back(it);
			else 
			{
				que w=it;
				w.r-=cnt;
				nowr.push_back(w);
			}
		}
	}
	for(int i=l;i<=min(mid,len);i++) change(vec[i].l,-vec[i].k),change(vec[i].r+1,vec[i].k);
	find(nowl,l,mid),find(nowr,mid+1,r);
}
signed main()
{
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	cin>>n>>m>>q;build(1,1,n);
	vec.push_back({0,0,0,0,0,0,0,0}); 
	for(int i=1;i<=q;i++)
	{
		int t;cin>>t;
		w[i].typ=t,w[i].id=i;
		if(t==1) 
		{
			cin>>w[i].l>>w[i].r>>w[i].c>>w[i].k;
			vec.push_back(w[i]);
			change1(1,w[i].l,w[i].r,w[i].k);
			change(w[i].l,w[i].k),change(w[i].r+1,-w[i].k);
		}
		else if(t==2)
		{
			cin>>w[i].l>>w[i].r>>w[i].k;
			change1(1,w[i].l,w[i].r,-w[i].k);
			change2(1,w[i].l,w[i].r,0);
		}
		else
		{
			sum++;
			cin>>w[i].l>>w[i].r;
			w[i].qid=sum;
			w[i].last=(int)vec.size()-1;
			w[i].r+=solve(w[i].l)-ask(1,w[i].l);
			sol.push_back(w[i]);
		}
	}
	vec.push_back({0,0,0,0,0,0,0,0});
	memset(bit,0,sizeof bit);
	find(sol,1,(int)vec.size()-1);
	for(int i=1;i<=sum;i++) cout<<vec[ans[i]].c<<"\n";
	return 0;
}
