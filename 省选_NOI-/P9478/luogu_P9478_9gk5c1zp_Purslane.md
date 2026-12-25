# Solution

NOI 为什么会出这么简单的题目。不过我省队都进不了，管这些干什么。

考虑没有斜线应该怎么做。这个坐标定义不符合我的直觉，我转化为从上到下从左到右的吧。

很容易知道是把同一行同一列有重叠的线段合并成一条，现在我们就只有可能一横一纵重合的线段了，而且重合部分肯定是单个格子。这一部分可以使用扫描线完成。

>> 具体地，你把横线当做修改，把竖线当做询问，每次查询有多少条横线穿过这条竖线。可以离散化之后树状数组，也可以直接动态开点线段树。

然后考虑斜线的影响。由于斜线的数量很少很少，可以直接容斥。具体的，我们枚举斜线的集合，看看他们有没有交，假设斜线的个数是 $z$。这一对斜线的交集有可能是一条直线，长度为 $p$；当然还有可能是交集。

答案要先加上 $(-1)^{p-1}$，这是被覆盖 $p$ 次的线段；然后再加上交集和之前横线竖线的交点的贡献，假设有 $h$ 个，那么答案加上 $(-1)^ph$，因为它们被覆盖了 $p+1$ 次。注意可能和横线和竖线都有交，我们要用哈希或者 `set` 去重。

总的复杂度是 $O(n \log n + 2^k n \log n)$，足以通过本题。

代码：

```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=1e5+10;
int T,n,m,q,ans,op[MAXN],x[MAXN],y[MAXN],X[MAXN],Y[MAXN];
int tot3,xx[6],yy[6],XX[6],YY[6];
map<int,vector<pair<int,int>>> h,v;
int tot1,tot2; map<int,vector<pair<int,int>>> upd,qr; set<int> occur;
struct Segment {int x,y,X,Y;}s1[MAXN],s2[MAXN];
int tot,rt,sum[MAXN*30],lson[MAXN*30],rson[MAXN*30];
#define mid (l+r>>1)
void update(int &u,int l,int r,int pos,int v) {
	if(u==0) u=++tot;
	if(l==r) return sum[u]+=v,void();
	if(pos<=mid) update(lson[u],l,mid,pos,v);
	else update(rson[u],mid+1,r,pos,v);
	sum[u]+=v;
	return ;
}
int query(int u,int l,int r,int x,int y) {
	if(u==0) return 0;
	if(x<=l&&r<=y) return sum[u];
	if(y<=mid) return query(lson[u],l,mid,x,y);
	if(x>mid) return query(rson[u],mid+1,r,x,y);
	return query(lson[u],l,mid,x,y)+query(rson[u],mid+1,r,x,y);
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>T>>n>>m>>q;
	ffor(i,1,q) {
		cin>>op[i]>>x[i]>>y[i]>>X[i]>>Y[i];
		if(op[i]==1) v[y[i]].push_back({x[i],X[i]});
		else if(op[i]==2) h[x[i]].push_back({y[i],Y[i]});
		else xx[++tot3]=x[i],yy[tot3]=y[i],XX[tot3]=X[i],YY[tot3]=Y[i];
	}
	for(auto pr:h) {
		int x=pr.first; auto vc=pr.second;
		map<int,int> pre;
		for(auto seg:vc) pre[seg.first]++,pre[seg.second+1]--;
		int lstl=-1,sum=0;
		for(auto val:pre) {
			int id=val.first,v=val.second;
			sum=sum+v;
			if(sum==0) {
				if(lstl!=-1) s1[++tot1]={x,lstl,x,id-1},occur.insert(lstl),occur.insert(id),upd[lstl].push_back({x,1}),upd[id].push_back({x,-1}),ans+=id-lstl;
				lstl=-1;
			}
			else if(lstl==-1) lstl=id;
		}
	}
	for(auto pr:v) {
		int x=pr.first,pos; auto vc=pr.second;
		auto it=occur.upper_bound(x); if(it!=occur.begin()) pos=*(--it); else pos=-1;
		map<int,int> pre;
		for(auto seg:vc) pre[seg.first]++,pre[seg.second+1]--;
		int lstl=-1,sum=0;
		for(auto val:pre) {
			int id=val.first,v=val.second;
			sum+=v;
			if(sum==0) {
				if(lstl!=-1) s2[++tot2]={lstl,x,id-1,x},ans+=id-lstl,qr[pos].push_back({lstl,id-1});
				lstl=-1;
			} else if(lstl==-1) lstl=id;
		}
	}
	for(auto pr:upd) {
		int x=pr.first; auto vc=pr.second;
		for(auto seg:vc) {
			int pos=seg.first,v=seg.second;
			update(rt,1,n,pos,v);
		}
		vc=qr[x];
		for(auto seg:vc) {
			int x=seg.first,y=seg.second;
			ans-=query(rt,1,n,x,y);
		}
	}
	ffor(i,1,(1<<tot3)-1) {
		int mul=-1;
		int dt=-INT_MAX,l=1,r=n,err=0;
		ffor(j,1,tot3) if(i&(1<<j-1)) {
			mul=-mul;
			if(dt==-INT_MAX) dt=yy[j]-xx[j];
			else if(dt!=yy[j]-xx[j]) err=1;
			l=max(l,xx[j]),r=min(r,XX[j]);
		}
		//y=x+dt
		if(err||l>r) continue;
		int tot=r-l+1,cnt0=0;
		map<pair<int,int>,int> mp; //Dont calculate it two times , stupid !
		ffor(j,1,tot1) {
			//x=k
			int dx=s1[j].x,dy=dx+dt;
			if(dy<=s1[j].Y&&dy>=s1[j].y&&dx>=l&&dx<=r) {
				if(mp[make_pair(dx,dy)]==0) ans+=-mul,cnt0++;
				mp[make_pair(dx,dy)]=1;
			}
		}
		ffor(j,1,tot2) {
			//y=k
			int dy=s2[j].y,dx=dy-dt;
			if(dx>=s2[j].x&&dx<=s2[j].X&&dx>=l&&dx<=r) {
				if(mp[make_pair(dx,dy)]==0) ans+=-mul,cnt0++;
				mp[make_pair(dx,dy)]=1;
			}
		}
		ans+=mul*tot;
	}
	cout<<ans;
	return 0;
}
```
