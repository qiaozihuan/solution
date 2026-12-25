近七年来最简单的 D1T1。

考虑**分别**算出所有直线和斜线的面积并。前者可以用扫描线，后者暴力求解即可。

此时我们还要减掉斜线和直线的交点数。我们可以对于每条斜线，枚举每一条直线，判断两者是否有交点。

由于某些交点可能会被扫描两次，所以用一个 map 维护交点是否被计算过。

时间复杂度 $\mathcal{O}(q \log q)$。

## AC Code

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=4e5+5;
typedef long long ll;
struct node
{
	int cnt;
	ll x1,x2,y;
}l[N*2],line[1000];
bool cmp(node a,node b){return a.y<b.y;}
struct tree
{
	int l,r,lz; ll val;
}t[N*8];
int c,n,ca,m,q,tot,tott,s,tota;
ll a[2*N],ans;
vector<int> vec[N];
map< pair<int,int> ,int> mp;
void build(int p,int l,int r)
{
	t[p].l=l,t[p].r=r,t[p].lz=t[p].val=0;
	if(l==r) return;
	int mid=(l+r)>>1;
	build(p*2,l,mid);
	build(p*2+1,mid+1,r);
}
int work(ll t)
{
	int l=1,r=tott;
	while(l<r)
	{
		int mid=(l+r)>>1;
		if(a[mid]>=t) r=mid;
		else l=mid+1;
	}
	return l;
}
void update(int p){if(t[p].lz>0){t[p].val=a[t[p].r+1]-a[t[p].l];}else{t[p].val=t[p*2].val+t[p*2+1].val;}}
void change(int p,int L,int R,int cnt)
{
	if(t[p].l==L&&t[p].r==R){t[p].lz+=cnt;update(p);return;}
	int mid=(t[p].l+t[p].r)>>1;
	if(R<=mid) change(p*2,L,R,cnt);
	else if(L>mid) change(p*2+1,L,R,cnt);
	else
	{
		change(p*2,L,mid,cnt);
		change(p*2+1,mid+1,R,cnt);
	}
	update(p);
}
int main()
{
	scanf("%d%d%d%d",&c,&n,&m,&q);
	for(int i=1;i<=q;i++)
	{
		int id; scanf("%d",&id);
		ll x1,x2,y1,y2;
		scanf("%lld%lld%lld%lld",&x1,&y1,&x2,&y2);
		if(x1!=x2&&y1!=y2)
		{
			line[++s].x1=x1,line[s].x2=x2,line[s].y=y1;
			continue;
		}
		tot++;
		l[tot*2-1].x1=x1,l[tot*2-1].x2=x2,l[tot*2-1].y=y1,l[tot*2-1].cnt=1;
		l[tot*2].x1=x1,l[tot*2].x2=x2,l[tot*2].y=y2,l[tot*2].cnt=-1;
		a[tot*2-1]=x1,a[tot*2]=x2;
	}
	while(1)
	{
		int cnt=0;
		for(int i=1;i<=s;i++)
		{
			for(int j=1;j<=s;j++)
			{
				if(j!=i&&line[i].y&&line[j].y&&line[i].y-line[i].x1==line[j].y-line[j].x1)
				{
					if(line[j].x1>=line[i].x1&&line[j].x2<=line[i].x2||line[i].x1<=line[j].x1&&line[j].x1<=line[i].x2&&line[i].x2<=line[j].x2)
					{
						cnt++;
						line[i].x1=min(line[i].x1,line[j].x1);
						line[i].x2=max(line[i].x2,line[j].x2);
						line[i].y=min(line[i].y,line[j].y);
						line[j].y=0;
					}
				}
			}
		}
		if(!cnt) break;
	}
	for(int i=1;i<=s;i++) if(line[i].y) ans+=line[i].x2-line[i].x1+1;
	for(int i=1;i<=2*tot;i+=2)
	{
		if(l[i].y==l[i+1].y)
		{
			if(!mp[make_pair(l[i].y,0)]) mp[make_pair(l[i].y,0)]=++tota;
			vec[mp[make_pair(l[i].y,0)]].push_back(i);
		}
		else if(l[i].x1==l[i].x2)
		{
			if(!mp[make_pair(0,l[i].x1)]) mp[make_pair(0,l[i].x1)]=++tota;
			vec[mp[make_pair(0,l[i].x1)]].push_back(i);
		}
	}
	for(int i=1;i<=s;i++)
	{
		if(!line[i].y) continue;
		for(int j=1;j<=2*tot;j+=2)
		{    
		    ll xx=l[j].y-line[i].y+line[i].x1,yy=l[j].x1+line[i].y-line[i].x1;
			if(l[j].x1==l[j].x2&&l[j].x1>=line[i].x1&&l[j].x1<=line[i].x2&&yy>=l[j].y&&yy<=l[j+1].y)
			{
				if(!mp[make_pair(l[j].x1,yy)]) mp[make_pair(l[j].x1,yy)]=1,ans--;
			}
			else if(l[j].y==l[j+1].y&&l[j].y>=line[i].y&&l[j].y<=line[i].y+line[i].x2-line[i].x1&&xx>=l[j].x1&&xx<=l[j].x2)
			{
				if(!mp[make_pair(xx,l[j].y)]) mp[make_pair(xx,l[j].y)]=1,ans--;
			}
		}
	}
	for(int i=1;i<=2*tot;i++)
	{
		l[i].x1--;
		if(i&1) l[i].y--,a[i]--;
	}
	sort(a+1,a+1+2*tot);
	sort(l+1,l+1+2*tot,cmp);
	tott=unique(a+1,a+1+2*tot)-a-1;
	build(1,1,tott);
	for(int i=1;i<2*tot;i++)
	{
	    int L=work(l[i].x1),R=work(l[i].x2)-1;
	    change(1,L,R,l[i].cnt);
	    ans+=t[1].val*(l[i+1].y-l[i].y);
	}
	printf("%lld",ans);
	return 0;
}
```
